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


## Fase 3 · Capa de datos y primera instancia de Odoo

## Fase 4 · Presentación, Auto Scaling y pruebas de alta disponibilidad