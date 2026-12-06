# Week 1 — Lab setup; relational model, keys, constraints

Type every command yourself. When something fails, read the error before asking for help — reading errors is half of a DBA's job.

## Day 1 (Mon) — Theory, 1.5 h

Read and write notes in `notes.md` (this folder) on:

- Relation, tuple, attribute; why tables have no inherent row order
- Keys: super key, candidate key, primary key, natural vs surrogate key, foreign key
- Constraints: `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`, `FOREIGN KEY ... ON DELETE CASCADE / RESTRICT / SET NULL`

Source: *Learning SQL* ch. 1–2, or the PostgreSQL docs, chapter 5.3–5.5 "Constraints".

## Day 2 (Tue) — Start the lab, 1.5 h

```bash
cd ~/www/dba-journey
docker compose up -d
docker compose ps                     # wait until all three say (healthy)
docker compose logs mysql | tail -20  # get used to reading logs
```

Connect to each one and run a "hello":

```bash
docker compose exec mysql mysql -uroot -plabpass -e "SELECT VERSION();"
docker compose exec postgres psql -U postgres -c "SELECT version();"
docker compose exec mongo mongosh -u root -p labpass --quiet --eval "db.version()"
```

Also connect to MySQL **from your host** on the mapped port (your local MySQL client works):

```bash
mysql -h127.0.0.1 -P3307 -uroot -plabpass -e "SELECT @@hostname, @@port;"
```

Question to answer in `notes.md`: why does `@@port` say 3306 when you connected on 3307?

## Day 3 (Wed) — Theory, 1.5 h

- Cardinality: 1:1, 1:N, M:N, and why M:N needs a junction table
- How to read an ER diagram (crow's foot notation)

## Day 4 (Thu) — Load sample data, 1.5 h

```bash
mkdir -p datasets && cd datasets

# MySQL: sakila
curl -LO https://downloads.mysql.com/docs/sakila-db.tar.gz && tar xzf sakila-db.tar.gz
# MySQL: employees (~300k employees, ~4M salary rows)
git clone --depth 1 https://github.com/datacharmer/test_db.git
cd ..

docker compose exec mysql sh -c "mysql -uroot -plabpass < /datasets/sakila-db/sakila-schema.sql"
docker compose exec mysql sh -c "mysql -uroot -plabpass < /datasets/sakila-db/sakila-data.sql"
docker compose exec mysql sh -c "cd /datasets/test_db && mysql -uroot -plabpass < employees.sql"
```

Check that it worked:

```sql
-- mysql -h127.0.0.1 -P3307 -uroot -plabpass
SELECT table_schema, COUNT(*) AS tables,
       ROUND(SUM(data_length + index_length) / 1024 / 1024, 1) AS size_mb
FROM information_schema.tables
WHERE table_schema IN ('sakila', 'employees')
GROUP BY table_schema;
```

(PostgreSQL `pagila` and MongoDB `sample_mflix` can wait until phases 3 and 4.)

## Day 5 (Sat) — Weekly project, 3 h

1. **Draw the ER diagrams** for `sakila` and `employees`. Use DBeaver (install it: `sudo snap install dbeaver-ce` or the .deb from dbeaver.io) → right-click the schema → View Diagram. Export the image to this folder.
2. **Find every constraint** from SQL instead of the GUI:
   ```sql
   SELECT table_name, constraint_name, constraint_type
   FROM information_schema.table_constraints
   WHERE table_schema = 'sakila'
   ORDER BY table_name;

   SELECT table_name, column_name, referenced_table_name, referenced_column_name
   FROM information_schema.key_column_usage
   WHERE table_schema = 'sakila' AND referenced_table_name IS NOT NULL;
   ```
3. **Break the constraints on purpose** and save each error message in `notes.md`:
   - Insert a `rental` with a `customer_id` that doesn't exist
   - Delete a `film` that has inventory. Which rule stops you: `RESTRICT` or `CASCADE`? Check `information_schema.referential_constraints`.
   - Insert a duplicate into a `UNIQUE` column
   - Insert a `NULL` into a `NOT NULL` column, then run `SET SESSION sql_mode = '';` and try again. What changed, and why is that dangerous?
4. **Answer in `notes.md`:** `employees.dept_emp` has a composite primary key. Which columns, and why not a surrogate `id`?

## Day 6 (Sun) — Review, 2 h

- Write a short summary of the week in `notes.md` (what surprised you)
- Ask Claude: "Quiz me on week 1 of my DBA roadmap"
- Commit: `git add -A && git commit -m "Week 1: lab setup, sample data, constraints lab"`

## Done when

- [ ] `docker compose ps` shows 3 healthy containers
- [ ] `sakila` and `employees` loaded, sizes recorded in notes
- [ ] 2 ER diagrams exported
- [ ] 4 constraint violations reproduced and explained
- [ ] Committed and pushed to GitHub

> Linux VM: you already run Linux Mint, so practise `systemctl status docker`, `top`, `df -h`, `journalctl -u docker` on your host this week. A separate Ubuntu Server VM (Multipass: `sudo snap install multipass`) is needed in week 17.
