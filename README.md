# AA1 · Odoo 19 en AWS con arquitectura de 3 capas en alta disponibilidad
2º DAM · Diseño, implementación y gestión de infraestructuras cloud y DevOps · Curso 2026-27

## Fase 1 · Análisis, diseño y documentación

## Fase 2 · Capa de red y seguridad

**Entorno de trabajo**
- Laboratorio: AWS Academy Learner Lab [193954].
- Región: us-east-1 (Norte de Virginia), la que asigna el Learner Lab. 
- Zonas de disponibilidad (AZ, centros de datos independientes dentro de la región): AZ A = us-east-1a y AZ B = us-east-1b.

### 2.1 · VPC y subredes

VPC `odoo-vpc` con CIDR `10.100.0.0/16` y DNS activado (resolución y nombres de host), necesario para montar EFS por su nombre DNS.

| Subred | CIDR | AZ | Tipo | Tabla de rutas | Salida 0.0.0.0/0 |
|---|---|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | us-east-1a | Pública | odoo-rt-public | Internet Gateway (odoo-igw) |
| odoo-public-b | 10.100.2.0/24 | us-east-1b | Pública | odoo-rt-public | Internet Gateway (odoo-igw) |
| odoo-app-a | 10.100.3.0/24 | us-east-1a | Privada (aplicación) | odoo-rt-app | NAT Gateway (odoo-nat) |
| odoo-app-b | 10.100.4.0/24 | us-east-1b | Privada (aplicación) | odoo-rt-app | NAT Gateway (odoo-nat) |
| odoo-data-a | 10.100.5.0/24 | us-east-1a | Privada (datos) | odoo-rt-data | Sin salida (solo local) |
| odoo-data-b | 10.100.6.0/24 | us-east-1b | Privada (datos) | odoo-rt-data | Sin salida (solo local) |

Las subredes públicas tienen activada la asignación automática de IP pública. Hay un único NAT Gateway, en odoo-public-a, con una IP elástica.

![VPC](evidencias/fase2/F2_01_vpc.png)
![Subredes](evidencias/fase2/F2_02_subredes.png)
![Mapa de recursos de la VPC](evidencias/fase2/F2_03_mapa_vpc.png)
![Tablas de rutas](evidencias/fase2/F2_04_tablas_rutas.png)


### 2.2 · Grupos de seguridad

Los grupos de seguridad están encadenados: siempre que es posible, el origen de una regla es otro grupo de seguridad y no un rango de IP. Así cada capa solo acepta tráfico de la anterior, y las reglas siguen funcionando aunque el Auto Scaling Group cree instancias nuevas con IPs distintas.

| Grupo de seguridad | Se asocia a | Entrada permitida | Origen | Justificación |
|---|---|---|---|---|
| SG-ALB | Application Load Balancer | HTTP 80 | 0.0.0.0/0 | Es la única puerta para los usuarios de Internet. |
| SG-Bastion | EC2 Bastion Host | SSH 22 | Mi IP pública (/32) | Solo yo puedo administrar; el puerto 22 no queda abierto a Internet. |
| SG-EC2 | Instancias Odoo (Launch Template) | HTTP 80 | SG-ALB | Odoo solo recibe peticiones a través del balanceador. |
| SG-EC2 | Instancias Odoo (Launch Template) | SSH 22 | SG-Bastion | Solo se entra por SSH saltando desde el bastion. |
| SG-EFS | Puntos de montaje de EFS | NFS 2049 | SG-EC2 | Solo las instancias Odoo montan el sistema de ficheros compartido. |
| SG-Postgres | Instancia RDS | PostgreSQL 5432 | SG-EC2 | Solo Odoo puede conectarse a la base de datos (ni siquiera el bastion). |

![SG-ALB](evidencias/fase2/F2_05_sg_alb.png)
![SG-Bastion](evidencias/fase2/F2_06_sg_bastion.png)
![SG-EC2](evidencias/fase2/F2_07_sg_ec2.png)
![SG-EFS](evidencias/fase2/F2_08_sg_efs.png)
![SG-Postgres](evidencias/fase2/F2_09_sg_postgres.png)

### 2.3 · Bastion

Instancia `odoo-bastion` (Amazon Linux 2023, t3.micro) en la subred `odoo-public-a`, con el grupo SG-Bastion y el par de claves `vockey` del laboratorio. Sirve de salto para entrar por SSH a las instancias privadas de Odoo, que no tienen IP pública. La clave privada (`.pem`) se guarda fuera del repositorio y está excluida en `.gitignore`.

