# dba-journey

My 12-month path from PHP developer to Database Administrator (Dec 2026 – Nov 2027).
Every lab and checkpoint project lives here, with measured before/after results.

## Lab

| Engine        | Version | Host port | Shell into it                                        |
|---------------|---------|-----------|------------------------------------------------------|
| MySQL         | 8.4     | 3307      | `docker compose exec mysql mysql -uroot -p`          |
| PostgreSQL    | 17      | 5432      | `docker compose exec postgres psql -U postgres`      |
| MongoDB       | 8.0     | 27017     | `docker compose exec mongo mongosh -u root -p`       |

```bash
cp .env.example .env      # first time only
docker compose up -d      # start
docker compose ps         # all three should be "healthy"
docker compose down -v    # wipe everything and start fresh
```

`./datasets` is mounted at `/datasets` inside every container (git-ignored).

## Progress

| Phase | Months | Topic | Checkpoint |
|---|---|---|---|
| [1](phase-1-sql-foundations/) | Dec – Jan | SQL & relational foundations | ☐ e-commerce schema, 1M+ orders, 15 queries |
| [2](phase-2-mysql/) | Feb – Mar | MySQL deep dive | ☐ tuning report + failover drill |
| [3](phase-3-postgresql/) | Apr – May | PostgreSQL deep dive | ☐ Patroni cluster + 3am runbook |
| [4](phase-4-mongodb/) | Jun – Jul | MongoDB & NoSQL | ☐ sharded cluster + Redis cache |
| [5](phase-5-operations/) | Aug – Sep | Production operations | ☐ zero-downtime MySQL → PostgreSQL migration |
| [6](phase-6-portfolio/) | Oct – Nov | Portfolio, certification, interviews | ☐ first application sent |
