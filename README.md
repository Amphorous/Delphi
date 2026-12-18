# Delphi - Deployment Hub

This repo contains the Eureka service registry and the Docker Compose orchestration for the entire RemuriaForHSR platform.

## Prerequisites

- Docker and Docker Compose installed on the host machine
- Access to GHCR (GitHub Container Registry) — the images are private

## Database Topology

Databases run as containers on **orexis** (the always-on host), not on a separate database server:

| Database | Orexis |
|----------|--------|
| MongoDB | `mongo-orexis`, priority 2, plus `mongo-arbiter` (vote-only) |
| Neo4j | `neo4j-orexis` |
| Redis/Valkey | `redis-orexis` |

PhiLia's databases (Valkey, MongoDB, Neo4j) are no longer run from this repo. Since 2026-12-17 they run as Docker containers managed by the PhiLia repo's `services/databases/compose.yaml` (compose project `philia-db`, containers `philia-valkey`, `philia-mongo`, `philia-neo4j`). They are standalone: philia's Mongo is not a replica-set member and its Valkey is not a replica of orexis. See `docs/databases-in-docker-for-remuria.md` in the PhiLia repo.

Bring up the DB containers alongside the app stack on orexis. The replica set is initiated with **only orexis + the arbiter**:
```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml up -d
```

MongoDB keeps a write majority with orexis + the arbiter. If orexis's Neo4j container is ever lost, restore the latest dump (`neo4j/dump.sh`) somewhere and repoint `SPRING_DATA_NEO4J_URI` at it manually; this is a recovery procedure, not a seamless failover.

## Running on your own machine (development)

Every backend looks for its databases on `localhost` unless told otherwise. To change that:

1. Clone all the repos next to each other in one folder.
2. Copy `remuria.env.example` from this repo into that folder, and name the copy `remuria.env`.
3. Set `DB_HOST` to the machine running Redis, MongoDB and Neo4j. Everything else is optional.

For one repo only, copy its `.env.example` to `.env`. That file wins over `remuria.env`. Real environment variables win over both, so the Docker setup below is not affected.

The website has its own `.env.example` in `RemuriaForHSR/remuria-for-hsr`.

## First-time setup

### 1. Clone

```bash
git clone https://github.com/Amphorous/Delphi.git
cd Delphi
```

### 2. Authenticate with GHCR

Create a GitHub Personal Access Token at: GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic). Give it `read:packages` scope.

```bash
echo "YOUR_PAT_HERE" | docker login ghcr.io -u Amphorous --password-stdin
```

### 3. Configure environment

```bash
cp .env.example .env
nano .env
```

Fill in all `CHANGE_ME` values:

| Variable | Description |
|----------|-------------|
| `SPRING_DATA_NEO4J_AUTHENTICATION_PASSWORD` | Neo4j password on Philia |
| `SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_DISCORD_CLIENT_ID` | Discord OAuth app client ID |
| `SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_DISCORD_CLIENT_SECRET` | Discord OAuth app client secret |
| `APPLICATION_SECURITY_USER_KEY_SECRET` | HMAC key for pseudonymous user IDs |
| `APPLICATION_SECURITY_GATEWAY_SIGNING_SECRET` | HMAC key for inter-service signing (must match in Aquila and Celestia) |
| `APPLICATION_FRONTEND_URL_HSR` | Public URL of the frontend (e.g., `https://yourdomain.com` or `http://localhost:3000`) |

Database hosts default to the orexis-local containers (`mongo-orexis`, `neo4j-orexis`, `redis-orexis`) defined in `docker-compose.db.yml` — see "Database Topology" above.

### 4. Pull and start

```bash
docker compose -f docker-compose.yml -f docker-compose.db.yml pull
docker compose -f docker-compose.yml -f docker-compose.db.yml up -d
```

## Verifying