![Conexión SSH al bastion](evidencias/fase2/F2_10_ssh_bastion.png)

## Fase 3 · Capa de datos y primera instancia de Odoo


### 3.1 · DB subnet group

Grupo `odoo-db-subnet-group` en `odoo-vpc` con las dos subredes de datos: `odoo-data-a` (10.100.5.0/24, us-east-1a) y `odoo-data-b` (10.100.6.0/24, us-east-1b). Le dice a RDS en qué subredes puede colocar la base de datos; al tener una subred en cada AZ, RDS puede poner la instancia principal en una zona y la standby en la otra.

![DB subnet group](evidencias/fase3/F3_01_db_subnet_group.png)

### 3.2 · Amazon RDS for PostgreSQL (Multi-AZ)

| Parámetro | Valor | Motivo |
|---|---|---|
| Identificador | odoo-db | Nombre del servidor en AWS. |
| Motor | PostgreSQL | Base de datos que usa Odoo. |
| Plantilla | Desarrollo y pruebas | Permite Multi-AZ sin las opciones caras de producción. |
| Despliegue | Instancia Multi-AZ (2 instancias) | Principal en una AZ y standby síncrona en la otra, con failover automático. |
| Clase | db.t3.micro | La más pequeña que permite el enunciado; con Multi-AZ se pagan dos instancias. |
| Almacenamiento | 20 GiB gp3, sin autoescalado | Suficiente para Odoo y evita que el coste crezca sin control. |
| Usuario maestro | odoo | El que usa Odoo para conectarse. |
| Base de datos inicial | odoo | Debe existir y estar vacía antes de lanzar el script 01. |
| Credenciales | Autoadministradas | La contraseña se escribe en el user-data; no se sube al repositorio. |
| VPC / subnet group | odoo-vpc / odoo-db-subnet-group | Subredes de datos, sin salida a Internet. |
| Acceso público | No | Sin IP pública: solo se llega desde dentro de la VPC. |
| Grupo de seguridad | SG-Postgres | Solo acepta 5432 desde SG-EC2. |

El endpoint de la base de datos está tapado en las capturas para no publicarlo.

![RDS conectividad y seguridad](evidencias/fase3/F3_02_rds_conectividad.png)
![RDS Multi-AZ](evidencias/fase3/F3_02b_rds_multiaz.png)

### 3.3 · Amazon EFS

Sistema de ficheros `odoo-efs` (tipo Regional) en `odoo-vpc`, con un punto de montaje en cada subred de aplicación, los dos con el grupo SG-EFS:

| AZ | Subred | Grupo de seguridad |
|---|---|---|
| us-east-1a | odoo-app-a (10.100.3.0/24) | SG-EFS |
| us-east-1b | odoo-app-b (10.100.4.0/24) | SG-EFS |

Odoo guarda en EFS los adjuntos (filestore) y las sesiones. Así todas las instancias ven los mismos ficheros y no se pierden cuando el Auto Scaling Group elimina una instancia.

![EFS puntos de montaje](evidencias/fase3/F3_03_efs_montajes.png)

### 3.4 · Script de la primera instancia

[`scripts/odoo_ec2_01_inicializar.sh`](scripts/odoo_ec2_01_inicializar.sh) es el user-data del repositorio de referencia. Solo se han cambiado las variables del principio; en el repositorio están con marcadores `<CAMBIAR-...>` y la versión con los datos reales se guarda fuera del repositorio.

| Variable | Valor en el repositorio |
|---|---|
| DB_HOST | `<CAMBIAR-endpoint-RDS>` |
| DB_PORT | 5432 |
| DB_NAME | odoo |
| DB_USER | odoo |
| DB_PASSWORD | `<CAMBIAR-password-RDS>` |
| EFS_DNS | `<CAMBIAR-DNS-EFS>` |
| ODOO_VERSION | 19.0 |

Qué hace el script, en orden: instala Docker, nfs-common y el cliente de PostgreSQL; monta EFS en `/mnt/odoo-efs` (y lo añade a `/etc/fstab`); comprueba que la base de datos `odoo` existe y está vacía; inicializa Odoo una sola vez (`-i base`); verifica que el módulo base quedó instalado; crea la marca `.odoo-init-ready` en EFS para que las siguientes instancias sepan que no deben inicializar; y arranca el contenedor `odoo19` publicando el puerto 80 → 8069.

### 3.5 · Primera instancia y comprobación

