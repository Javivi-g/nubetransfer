# Despliegue en AWS

El entorno original se eliminó al terminar el curso. Estos pasos permiten levantarlo de nuevo en cualquier cuenta de AWS. Se ejecutan desde **AWS CloudShell**, en `us-east-1`, con un usuario IAM administrador con MFA.

Demora unos 45 minutos (la base de datos es lo más lento) y **tiene costo**: cerca de 4 USD al día con todo encendido.

## 1. Preparar la cuenta (una vez)

```bash
git clone <url-del-repo> nubetransfer && cd nubetransfer
./infra/scripts/00-crear-usuarios-equipo.sh                       # opcional: usuarios IAM por rol, con MFA obligatorio
./infra/scripts/01-alerta-presupuesto.sh tu-correo@ejemplo.com 30 # alerta de gasto
./infra/scripts/02-crear-parametros-ssm.sh                        # secretos aleatorios en Parameter Store
```

El script `00` crea un grupo por rol. Los nombres de usuario se pueden cambiar con `USER_SECURITY`, `USER_BACKEND`, `USER_DATABASE` y `USER_PM`.

| Grupo | Puede | No puede |
|---|---|---|
| nubetransfer-security | Administrar la infraestructura | Nada sin MFA |
| nubetransfer-backend | Entrar a las EC2 con Session Manager, leer logs, ver colas | Crear o borrar recursos, ver secretos, tocar IAM |
| nubetransfer-database | Ver la RDS, crear snapshots, leer logs de BD | Borrar o modificar la RDS, ver secretos |
| nubetransfer-pm | Leer la consola y los costos | Cambiar recursos |

## 2. Crear la infraestructura

```bash
ADMIN_HTTP_CIDR=$(curl -s https://checkip.amazonaws.com)/32 ./infra/scripts/03-desplegar-stack.sh
./infra/scripts/04-copiar-scripts-a-app.sh
```

CloudFormation crea la VPC con 4 subredes, los Security Groups, RDS, SQS con DLQ, S3, los grupos de logs, los roles IAM y las 2 EC2. `ADMIN_HTTP_CIDR` es la única IP que puede ver el estado del Circuit Breaker desde fuera. Con `CREATE_NAT=false` se ahorra el NAT Gateway: la EC2 App queda en la subred pública, sin reglas de entrada desde Internet.

| Si falla con | Solución |
|---|---|
| `Parameter ... /nubetransfer/db/master/password not found` | Falta ejecutar el script `02` |
| `not authorized to perform ...` | El usuario no es administrador o entró sin MFA |
| Tipo de instancia no permitido | Agregar `AppInstanceType=t3.small` en `--parameter-overrides` del script `03` |
| `ROLLBACK_COMPLETE` | Borrar el stack con `aws cloudformation delete-stack --stack-name nubetransfer-infra` y repetir |

## 3. Levantar los servicios

En **EC2 → nubetransfer-app → Conectar → Session Manager** (no hay puerto 22 abierto):

```bash
sudo su - ec2-user
/opt/nubetransfer/crear-usuarios-bd.sh      # un usuario de BD por servicio
/opt/nubetransfer/cargar-secretos.sh        # genera .env.aws (permisos 600) desde Parameter Store
git clone <url-del-repo> nubetransfer && cd nubetransfer
docker compose --env-file /opt/nubetransfer/.env.aws -f docker-compose.aws.yml up -d --build
```

Flyway crea las tablas y las cuentas de prueba al arrancar. Si el repositorio es privado, `git clone` pide un token de solo lectura.

## 4. Publicar y verificar

De vuelta en CloudShell:

```bash
./infra/scripts/09-subir-frontend.sh        # sube el frontend al gateway
./infra/scripts/10-activar-https.sh         # certificado Let's Encrypt; deja abierto solo el 8443
./infra/scripts/05-pruebas-seguridad.sh     # evidencia de los controles en evidencias/<fecha>/
./infra/scripts/06-subir-evidencias.sh      # copia la evidencia al bucket privado
```

Comprobaciones rápidas, con la IP pública escrita con guiones:

```bash
GW=1-2-3-4.sslip.io
curl -i https://$GW:8443/health                                 # 200
curl -i -X POST https://$GW:8443/internal/cuentas/1/debitos     # 403
curl -i https://$GW:8443/actuator                               # 404
```

## 5. Operar

- **Apagar o encender:** `./infra/scripts/07-apagar-encender.sh apagar|encender`. Al encender cambia la IP, así que hay que repetir `10-activar-https.sh`.
- **Cambiar Nginx:** editar `gateway/nginx.conf`, aplicar con `./infra/scripts/08-actualizar-nginx.sh` y regenerar las copias con `python3 infra/scripts/sincronizar-nginx.py gateway/nginx.conf gateway/nginx.local.conf infra/cloudformation/nubetransfer-infra.yaml`.
- **Cambiar los CIDR:** hay que borrar el stack y crearlo de nuevo.

## 6. Eliminar todo

```bash
./infra/scripts/99-eliminar-todo.sh         # pide escribir ELIMINAR
```

A propósito quedan el bucket de evidencias, un snapshot final de la RDS y los parámetros de SSM. Si no se necesitan, hay que borrarlos a mano para no seguir pagando.

## Costo aproximado (us-east-1, diciembre de 2026)

| Recurso | USD por día |
|---|---|
| EC2 App c7i-flex.large | 2,04 |
| NAT Gateway | 1,10 + tráfico |
| RDS db.t3.micro | 0,45 |
| EC2 Gateway t3.micro | 0,25 |
| 2 IP públicas | 0,24 |
| S3, SQS, SSM, CloudWatch | centavos |
| **Total** | **~4,1** |