```bash
# Check all containers are running
docker compose ps

# Eureka dashboard (should show DELTA-ME13, AQUILA, TRANSLATOR, IMMERCALC registered)
# Open http://<host>:8761 in a browser

# Admin panel (Spring Boot Admin - per-instance log tabs, IntelliJ-style formatting)
# Open http://<host>:8090 in a browser

# Check logs for a specific service
docker compose logs eureka
docker compose logs celestia
docker compose logs aquila
docker compose logs translator
docker compose logs immercalc
docker compose logs frontend

# Follow logs in real-time
docker compose logs -f celestia
```

## First-time setup on Philia

On philia (a separate clone of this repo from orexis's):

```bash
git clone https://github.com/Amphorous/Delphi.git
cd Delphi
cp .env.philia.example .env.philia
nano .env.philia    # fill in OREXIS_LAN_HOST, PHILIA_LAN_HOST, and the shared secrets (must match orexis's .env)
```

### Databases on Philia

PhiLia's databases (Valkey, MongoDB, Neo4j) are no longer run from this repo. Since 2026-12-17 they run as Docker containers managed by the PhiLia repo's `services/databases/compose.yaml` (compose project `philia-db`, containers `philia-valkey`, `philia-mongo`, `philia-neo4j`). They are standalone: philia's Mongo is not a replica-set member and its Valkey is not a replica of orexis. See `docs/databases-in-docker-for-remuria.md` in the PhiLia repo. Do not run any database containers from this repo on philia: they would fight `philia-db` for ports 6379, 27017, 7474 and 7687.

### Extra load-bearing app instances (celestia, aquila, translator)

Separate, deliberate step - only run this when you actually want philia contributing extra request-handling capacity. These register with orexis's Eureka under the same service names, so Aquila's existing `lb://` routing load-balances across orexis's instances and philia's automatically — no gateway changes needed.

```bash
docker login ghcr.io -u Amphorous --password-stdin   # private images, needed here too
docker compose -f docker-compose.philia.yml --env-file .env.philia pull
docker compose -f docker-compose.philia.yml --env-file .env.philia up -d
```

These instances use a shortened Eureka lease (~15-20s eviction) so Aquila stops routing to them quickly if philia disappears ungracefully; its existing Retry + CircuitBreaker filters absorb the brief window before that.

Stop them:

```bash
docker compose -f docker-compose.philia.yml --env-file .env.philia down
```

## Updating

After new images are pushed to GHCR (via GitHub Actions on push to main):

```bash
docker compose pull
docker compose up -d
```

Only containers with new images will restart.

## Stopping

```bash
# Stop all containers (keeps data/config)
docker compose down

# Stop a single service
docker compose stop celestia
```

## Restarting a single service

```bash
docker compose restart celestia
```

## Manual asset refresh (Celestia)

Trigger a hot-reload of game metadata without restarting:

```bash
docker compose exec celestia curl -X POST localhost:8081/admin/meta/refresh
```

## Rollback to a specific version

Edit `docker-compose.yml` and change the image tag:

```yaml
# Before
image: ghcr.io/amphorous/celestia:latest

# After (rollback to version 1.0.0)
image: ghcr.io/amphorous/celestia:1.0.0
```

Then:

```bash
docker compose up -d
```

## Port mappings

| Service | Container port | Host port | URL |
|---------|---------------|-----------|-----|
| Frontend (nginx) | 80 | 3000 | `http://<host>:3000` |
| Eureka dashboard | 8761 | 8761 | `http://<host>:8761` |
| Aquila (gateway) | 8080 | not exposed | internal only |
| Celestia (backend) | 8081 | not exposed | internal only |
| Translator | 8082 | not exposed | internal only |
| Immercalc | 8083 | not exposed | internal only |

## Troubleshooting

**Container keeps restarting:**
```bash
docker compose logs <service-name>
```

**Eureka shows no registered services:**
Wait 30-60 seconds after startup — services register asynchronously. Check individual service logs for connection errors to Eureka or databases.

**Frontend loads but API calls fail:**
Check that Aquila is registered in Eureka and can reach the backend services. Verify `.env` has correct database hosts.

**Database connection refused:**
Verify the DB containers from `docker-compose.db.yml` are healthy: `docker compose ps mongo-orexis neo4j-orexis redis-orexis`.
