# Backend: decisiones de diseño y referencia de la API

Tres microservicios en Java 11 con Spring Boot, cada uno con su propio esquema y usuario en PostgreSQL.

| Servicio | Puerto | Responsabilidad |
|---|---|---|
| `cuentas-service` | 8081 | Cuentas, saldos y movimientos |
| `transferencias-service` | 8082 | Orquestador Saga, idempotencia, Circuit Breaker, outbox y job de recuperación |
| `auditoria-service` | 8083 | Consumidor de SQS con deduplicación |

![Estados de la Saga](img/saga-estados.png)

![Secuencia de una transferencia](img/saga-secuencia.png)

## Decisiones de diseño

### ¿Qué pasa si el crédito da timeout pero sí se aplicó?

La transferencia pasa a `EN_VERIFICACION`. Nunca compensamos a ciegas: el job consulta `GET /internal/operaciones/{id}-C` en cuentas-service. Si el crédito se aplicó, la marca `COMPLETADA`; si no, reintenta el crédito (hasta 3 veces) y recién ahí compensa. Lo probamos con una latencia simulada de 3 s: el crédito se aplicó una sola vez aunque hubo 3 reintentos.

### ¿Por qué es seguro reintentar?

Porque cada operación de dinero lleva un `operacionId` único (`{transferId}-D`, `-C`, `-R`) y la tabla `movimiento` tiene `UNIQUE(operacion_id)`. Si llega dos veces, cuentas-service devuelve el resultado original sin mover el dinero de nuevo. La API pública usa lo mismo con `Idempotency-Key` + hash del cuerpo (misma clave con otro cuerpo da 409).

### ¿Saga orquestada o coreografiada?

Orquestada: transferencias-service es el "director" que llama a cuentas paso a paso y guarda cada estado (con historial) en su base. En la coreografiada cada servicio reacciona a eventos de los otros y no hay un lugar central que sepa en qué va la transferencia; la orquestada es más fácil de seguir, recuperar y explicar.

### ¿Cuándo se abre el circuito?

Resilience4j mira las últimas 10 llamadas a cuentas-service (mínimo 5). Si el 50 % o más fallan por timeout, conexión rechazada o error 5xx, se abre por 10 s: las llamadas fallan al instante con 503, sin saturar al servicio caído. Luego pasa a semiabierto, deja pasar 3 llamadas de prueba y, si salen bien, se cierra. Un 422 de negocio (fondos insuficientes) **no** cuenta como falla.

### ¿Cómo evitan saldos negativos?

El débito es una sola sentencia: `UPDATE cuenta SET saldo = saldo - :monto WHERE id = :id AND saldo >= :monto AND estado = 'ACTIVA'`. Si afecta 0 filas, no hay fondos. Además está `CHECK (saldo >= 0)` en la base como última barrera.

### ¿Cómo funciona el outbox y SQS?

El cambio de estado y el evento se guardan en la misma transacción (tabla `outbox_evento`). Un publicador cada 2 s envía los pendientes a SQS con un `eventId`. Si se cae entre enviar y marcar, el evento sale dos veces; auditoría usa `eventId` como clave primaria y descarta el duplicado. Si un mensaje falla 3 veces, SQS lo manda a la DLQ.

![Circuit Breaker](img/circuit-breaker.png)

![Outbox y SQS](img/outbox.png)

## Modelo de datos

![Modelo de datos](img/modelo-datos.png)

## Referencia de la API

| Método y ruta | Descripción | Respuestas |
|---|---|---|
| `POST /cuentas` | `{ "titular": "...", "saldoInicial": 20000 }` | 201, 400 |
| `GET /cuentas/{id}` · `/saldo` · `/movimientos` | Datos, saldo, movimientos | 200, 404 |
| `GET /cuentas` | Lista de cuentas (sin las cerradas) | 200 |
| `POST /cuentas/{id}/bloquear` · `/desbloquear` · `/cerrar` | Cambia el estado. Cerrar no borra la fila (queda CERRADA con su historial) y no se puede reabrir | 200, 404, 409 |
| `POST /transferencias` + cabecera `Idempotency-Key` | `{ "origenId": 1, "destinoId": 2, "monto": 10000 }` | 201 completada o compensada, 200 duplicado, 202 en verificación, 400, 404, 409, 422, 503 |
| `GET /transferencias/{id}` · `/historial` | Estado y cambios de la Saga | 200, 404 |
| `GET /transferencias?cuentaId=1` | Transferencias de una cuenta | 200 |
| `GET /auditoria/eventos` (`?transferId=`) | Eventos recibidos desde SQS | 200 |

Internos (solo desde la EC2; Nginx los bloquea): `POST /internal/cuentas/{id}/debitos`, `/creditos`, `POST /internal/operaciones/{opId}/reversa`, `GET /internal/operaciones/{opId}`, `GET /internal/outbox`, `POST /internal/outbox/{eventId}/reenviar`.

Configuración de resiliencia (en `transferencias-service/src/main/resources/application.properties`): timeout conexión 1 s y lectura 2 s; retry 3 intentos (200 ms → 400 ms) solo en timeout/5xx; circuit breaker ventana 10, 50 %, 10 s abierto, 3 llamadas en semiabierto; job de recuperación cada 15 s.

## Problemas frecuentes

| Síntoma | Causa probable y solución |
|---|---|
| El gateway responde **502** | Los servicios aún arrancan (espera 1 min) o se cayeron: `docker ps -a` y `docker logs cuentas-service --tail 50` |
| `docker logs` dice *"Found non-empty schema(s) ... without schema history table"* | El esquema ya tenía tablas creadas a mano. Se arregla vaciando ese esquema (borra sus datos) |
| *"password authentication failed"* | `.env.aws` no está o está viejo: vuelve a correr `/opt/nubetransfer/cargar-secretos.sh` y `docker compose ... up -d` |
| Un contenedor no arranca y dice *"failed to initialize logging driver"* | El grupo de logs `/nubetransfer/<servicio>` no existe en CloudWatch o el rol no tiene permiso para escribir en él |
| Eventos no llegan a auditoría | `docker logs transferencias-service | grep -i sqs`. Si dice *"SQS_QUEUE_URL vacio"*, falta el parámetro `/nubetransfer/sqs/queue-url` en SSM |
| El build se queda sin memoria | `docker compose ... build cuentas-service` y luego los otros, de a uno |

Ver logs en vivo: `docker logs -f transferencias-service`.
Reiniciar todo: `docker compose --env-file /opt/nubetransfer/.env.aws -f docker-compose.aws.yml up -d --build`.
