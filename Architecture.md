# Architecture

The system has two Docker containers connected by a private bridge network.

| Part | Description |
|---|---|
| PostgreSQL container | Official `postgres` image. Data is stored in the named volume `sis-pgdata`. |
| Application container | C++ CLI built from the project Dockerfile. It connects to PostgreSQL with libpqxx. |
| Network | Private bridge network `sis-network` shared by both containers. |
| Scripts | Bash scripts create, start, stop, reset and check everything. Docker Compose is not used. |

## Scripts
- `start.sh`: creates network and volume, starts PostgreSQL, waits with `pg_isready`, builds the image, creates the table.
- `stop.sh`: removes containers and network, keeps the data volume.
- `reset.sh`: removes containers, network and the data volume.
- `status.sh`: shows containers, network, volume and database state.
- `test.sh`: runs unit and integration tests.
- `push.sh`: pushes the image to Docker Hub.

## Data
Table `students`: `id` (primary key), `name`, `surname`, `department`, `email` (unique).
Every add, update and delete runs in a database transaction.