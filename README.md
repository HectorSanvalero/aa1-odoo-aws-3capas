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

## Fase 4 · Presentación, Auto Scaling y pruebas de alta disponibilidad