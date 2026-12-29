# NubeTransfer

Sistema de transferencias bancarias con microservicios, desplegado en AWS con foco en seguridad y tolerancia a fallas. Si un servicio se cae a mitad de una transferencia, el dinero no se pierde ni se cobra dos veces.

**Java 11 · Spring Boot · PostgreSQL 16 · Docker · Nginx · AWS (VPC, EC2, RDS, SQS, S3, IAM, SSM, CloudWatch) · CloudFormation · GitHub Actions**

![Página principal de NubeTransfer](docs/img/app-cuentas.png)

> Proyecto académico del ramo Computación en la Nube de la UTEM (diciembre de 2026), realizado en un equipo de 4: Vicente Campos (gestión del proyecto), Ian Tseng, Felipe Poblete y Javier Guerra. Estuve a cargo del desarrollo técnico y del despliegue. Esta es mi versión ordenada del [repositorio original](https://github.com/vcamposr-code/nubetransfer).
>
> Todas las cuentas y montos son ficticios. El entorno de AWS se eliminó al terminar el curso, pero el sistema se puede [ejecutar en local](#ejecutar-en-local).

## Mi aporte

Mi rol formal fue Cloud Security Engineer, y además me encargué del desarrollo y el despliegue del sistema.

- **Red y accesos:** VPC con 4 subredes, una sola entrada pública, base de datos sin ruta a Internet y roles IAM de privilegio mínimo, sin access keys en las máquinas.
- **Secretos:** generados al azar en SSM Parameter Store y cifrados con KMS. Gitleaks revisa cada push.
- **Infraestructura como código:** todo el entorno se crea y se borra con CloudFormation y scripts.
- **Backend y frontend:** integración de los 3 microservicios, el gateway Nginx con HTTPS y la interfaz web.
- **Base de datos:** modelo de datos en PostgreSQL, migraciones con Flyway y un usuario aislado por servicio.
- **Pruebas y despliegue:** colección de Postman, prueba de carga, verificación de controles de seguridad y puesta en marcha en AWS.

## Arquitectura

![Arquitectura en AWS](docs/img/arquitectura-aws.png)

| Componente | Qué hace |
|---|---|
| Gateway (Nginx) | Única entrada pública. Enruta la API y sirve el frontend |
| `cuentas-service` | Cuentas, saldos y movimientos |
| `transferencias-service` | Coordina cada transferencia paso a paso (patrón Saga) |
| `auditoria-service` | Registra los eventos que llegan por SQS |
| RDS PostgreSQL | Un esquema y un usuario por servicio |

## Qué pasa cuando algo falla

| Problema | Cómo se resuelve |
|---|---|
| La cuenta de destino rechaza el abono | **Saga con compensación:** se devuelve el dinero al origen |
| El usuario envía dos veces la misma transferencia | **Idempotencia:** se cobra una sola vez |
| Un servicio deja de responder | **Circuit Breaker, timeout y reintentos:** responde un error controlado y la transferencia queda en espera |
| El servicio vuelve | **Job de recuperación:** completa solo lo que quedó pendiente |
| Muchas transferencias gastan el mismo saldo a la vez | **Débito atómico en SQL:** el saldo nunca queda negativo |
| Un evento se publica dos veces | **Outbox y deduplicación:** se registra una sola vez |

En la demo: una transferencia exitosa, una que se devuelve porque la cuenta de destino está bloqueada, y una que queda en espera cuando se cae un servicio y se completa sola al volver.

[![Demo: transferencia exitosa, compensación y recuperación de un servicio](docs/img/demo.gif)](docs/demo.mp4)

*Resumen acelerado al doble. [Ver la demo completa con los 11 casos](docs/demo.mp4) (2:29, sin sonido). Grabada en local con Docker Compose, con el mismo código que se desplegó en AWS.*

## Resultados

Medidos en el despliegue final en AWS, en diciembre de 2026:

- 84 de 84 verificaciones automáticas de Postman aprobadas.
- 2000 transferencias simultáneas sin errores y con el dinero cuadrado.
- 15 de 15 controles de seguridad verificados.

![20 transferencias simultáneas sin saldo negativo](docs/img/demo-simultaneas.png)

## Ejecutar en local

Solo necesitas Docker con Docker Compose v2. No usa AWS ni tiene costo.

```bash
docker compose up -d --build      # la primera vez tarda 5 a 10 minutos
docker compose ps                 # 6 contenedores arriba
```

Abre http://localhost:8080. Para apagar: `docker compose down` (agrega `-v` para borrar los datos).

### Pruebas

```bash
./tests/demo/escenarios-1-a-4.sh localhost:8080     # exitosa, rechazada, duplicada y compensada
./tests/demo/escenario-5-circuit-breaker.sh         # caída y recuperación de un servicio
./tests/demo/escenario-6-evento-duplicado.sh        # evento repetido
python3 tests/carga/prueba-carga.py --url http://localhost:8080
cd services && mvn test                             # pruebas unitarias de la Saga (Java 11 y Maven)
```

La colección de Postman está en `tests/postman/`: importa la colección y el entorno local, y ejecuta las carpetas 0 a 3. La carpeta 4 (Circuit Breaker) se corre a mano y su descripción trae los pasos.

## Documentación

- [Seguridad](docs/SEGURIDAD.md): red, IAM, secretos, base de datos, registros y riesgos restantes
- [Backend y API](docs/BACKEND.md): decisiones de diseño, modelo de datos y endpoints
- [Despliegue en AWS](docs/DESPLIEGUE-AWS.md): pasos, costos y cómo borrar todo
- [Red](infra/network.md): subredes, rutas y Security Groups

## Estructura

```
services/     3 microservicios Spring Boot
gateway/      configuración de Nginx
frontend/     interfaz web
infra/        CloudFormation, políticas IAM y scripts
db/           modelo de datos, usuarios por servicio y consultas
tests/        Postman, escenarios de demo y prueba de carga
docs/         documentación e imágenes
```