Instancia `odoo-app-1`: Ubuntu Server 24.04 LTS, t3.small, disco de 20 GiB, subred `odoo-app-a`, sin IP pública, grupo SG-EC2, par de claves `vockey` y el script 01 como user-data.

Conexión por SSH saltando por el bastion, con la clave cargada en el agente (sin copiar el `.pem` al bastion):

```
eval $(ssh-agent -s)
ssh-add labsuser.pem
ssh -J ec2-user@<IP-publica-bastion> ubuntu@<IP-privada-odoo-app-1>
```

Comprobaciones dentro de la instancia:

```
sudo tail -n 20 /var/log/cloud-init-output.log
sudo docker ps
df -h | grep odoo-efs
curl -I http://localhost/web/login
```

Resultado: el script terminó en unos 2 minutos sin errores, el contenedor `odoo19` está en estado Up, EFS está montado en `/mnt/odoo-efs` y Odoo responde `200 OK` en `/web/login`, la ruta que usará el health check del Target Group.

![Final del log de cloud-init](evidencias/fase3/F3_04_cloud_init.png)
![docker ps](evidencias/fase3/F3_05_docker_ps.png)
![EFS montado](evidencias/fase3/F3_06_efs_montado.png)


## Fase 4 · Presentación, Auto Scaling y pruebas de alta disponibilidad


### 4.1 · Script de las instancias del Auto Scaling Group

[`scripts/odoo_ec2_02_y_siguientes.sh`](scripts/odoo_ec2_02_y_siguientes.sh) es el user-data de todas las instancias del ASG. Usa exactamente las mismas variables que el script 01 (en el repositorio, con marcadores `<CAMBIAR-...>`). A diferencia del 01, no inicializa la base de datos: instala Docker y NFS, monta EFS, espera a encontrar la marca `.odoo-init-ready` que dejó la primera instancia y arranca el contenedor `odoo19` contra la base de datos ya creada. Si el ASG usara el script 01, cada instancia intentaría inicializar otra vez la base de datos y se detendría con error.

El fichero `.gitattributes` fuerza finales de línea LF en los `.sh`, porque Ubuntu no ejecuta bien scripts con CRLF de Windows.

### 4.2 · Launch Template

Plantilla `odoo-lt`: Ubuntu Server 24.04 LTS, t3.small, par de claves `vockey`, grupo SG-EC2, disco de 20 GiB gp3 y el script 02 como user-data. La subred no se fija en la plantilla: la elige el ASG para repartir las instancias entre las dos AZ. Las instancias no tienen IP pública porque las subredes de aplicación no la asignan.

![Launch Template](evidencias/fase4/F4_01_launch_template.png)

### 4.3 · Target Group

Grupo `odoo-tg`: tipo instancia, HTTP 80, en `odoo-vpc`. Health check del README del repositorio de referencia:

| Parámetro | Valor |
|---|---|
| Protocolo | HTTP |
| Puerto | Puerto de tráfico |
| Ruta | /web/login |
| Códigos de éxito | 200-399 |

No se registró ninguna instancia a mano: las del ASG se registran solas.

![Target Group con las dos instancias healthy](evidencias/fase4/F4_02_tg_healthy.png)

### 4.4 · Application Load Balancer

Balanceador `odoo-alb`: expuesto a Internet, IPv4, en las subredes públicas `odoo-public-a` y `odoo-public-b`, con el grupo SG-ALB y un listener HTTP:80 que reenvía a `odoo-tg`. Es la única entrada a la aplicación.

![ALB y listener](evidencias/fase4/F4_03_alb_listener.png)

### 4.5 · Auto Scaling Group

| Parámetro | Valor | Motivo |
|---|---|---|
| Nombre | odoo-asg | |
| Plantilla | odoo-lt (versión por defecto) | Receta de cada instancia. |
| Subredes | odoo-app-a y odoo-app-b | Privadas, una por AZ. |
| Distribución | Equilibrada entre AZ | Si cae una AZ, la otra sigue atendiendo. |
| Balanceador | odoo-tg | Cada instancia nueva se registra sola en el Target Group. |
| Comprobaciones de salud | EC2 + ELB | Sustituye también las instancias encendidas en las que Odoo no responde. |
| Periodo de gracia | 600 s | Cada instancia tarda varios minutos en instalar Docker, descargar Odoo y arrancar; sin margen, el ASG la daría por enferma y la sustituiría en bucle. |
| Capacidad | mínima 2, deseada 2, máxima 4 | Siempre una instancia por AZ; el máximo limita el coste. |
| Escalado | Seguimiento de objetivo, CPU media al 50 % (warmup 600 s) | Añade instancias cuando sube la carga y las quita cuando baja. |

