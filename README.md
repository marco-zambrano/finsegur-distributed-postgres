# FinSegur — Arquitectura PostgreSQL distribuida con replicación SymmetricDS

Entorno completo en Docker de una base de datos financiera distribuida: **3 nodos PostgreSQL** con replicación bidireccional y unidireccional orquestada por **SymmetricDS**, **accesos restringidos por red e IP** y una **API REST** que separa escrituras (nodo maestro) y lecturas (nodo de solo lectura).

Proyecto académico de Bases de Datos Distribuidas; el enunciado completo está en [`exercise.md`](exercise.md).

## Arquitectura

```
                      ┌──────────────┐
   POST /movimientos  │              │  escritura
  ───────────────────▶│  Backend API │────────────▶  pg-master  ◀──┐
   GET  /clientes/:id │  (Node.js)   │                  │  ▲       │  bidireccional
   GET  /auditorias   │              │  lectura         │  │       │  (SymmetricDS)
  ───────────────────▶└──────┬───────┘                  │  │       ▼
                             └────────────▶ pg-readonly ◀┘  └─── pg-trans
                                            (solo lectura)
```

| Servicio | IP interna | Rol |
| --- | --- | --- |
| `pg-master` | 172.25.0.10 | Nodo principal (escritura y origen de la replicación) |
| `pg-trans` | 172.25.0.11 | Nodo transaccional, sincronización **bidireccional** con master |
| `pg-readonly` | 172.25.0.12 | Réplica de **solo lectura** (master → readonly) |
| `symmetricds` | 172.25.0.20 | Motor de replicación |
| `backend` | 172.25.0.30 | API REST (único puerto publicado: `3000`) |

## Modelo de datos

Base `finanzas` con claves **UUID** y relaciones entre `sucursales`, `clientes`, `cuentas`, `movimientos` y `auditorias` (ver [`pg-master/init/init.sql`](pg-master/init/init.sql)).

## Reglas de replicación (SymmetricDS)

Configuradas en [`symmetric-ds/config/symmetric-config.sql`](symmetric-ds/config/symmetric-config.sql) con `sym_channel`, `sym_trigger`, `sym_router` y `sym_trigger_router`:

| Tabla | Dirección |
| --- | --- |
| `clientes` | master → trans, master → readonly |
| `cuentas` | master ⇄ trans, master → readonly |
| `movimientos` | master ⇄ trans |
| `auditorias` | trans → master → readonly |

## Seguridad

- Red Docker privada con subred fija (`172.25.0.0/16`); los puertos de PostgreSQL **no se publican** al host.
- `pg_hba.conf` por nodo que solo admite las IPs internas de SymmetricDS, el backend y el nodo par.
- Usuarios diferenciados con privilegios mínimos: `replica_trans` (escritura) y `replica_read` (solo `SELECT`).
- `postgresql.conf` por nodo con replicación lógica habilitada.
- Credenciales de la API fuera del código, en variables de entorno.

> Las contraseñas incluidas en `docker-compose.yml` y los scripts SQL son valores de laboratorio. No las uses en producción.

## API REST

| Método | Ruta | Conexión usada |
| --- | --- | --- |
| `POST` | `/movimientos` | `pg-master` (escritura) |
| `GET` | `/clientes/:id` | `pg-readonly` (lectura) |
| `GET` | `/auditorias` | `pg-readonly` (lectura) |

Cada petición registra en consola qué nodo atiende la operación.

Ejemplo:

```bash
curl -X POST http://localhost:3000/movimientos \
  -H "Content-Type: application/json" \
  -d '{"cuenta_id": "<uuid-de-cuenta>", "tipo_movimiento": "DEPOSITO", "monto": 150.00}'
```

## Puesta en marcha

1. Copia `api/.env.example` como `api/.env` (variables que lee [`api/server.js`](api/server.js)):

   ```env
   API_PORT=3000
   WRITE_DB_HOST=pg-master
   WRITE_DB_PORT=5432
   WRITE_DB_USER=...
   WRITE_DB_PASSWORD=...
   WRITE_DB_DATABASE=finanzas
   READ_DB_HOST=pg-readonly
   READ_DB_PORT=5432
   READ_DB_USER=...
   READ_DB_PASSWORD=...
   READ_DB_DATABASE=finanzas
   ```

2. Levanta todo el entorno:

   ```bash
   docker compose up -d --build
   ```

3. Validaciones sugeridas (Parte 4 del ejercicio):
   - Insertar en `pg-master` y comprobar el reflejo en `pg-trans` y `pg-readonly`.
   - Insertar en `pg-trans` y verificar la sincronización con `pg-master`.
   - Confirmar que `pg-readonly` rechaza escrituras.
   - Comprobar que desde el host no es posible conectarse a los puertos de PostgreSQL.

## Stack

PostgreSQL 15 · SymmetricDS · Docker Compose · Node.js · Express · `node-postgres`
