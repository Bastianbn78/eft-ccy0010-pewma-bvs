# Pewma Arcade: plataforma de lanzamiento (EFT CCY0010)

**Autor:** Bastian Villalobos
**Prefijo de recursos:** `pewma-bvs-`
**Asignatura:** CCY0010 Soluciones Cloud
**Entorno:** AWS Academy Learner Lab, región `us-east-1`

## Qué es

Plataforma en AWS de tres capas para el lanzamiento de Pewma Arcade, la versión del estudio del clásico 2048:

- **Capa web:** un Application Load Balancer público reparte el tráfico entre dos zonas de disponibilidad.
- **Capa de aplicación:** instancias EC2 en un Auto Scaling Group (mínimo 2, máximo 4) que sirven el juego y se registran en la base al arrancar.
- **Capa de datos:** base de cuentas en RDS PostgreSQL Multi-AZ, en subredes privadas, con la contraseña administrada por AWS Secrets Manager.
- **Almacenamiento:** bucket de S3 privado y versionado con los archivos del juego, que cada instancia copia al arrancar.

CloudFront se plantea como **propuesta** (no está desplegado).

## Diagrama

![Diagrama de arquitectura](<docs/diagrama E.1 arquitectura.png>)

## Recursos creados

| Tipo | Nombre | Detalle |
|---|---|---|
| VPC | `pewma-bvs-vpc` | 10.0.0.0/16 |
| Subred pública 1a | `pewma-bvs-subnet-public1-us-east-1a` | 10.0.0.0/20 |
| Subred pública 1b | `pewma-bvs-subnet-public2-us-east-1b` | 10.0.16.0/20 |
| Subred privada 1a | `pewma-bvs-subnet-private1-us-east-1a` | 10.0.128.0/20 |
| Subred privada 1b | `pewma-bvs-subnet-private2-us-east-1b` | 10.0.144.0/20 |
| Internet Gateway | `pewma-bvs-igw` | Sin NAT Gateway |
| Tabla de rutas pública | `pewma-bvs-rtb-public` | Ruta `0.0.0.0/0` al Internet Gateway |
| Tablas de rutas privadas | `pewma-bvs-rtb-private1-us-east-1a`, `pewma-bvs-rtb-private2-us-east-1b` | Solo ruta local, sin Internet Gateway ni NAT Gateway |
| Security Group | `pewma-bvs-sg-alb` | HTTP (80) desde cualquier origen |
| Security Group | `pewma-bvs-sg-app` | HTTP (80) solo desde `sg-alb` |
| Security Group | `pewma-bvs-sg-db` | PostgreSQL (5432) solo desde `sg-app` |
| DB subnet group | `pewma-bvs-db-subnets` | Las dos subredes privadas |
| Base de datos | `pewma-bvs-db` | PostgreSQL, Multi-AZ, db.t3.micro, 20 GiB gp3 cifrado, respaldos 7 días |
| Secreto | [creado por RDS] | Credenciales de la base en Secrets Manager |
| Bucket S3 | `pewma-bvs-arcade` | Privado, versionado |
| Plantilla de lanzamiento | `pewma-bvs-lt` | Amazon Linux 2023, t3.micro, LabInstanceProfile |
| Instancias EC2 | `pewma-bvs-arcade` | Lanzadas por el Auto Scaling Group |
| Balanceador | `pewma-bvs-alb` | Application Load Balancer público |
| Target group | `pewma-bvs-tg` | Health check HTTP |
| Auto Scaling Group | `pewma-bvs-asg` | Mín. 2, máx. 4, Target Tracking por CPU |

## Archivos del repositorio

- `README.md`: este documento.
- `scripts/user-data.sh`: script de arranque de las instancias (Parte C).
- `docs/diagrama E.1 arquitectura.png`: diagrama de la arquitectura (Parte E.1).
- Archivo editable `.drawio`: opcional; no está incluido entre los archivos actuales.
- `material-academico/`: informe y presentación de apoyo; se excluyen del repositorio con `.gitignore`.

## Seguridad

El repositorio no contiene claves de AWS ni contraseñas. La contraseña de la base la genera y guarda Secrets Manager, y el script la lee en tiempo de ejecución, sin escribirla en ningún archivo. Antes de ejecutar el script, confirma que los nombres de S3, el secreto y el endpoint RDS corresponden a tus recursos.

## Estimación de costos

Hecha con la calculadora de precios de AWS, en `us-east-1`:

- Estimación base: 79,97 USD al mes. https://calculator.aws/#/estimate?id=c1713664a6301ae6b457a0abb2056a5eb2c1c7eb
- Estimación optimizada (reservas de 1 año): 66,83 USD al mes. https://calculator.aws/#/estimate?id=2a1cc1f09463c2406201e06c09b433b545b47c28