![Política de escalado](evidencias/fase4/F4_04_asg_politica.png)
![Historial de actividad del ASG](evidencias/fase4/F4_04b_asg_actividad.png)

### 4.6 · Primera instancia: terminada

Cuando las dos instancias del ASG estuvieron healthy, terminé `odoo-app-1`. Ya había cumplido su función (inicializar la base de datos y dejar la marca en EFS) y fuera del ASG no tiene autorreparación ni escalado: si fallara, nadie la sustituiría. Además costaría una instancia más. No se pierde nada, porque los datos que creó están en RDS (tablas) y en EFS (filestore y marca de inicialización), no en su disco.

### 4.7 · Acceso a Odoo por el ALB

Odoo se abre en `http://<DNS-del-ALB>`. Entré con admin/admin y cambié inmediatamente la contraseña del administrador (la nueva se guarda fuera del repositorio).

![Odoo por el DNS del ALB](evidencias/fase4/F4_05_odoo_alb.png)

## Pruebas de alta disponibilidad

### Prueba 1 · Persistencia

Instalé Facturación, creé una factura para "Cliente Demo" y le adjunté `factura_demo.jpg`. Al recargar varias veces, el ALB reparte las peticiones entre las dos instancias y aun así la sesión sigue abierta y el adjunto se ve: los datos de la factura están en RDS y el fichero y las sesiones en EFS, compartidos por todas las instancias.

![Factura con adjunto](evidencias/fase4/F4_06_prueba1_persistencia.png)

### Prueba 2 · Autorreparación

Terminé a mano la instancia del ASG de us-east-1b (16:23). Odoo siguió respondiendo con la instancia de us-east-1a. El ASG detectó la baja por el health check de EC2, lanzó una sustituta en la misma AZ (us-east-1b) para mantener el reparto y, a los pocos minutos, volvió a haber dos instancias healthy.

![Actividad: sustitución](evidencias/fase4/F4_07_prueba2_actividad.png)
![Target Group tras la sustitución](evidencias/fase4/F4_07b_prueba2_tg.png)

### Prueba 3 · Escalado

Subí la capacidad deseada de 2 a 3 (16:49). La nueva instancia se creó en us-east-1a (quedaron 2 en us-east-1a y 1 en us-east-1b) y pasó a healthy en unos 6 minutos. A las 16:55, sin intervención, la alarma `AlarmLow` de la política de CPU al 50 % bajó la capacidad deseada a 2 porque las instancias estaban casi sin carga. El ASG eligió terminar una de us-east-1a, la AZ con más instancias, para volver a 1 + 1, esperando antes al vaciado de conexiones del ALB (connection draining) para no cortar peticiones en curso.

![Target Group con 3 instancias](evidencias/fase4/F4_08_prueba3_escalado_tg.png)
![Actividad: subida y bajada](evidencias/fase4/F4_08b_prueba3_actividad.png)

### Prueba 4 · Failover de la base de datos

La instancia principal de RDS estaba en us-east-1b. A las 17:11 la reinicié con "Reboot with failover". Al recargar durante el cambio, Odoo perdió la sesión y redirigió a su selector de bases de datos (`/web/database/selector`); al volver a entrar, todo funcionaba. Según los eventos de RDS, el failover empezó y terminó a las 17:11 (menos de 1 minuto). Después, la principal pasó a us-east-1a (la antigua standby) y Odoo volvió a funcionar con todos los datos, incluida la factura de la prueba 1, porque la réplica Multi-AZ es síncrona.

![Odoo redirige al selector de bases de datos durante el failover](evidencias/fase4/F4_09_prueba4_durante.png)
![Eventos de RDS](evidencias/fase4/F4_09b_prueba4_eventos.png)
![Odoo después del failover](evidencias/fase4/F4_09c_prueba4_despues.png)

### Prueba 5 · Aislamiento

Ninguna instancia de Odoo tiene IP pública (solo el bastion) y RDS tiene "Accesible públicamente: No" (captura F3_02). Desde el bastion, que está dentro de la VPC, una petición directa a una instancia Odoo da timeout: SG-EC2 solo acepta el puerto 80 desde SG-ALB y descarta el resto sin responder. La única forma de llegar a Odoo es a través del ALB.

![Instancias sin IP pública](evidencias/fase4/F4_10_prueba5_sin_ip_publica.png)
![Acceso directo bloqueado](evidencias/fase4/F4_10b_prueba5_sin_alb.png)


