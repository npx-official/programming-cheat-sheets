# SQL — Cheat Sheet

> Declarative relational query language — PostgreSQL 16 first, with MySQL 8 and SQLite differences noted.

## 1) Overview

| Aspect | Notes |
|---|---|
| Paradigm | Declarative, set-based: you describe the result, the planner chooses the execution plan |
| Typing | Strong, static schema; casts are explicit or governed by assignment rules |
| Execution | Parse → rewrite → plan/optimize → execute; reads use MVCC snapshots |
| Standard | SQL:2023; every engine extends it (PL/pgSQL, T-SQL, PL/SQL) |
| Storage | Heap tables + indexes + WAL; InnoDB clustered index (MySQL); one file (SQLite) |
| Typical use | OLTP apps, reporting, analytics, job queues, JSON documents (JSONB), embedded (SQLite) |

- SQL alone has no loops or variables; procedural extensions add them (PL/pgSQL, T-SQL, MySQL routines).
- The same statement can be fast or slow depending on indexes, statistics and data volume — always measure.
- Versions referenced here: PostgreSQL 16 (2023), 17 (2024), 18 (2025); MySQL 8.0/8.4 LTS; SQLite 3.45+.

## 2) Install, clients & connection

```bash
# Debian/Ubuntu
sudo apt install postgresql postgresql-client
# macOS
brew install postgresql@16
# Docker
docker run --name pg -e POSTGRES_PASSWORD=secret -p 5432:5432 -d postgres:16

# MySQL / SQLite
sudo apt install mysql-server mysql-client sqlite3
docker run --name mysql -e MYSQL_ROOT_PASSWORD=secret -p 3306:3306 -d mysql:8
```

```bash
# PostgreSQL
psql -h localhost -p 5432 -U app -d appdb
psql "postgresql://app:secret@localhost:5432/appdb?sslmode=require"
psql -c "SELECT version();"
psql -v ON_ERROR_STOP=1 -f schema.sql
PGPASSWORD=secret psql -h db -U app -d app -c '\dt'

# MySQL
mysql -h 127.0.0.1 -P 3306 -u app -p appdb
mysql --defaults-extra-file=~/.my.cnf appdb < dump.sql

# SQLite
sqlite3 app.db
sqlite3 app.db ".tables"
```

| URI / DSN | Example |
|---|---|
| PostgreSQL URI | `postgresql://user:pass@host:5432/dbname?sslmode=require` |
| libpq keyword DSN | `host=db port=5432 dbname=app user=app password=secret sslmode=verify-full` |
| MySQL DSN | `mysql://user:pass@host:3306/dbname` |
| SQLite path | `file:app.db?mode=rwc` (URI mode) |

### Interactive meta-commands

| Task | psql | mysql | sqlite3 |
|---|---|---|---|
| List databases | `\l` | `SHOW DATABASES;` | n/a (files) |
| Connect | `\c appdb` | `USE appdb;` | `.open app.db` |
| List tables | `\dt` | `SHOW TABLES;` | `.tables` |
| Describe table | `\d users`, `\d+ users` | `DESCRIBE users;` | `.schema users` |
| List schemas | `\dn` | `SHOW DATABASES;` | `.databases` |
| List functions | `\df` | `SHOW FUNCTION STATUS;` | n/a |
| List roles | `\du` | `SELECT user, host FROM mysql.user;` | n/a |
| Extensions | `\dx` | `SHOW PLUGINS;` | n/a |
| Run file | `\i schema.sql` | `source schema.sql` | `.read schema.sql` |
| Edit buffer | `\e` | `edit` | n/a |
| Expanded output | `\x` | `\G` terminator | `.mode box` |
| Timing | `\timing` | `SHOW PROFILES;` | `.timer on` |
| Repeat query | `\watch 5` | n/a | n/a |
| Quit | `\q` | `quit` | `.quit` |

- `\copy` is client-side (your permissions); `COPY` is server-side (needs `pg_read_server_files` or superuser).
- `\gexec` executes a query whose result is SQL text — handy for generated DDL.

### GUI, CLI and ecosystem tools

- GUI: pgAdmin, DBeaver, DataGrip, TablePlus, Beekeeper Studio, HeidiSQL (MySQL), DB Browser for SQLite.
- Better CLIs: pgcli, mycli, litecli (autocomplete + syntax highlighting).
- Migration tools: Flyway, Liquibase, Alembic (SQLAlchemy), Django migrations, Rails ActiveRecord, Prisma Migrate, golang-migrate, Sqitch, Atlas.
- ORMs: SQLAlchemy, Django ORM, ActiveRecord, Hibernate/JPA, Prisma, Sequelize, TypeORM, GORM, Ecto.
- Drivers: psycopg 3, asyncpg, node-postgres (`pg`), pgx (Go), JDBC, mysql2, better-sqlite3.
- An ORM writes SQL for you; learn to read `EXPLAIN` output and the generated query log anyway.

## 3) Syntax, identifiers & keywords

```sql
-- line comment
/* block comment (nested in PostgreSQL) */

SELECT id, email AS mail
FROM public.users u          -- schema-qualified, alias without AS
WHERE u.active
ORDER BY u.id DESC
LIMIT 10;
```

- Statements end with `;`. Keywords are case-insensitive; unquoted identifiers fold to lowercase in PostgreSQL.
- `"MixedCase"` is case-sensitive; `'text'` is a string literal; `$$body$$` is dollar quoting (function bodies).
- Identifier pattern: `[A-Za-z_][A-Za-z0-9_$]*`. PostgreSQL truncates to 63 bytes; MySQL allows 64 chars; SQLite has no practical limit.
- Use `SELECT * FROM pg_get_keywords();` to check reserved words; quote with `"..."` (PostgreSQL/SQLite) or backticks (MySQL).
- `NULL` means unknown, not empty; `TRUE`/`FALSE` are boolean literals.
- Statement families: DDL (`CREATE`, `ALTER`, `DROP`), DML (`INSERT`, `UPDATE`, `DELETE`, `MERGE`), DQL (`SELECT`), DCL (`GRANT`, `REVOKE`), TCL (`BEGIN`, `COMMIT`, `ROLLBACK`).

| Naming convention | Example |
|---|---|
| Tables plural snake_case | `order_items` |
| Columns singular snake_case | `created_at`, `user_id` |
| Primary key | `id` |
| Foreign key | `<table>_id` (`user_id`) |
| Index | `idx_<table>_<columns>` |
| Unique / FK / check constraint | `uq_`, `fk_`, `ck_` prefixes |

## 4) Data types & literals

### Numeric

| Type | Size | Range / precision |
|---|---|---|
| `smallint` (`int2`) | 2 bytes | -32768 … 32767 |
| `integer` (`int`, `int4`) | 4 bytes | -2147483648 … 2147483647 |
| `bigint` (`int8`) | 8 bytes | -9223372036854775808 … 9223372036854775807 |
| `numeric(p,s)` / `decimal` | variable | exact; p ≤ 131072 digits, s ≤ 16383 (PostgreSQL) |
| `real` (`float4`) | 4 bytes | ~6 significant digits |
| `double precision` (`float8`) | 8 bytes | ~15 significant digits |
| `smallserial` / `serial` / `bigserial` | 2/4/8 | legacy autoincrement (sequence + default) |

- Money: `numeric(12,2)`, never `real`/`double`. `money` is locale-dependent — avoid.
- MySQL adds `TINYINT`, `MEDIUMINT`, `UNSIGNED` variants, `DECIMAL`; SQLite stores `INTEGER`/`REAL`/`NUMERIC` with dynamic width and no true decimal type (store cents as integer or text).

### Text, boolean, binary

| Type | Notes |
|---|---|
| `text` | unlimited length (≈1 GB), no padding |
| `varchar(n)` | limit in characters; same performance as `text` in PostgreSQL |
| `char(n)` | blank-padded fixed length — comparisons ignore trailing spaces |
| `boolean` | `TRUE`/`FALSE`/`NULL`; PostgreSQL also accepts `t`, `f`, `yes`, `no`, `1`, `0` |
| `bytea` | binary: `'\xDEADBEEF'` or `decode('DEADBEEF','hex')` |

- MySQL: `VARCHAR(n)` up to 65535 bytes per row; `TEXT`/`BLOB` stored off-page; prefer `utf8mb4`.
- MySQL has no real boolean — `TINYINT(1)` with 0/1; SQLite has no boolean type, use 0/1 (`TRUE`/`FALSE` keywords since 3.23).
- SQLite has no length enforcement; `VARCHAR(50)` is just affinity.

### Date and time

| Type | Meaning |
|---|---|
| `date` | calendar date |
| `time` / `timetz` | time of day, with/without zone |
| `timestamp` | date + time, no zone |
| `timestamptz` | instant, stored as UTC, displayed in session `TimeZone` |
| `interval` | duration (`'1 day 02:30:00'`) |

```sql
SELECT DATE '2026-01-31',
       TIME '12:30:00',
       TIMESTAMP '2026-01-31 12:30:00',
       TIMESTAMPTZ '2026-01-31 12:30:00+01',
       INTERVAL '1 day 2 hours';
```

- MySQL: `DATETIME` (no zone) vs `TIMESTAMP` (converted to UTC, range ends 2038); `TIME`, `YEAR`.
- SQLite: no date type; store ISO-8601 `TEXT`, Unix epoch `INTEGER`, or Julian day `REAL`, and use `date()`/`datetime()`/`strftime()`.

### UUID, JSON, arrays, enums

| Type | PostgreSQL | MySQL 8 | SQLite |
|---|---|---|---|
| UUID | `uuid` + `gen_random_uuid()` | `CHAR(36)` or `BINARY(16)` | `TEXT`/`BLOB` |
| JSON | `json` (text) / `jsonb` (binary, indexable) | `JSON` | `TEXT` + JSON functions |
| Array | `int[]`, `text[][]`, `ARRAY[1,2,3]`, `'{1,2,3}'` | `JSON` or child table | `JSON` or child table |
| Enum | `CREATE TYPE mood AS ENUM (...)` | inline `ENUM(...)` | `CHECK (x IN (...))` |

```sql
CREATE TYPE mood AS ENUM ('sad', 'ok', 'happy');
ALTER TYPE mood ADD VALUE 'great';              -- PG 12+, cannot be used in same transaction

SELECT ARRAY[1, 2, 3] AS a, '{1,2,3}'::int[] AS b;
SELECT '{"k": [1, 2]}'::jsonb;
SELECT '\xDEADBEEF'::bytea;
```

- PostgreSQL extras: `inet`, `cidr`, `macaddr`, `tsvector`/`tsquery`, range types (`int4range`, `tstzrange`), multiranges (PG 14+), `bit`/`varbit`, `xml`, geometric types; `citext` and `hstore` are extensions.
- Domains wrap a type with constraints: `CREATE DOMAIN email AS text CHECK (VALUE ~ '^[^@]+@[^@]+$');`

## 5) Casting & formatting

```sql
SELECT '42'::int, CAST('42' AS integer), 42::text;
SELECT 7 / 2 AS int_div,          -- 3 (integer division)
       7 / 2.0 AS numeric_div,    -- 3.5
       7 % 2 AS remainder;
SELECT round(2.5),                -- 3 (numeric rounds half away from zero)
       round(2.5::double precision), -- 2 (banker's rounding in float8)
       round(123.456, 2);         -- 123.46

SELECT to_char(now(), 'YYYY-MM-DD HH24:MI:SS');
SELECT to_char(1234.5, 'FM999,999.00');
SELECT to_number('1.234,56', 'FM999G999D99');
```

- `::` is PostgreSQL shorthand; standard is `CAST(x AS type)`.
- MySQL: `CAST(x AS SIGNED | UNSIGNED | CHAR | DECIMAL(10,2) | DATETIME | JSON)`.
- SQLite: `CAST(x AS INTEGER | REAL | TEXT | BLOB)` plus column affinity rules; values can change type per row.
- Casting a string to a number raises `22P02 invalid_text_representation` on bad input. Validate first:

```sql
SELECT CASE WHEN v ~ '^\d+$' THEN v::int END FROM t;
SELECT pg_input_is_valid('abc', 'integer');        -- false (PG 16+)
SELECT * FROM pg_input_error_info('abc', 'integer');
```

- Formatting numbers/dates is locale-aware; set `lc_monetary`/`lc_time` deliberately or format in the application.
- `NULL::int` is fine; `COALESCE(x, 0)` is the usual defaulting idiom.

## 6) DDL — databases, schemas, tables

```sql
CREATE DATABASE appdb WITH ENCODING 'UTF8' TEMPLATE template0;
ALTER DATABASE appdb SET timezone = 'UTC';
DROP DATABASE IF EXISTS appdb;            -- cannot run while connected to it

CREATE SCHEMA app AUTHORIZATION app_owner;
SET search_path TO app, public;
SHOW search_path;                          -- "app, public"
```

```sql
CREATE TABLE app.users (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email       text NOT NULL,
  name        text NOT NULL,
  active      boolean NOT NULL DEFAULT true,
  score       integer CHECK (score >= 0),
  created_at  timestamptz NOT NULL DEFAULT now()
) WITH (fillfactor = 90);
```

```sql
CREATE TABLE users_archive (LIKE app.users INCLUDING ALL);   -- copy structure
CREATE TABLE active_users AS SELECT * FROM app.users WHERE active;  -- CTAS
CREATE UNLOGGED TABLE staging (id bigint, payload jsonb);     -- no WAL, truncates on crash
CREATE TEMP TABLE tmp_ids (id bigint) ON COMMIT DROP;
```

```sql
ALTER TABLE app.users ADD COLUMN phone text;
ALTER TABLE app.users ALTER COLUMN phone TYPE varchar(32) USING phone::varchar(32);
ALTER TABLE app.users ALTER COLUMN phone SET NOT NULL;
ALTER TABLE app.users ALTER COLUMN phone DROP NOT NULL;
ALTER TABLE app.users ALTER COLUMN active SET DEFAULT false;
ALTER TABLE app.users RENAME COLUMN name TO full_name;
ALTER TABLE app.users SET SCHEMA archive;
ALTER TABLE app.users DROP COLUMN phone CASCADE;

DROP TABLE IF EXISTS app.sessions;
TRUNCATE TABLE app.logs RESTART IDENTITY CASCADE;
```

```sql
-- declarative partitioning (PG 10+)
CREATE TABLE events (
  id         bigint GENERATED ALWAYS AS IDENTITY,
  created_at date NOT NULL,
  payload    jsonb
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2026_01 PARTITION OF events
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```

- MySQL: `CREATE DATABASE appdb CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;`, `ENGINE=InnoDB`, `ALTER TABLE ... MODIFY COLUMN`, `RENAME TABLE a TO b`.
- SQLite: one file per database; `ATTACH DATABASE 'other.db' AS other;`. `ALTER TABLE` only supports `ADD COLUMN`, `RENAME COLUMN` (3.25+), `DROP COLUMN` (3.35+), `RENAME TO`; other changes need the recreate-copy-rename pattern.
- DDL is transactional in PostgreSQL and SQLite; MySQL DDL causes an implicit commit.

## 7) Constraints, keys & generated columns

```sql
CREATE TABLE orders (
  id          bigint GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  user_id     bigint NOT NULL REFERENCES users(id)
                ON DELETE CASCADE ON UPDATE RESTRICT,
  code        text NOT NULL,
  total       numeric(12,2) NOT NULL CHECK (total >= 0),
  status      text NOT NULL DEFAULT 'new',
  created_at  timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT uq_orders_code UNIQUE (code),
  CONSTRAINT ck_orders_status CHECK (status IN ('new', 'paid', 'shipped'))
);
```

| Constraint | Purpose / notes |
|---|---|
| `NOT NULL` | reject NULL; default is nullable |
| `DEFAULT` | expression evaluated per row (`now()`, `gen_random_uuid()`) |
| `PRIMARY KEY` | unique + not null; one per table |
| `UNIQUE` | allows multiple NULLs in PostgreSQL (one NULL in SQL Server) |
| `FOREIGN KEY` | referential integrity; actions: `CASCADE`, `SET NULL`, `SET DEFAULT`, `RESTRICT`, `NO ACTION` |
| `CHECK` | row predicate; `NOT VALID` then `VALIDATE CONSTRAINT` avoids a long lock |
| `EXCLUDE` | PostgreSQL only: prevent overlapping ranges/values (needs GiST) |
| `DEFERRABLE` | check at `COMMIT` instead of per statement (FK/unique) |

```sql
-- no two bookings of the same room may overlap
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE bookings ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (room_id WITH =, tstzrange(starts_at, ends_at) WITH &&);
```

- PostgreSQL does **not** auto-index foreign key columns — add an index on every FK you join or cascade through.
- Identity vs serial:

```sql
id bigint GENERATED ALWAYS AS IDENTITY;   -- SQL standard, PG 10+, rejects manual inserts
id bigint GENERATED BY DEFAULT AS IDENTITY; -- allows explicit values
id bigserial;                              -- legacy: sequence + DEFAULT nextval()
```

- `OVERRIDING SYSTEM VALUE` allows explicit values into a `GENERATED ALWAYS` column.
- Generated columns (PG 12+, stored only until PG 18 adds virtual):

```sql
total numeric GENERATED ALWAYS AS (qty * price) STORED;
```

- MySQL: `AUTO_INCREMENT`, `GENERATED ALWAYS AS (...) STORED|VIRTUAL`, `UNIQUE KEY`, `FOREIGN KEY ... ON DELETE`.
- SQLite: `INTEGER PRIMARY KEY` aliases `rowid`; `AUTOINCREMENT` only prevents rowid reuse; `PRAGMA foreign_keys = ON;` is required per connection; generated columns since 3.31.

## 8) DML — INSERT, UPDATE, DELETE, MERGE

```sql
INSERT INTO users (email, name)
VALUES ('a@example.com', 'A'), ('b@example.com', 'B')
RETURNING id, email;

INSERT INTO users (email) VALUES ('c@example.com')
ON CONFLICT (email) DO NOTHING;

INSERT INTO counters (key, n) VALUES ('hits', 1)
ON CONFLICT (key) DO UPDATE
  SET n = counters.n + EXCLUDED.n
RETURNING n;

INSERT INTO users_archive (id, email)
SELECT id, email FROM users WHERE deleted_at IS NOT NULL;
```

- `ON CONFLICT` needs a unique or exclusion index on the conflict target; `EXCLUDED` is the proposed row.
- Conditional upsert: `DO UPDATE SET ... WHERE counters.n < 100`.
- MySQL: `INSERT ... ON DUPLICATE KEY UPDATE n = n + VALUES(n)` (deprecated) or row alias `INSERT ... AS new ... SET n = n + new.n` (8.0.19+); `REPLACE INTO` deletes then inserts (destructive); `INSERT IGNORE` swallows errors.
- SQLite: `INSERT ... ON CONFLICT (col) DO UPDATE SET ...` (3.24+), `INSERT OR IGNORE/REPLACE`, `RETURNING` (3.35+).
- `RETURNING` works for `INSERT`/`UPDATE`/`DELETE` in PostgreSQL and SQLite; MySQL has no `RETURNING` (MariaDB does).

```sql
UPDATE users
SET active = false, updated_at = now()
WHERE last_login < now() - interval '90 days'
RETURNING id;

UPDATE orders o
SET total = o.total * 1.1
FROM users u
WHERE u.id = o.user_id AND u.country = 'MA';

UPDATE t SET (a, b) = (1, 2) WHERE id = 1;   -- row-wise assignment
```

- MySQL has no `UPDATE ... FROM`: use `UPDATE orders o JOIN users u ON u.id = o.user_id SET ...`.
- SQLite supports `UPDATE ... FROM` since 3.33.
- If the `FROM`/join matches a target row more than once, the result is nondeterministic — make the join unique.

```sql
DELETE FROM sessions WHERE expires_at < now() RETURNING id;

DELETE FROM orders o
USING users u
WHERE u.id = o.user_id AND u.deleted_at IS NOT NULL;
```

- `TRUNCATE` is much faster than `DELETE` but takes `ACCESS EXCLUSIVE` and is not MVCC-safe for concurrent readers.
- Test destructive statements by running the same `WHERE` as a `SELECT` and inside a transaction first.

```sql
-- MERGE (PostgreSQL 15+, SQL:2003)
MERGE INTO customers c
USING staging s ON c.id = s.id
WHEN MATCHED AND s.deleted THEN DELETE
WHEN MATCHED THEN UPDATE SET name = s.name, updated_at = now()
WHEN NOT MATCHED THEN INSERT (id, name) VALUES (s.id, s.name);
```

## 9) SELECT & logical evaluation order

| Order | Clause | Sees |
|---|---|---|
| 1 | `FROM` / `JOIN` | base tables, produce rows |
| 2 | `WHERE` | individual rows (no aggregates, no aliases) |
| 3 | `GROUP BY` | groups |
| 4 | `HAVING` | groups + aggregates |
| 5 | `WINDOW` | named window definitions |
| 6 | `SELECT` | expressions, aliases |
| 7 | `DISTINCT` | deduplicate output rows |
| 8 | `ORDER BY` | aliases and expressions |
| 9 | `LIMIT` / `OFFSET` | final row count |

```sql
SELECT u.country,
       count(*) AS orders,
       sum(o.total) AS revenue
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.created_at >= date '2026-01-01'
  AND o.status = 'paid'
GROUP BY u.country
HAVING sum(o.total) > 1000
ORDER BY revenue DESC
LIMIT 10 OFFSET 0;
```

```sql
SELECT DISTINCT country FROM users;
SELECT DISTINCT ON (user_id) user_id, created_at, status   -- PostgreSQL
FROM orders ORDER BY user_id, created_at DESC;

SELECT * FROM users ORDER BY score DESC NULLS LAST, name;
SELECT * FROM users ORDER BY name COLLATE "en_US.utf8";
SELECT * FROM (VALUES (1, 'a'), (2, 'b')) AS t(id, label);
```

- `DISTINCT ON` keeps the first row per group according to `ORDER BY`; MySQL emulates it with `GROUP BY` + `ANY_VALUE()` or a window function.
- MySQL supports `NULLS FIRST/LAST`? No — emulate with `ORDER BY col IS NULL, col`. SQLite supports `NULLS FIRST/LAST` since 3.30.
- `ORDER BY 1` (ordinal) works but breaks when the select list changes; prefer names.
- `LIMIT n OFFSET m` is PostgreSQL/SQLite; standard is `FETCH FIRST n ROWS ONLY`; MySQL also accepts `LIMIT m, n`.
- `LIMIT` without `ORDER BY` returns an arbitrary set of rows.
- `TABLESAMPLE SYSTEM (1)` reads a random sample of pages (PostgreSQL).

## 10) Joins & set operations

| Join | Returns |
|---|---|
| `INNER JOIN` | rows matching on both sides |
| `LEFT JOIN` | all left rows, NULLs when no match |
| `RIGHT JOIN` | all right rows |
| `FULL OUTER JOIN` | all rows from both sides |
| `CROSS JOIN` | Cartesian product |
| `LATERAL` | correlated subquery per left row |

```sql
SELECT u.id, u.name, o.total
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.status = 'paid';

SELECT u.id, count(o.id) AS n
FROM users u
LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'paid'
GROUP BY u.id;

-- anti-join: users with no orders
SELECT u.*
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;

-- semi-join
SELECT u.* FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

- A condition in `ON` filters the joined side; the same condition in `WHERE` turns an outer join into an inner join.
- `USING (id)` merges the join column; `NATURAL JOIN` joins every same-named column — avoid it in production queries.

```sql
-- latest 3 orders per user (correlated LATERAL)
SELECT u.id, o.id AS order_id, o.total
FROM users u
CROSS JOIN LATERAL (
  SELECT id, total FROM orders o
  WHERE o.user_id = u.id
  ORDER BY created_at DESC
  LIMIT 3
) o;
```

- MySQL supports `LATERAL` since 8.0.14; SQLite has no `LATERAL` — use a correlated subquery or a window function.
- MySQL has no `FULL OUTER JOIN`; emulate with `LEFT JOIN ... UNION ALL ... WHERE right.id IS NULL`.

```sql
SELECT email FROM users
UNION            -- deduplicates (sort/hash)
SELECT email FROM leads;

SELECT email FROM users
UNION ALL        -- keeps duplicates, cheaper
SELECT email FROM leads;

SELECT id FROM a INTERSECT SELECT id FROM b;
SELECT id FROM a EXCEPT SELECT id FROM b;      -- Oracle: MINUS
```

- Set operations require the same column count and compatible types; `ORDER BY`/`LIMIT` apply to the whole result.
- `INTERSECT ALL` / `EXCEPT ALL` keep multiplicity (PostgreSQL).
- MySQL added `INTERSECT`/`EXCEPT` in 8.0.31; SQLite has all four.

## 11) Subqueries & CTEs

```sql
-- scalar subquery
SELECT u.name,
       (SELECT count(*) FROM orders o WHERE o.user_id = u.id) AS order_count
FROM users u;

-- IN / NOT IN
SELECT * FROM users
WHERE id IN (SELECT user_id FROM orders WHERE total > 100);

-- EXISTS / NOT EXISTS (NULL-safe, usually better)
SELECT * FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- ANY / ALL
SELECT * FROM orders
WHERE total > ALL (SELECT total FROM orders WHERE user_id = 1);
```

- `NOT IN (subquery)` returns no rows if the subquery yields a NULL; prefer `NOT EXISTS`.
- `EXISTS` stops at the first match; the planner turns `IN`/`EXISTS` into semi-joins.

```sql
WITH paid AS (
  SELECT user_id, sum(total) AS spent
  FROM orders
  WHERE status = 'paid'
  GROUP BY user_id
)
SELECT u.name, p.spent
FROM users u
JOIN paid p ON p.user_id = u.id
ORDER BY p.spent DESC;
```

- PostgreSQL 12+ inlines CTEs by default; `WITH x AS MATERIALIZED (...)` forces a barrier, `NOT MATERIALIZED` forces inlining.
- A CTE is visible only to the statement that follows it; chain several with commas.
- MySQL 8.0+ and SQLite 3.8.3+ support CTEs.

```sql
WITH RECURSIVE tree AS (
  SELECT id, parent_id, 1 AS depth, ARRAY[id] AS path
  FROM nodes
  WHERE parent_id IS NULL
  UNION ALL
  SELECT n.id, n.parent_id, t.depth + 1, t.path || n.id
  FROM nodes n
  JOIN tree t ON n.parent_id = t.id
  WHERE NOT n.id = ANY(t.path)          -- cycle guard
)
SELECT * FROM tree ORDER BY depth, id;
```

- `UNION ALL` in the recursive term is required for iteration; `UNION` would deduplicate and can loop forever on unstable data.
- PostgreSQL 14+ has `CYCLE id SET is_cycle USING path` to detect cycles declaratively.
- Data-modifying CTEs (PostgreSQL only) run in the same snapshot:

```sql
WITH moved AS (
  DELETE FROM jobs WHERE status = 'done' RETURNING *
)
INSERT INTO jobs_archive SELECT * FROM moved;
```

## 12) Aggregation & grouping sets

```sql
SELECT country,
       count(*)            AS users,
       count(email)        AS with_email,     -- ignores NULL
       count(DISTINCT city) AS cities,
       avg(age)            AS avg_age,
       min(created_at)     AS first_seen
FROM users
GROUP BY country
HAVING count(*) > 100
ORDER BY users DESC;
```

| Aggregate | Notes |
|---|---|
| `count(*)` | rows, including all-NULL rows |
| `count(col)` | non-NULL values only |
| `sum`, `avg` | `avg` of integers is `numeric` in PostgreSQL |
| `bool_and`, `bool_or`, `every` | boolean rollups |
| `string_agg(col, ', ' ORDER BY col)` | concatenate per group |
| `array_agg(col)`, `jsonb_agg(col)`, `jsonb_object_agg(k, v)` | collect into arrays/JSON |
| `percentile_cont(0.5) WITHIN GROUP (ORDER BY x)` | median/interpolation |
| `mode() WITHIN GROUP (ORDER BY x)` | most frequent value |
| `stddev_*`, `variance`, `corr`, `regr_slope` | statistics |

```sql
SELECT
  count(*) FILTER (WHERE status = 'paid')  AS paid,
  count(*) FILTER (WHERE status = 'new')   AS new,
  count(*)                                 AS total
FROM orders;
```

```sql
-- subtotals: country, then city, then grand total
SELECT country, city, sum(total) AS revenue
FROM orders
GROUP BY ROLLUP (country, city)
ORDER BY country NULLS LAST, city NULLS LAST;

SELECT country, city, sum(total)
FROM orders
GROUP BY GROUPING SETS ((country), (city), ());
```

- `GROUPING(col)` returns 1 when the column was rolled up into a NULL, distinguishing a real NULL from a subtotal.
- MySQL supports `GROUP BY ... WITH ROLLUP` and `GROUPING()` but not `GROUPING SETS`/`CUBE`; SQLite has none of them.
- Every non-aggregated select column must appear in `GROUP BY` (MySQL enforces this with `ONLY_FULL_GROUP_BY`, on by default in 8.0).

## 13) Window functions

```sql
SELECT
  id,
  user_id,
  total,
  row_number() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn,
  rank()       OVER (ORDER BY total DESC)                            AS rank,
  dense_rank() OVER (ORDER BY total DESC)                            AS dense_rank,
  lag(total, 1, 0) OVER (PARTITION BY user_id ORDER BY created_at)   AS prev_total,
  lead(total)      OVER (PARTITION BY user_id ORDER BY created_at)   AS next_total,
  sum(total)       OVER (PARTITION BY user_id)                       AS user_total,
  sum(total)       OVER (ORDER BY created_at
                         ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)   AS rolling_7
FROM orders;
```

| Function | Result |
|---|---|
| `row_number()` | 1, 2, 3 … unique per partition |
| `rank()` | ties share a rank, then a gap (1, 1, 3) |
| `dense_rank()` | ties share a rank, no gap (1, 1, 2) |
| `ntile(n)` | bucket number 1..n |
| `lag(col, offset, default)` / `lead(...)` | previous/next row value |
| `first_value` / `last_value` / `nth_value` | value at frame edge |
| `percent_rank` / `cume_dist` | relative rank / cumulative distribution |

```sql
-- top 3 per country
SELECT *
FROM (
  SELECT u.*,
         row_number() OVER (PARTITION BY country ORDER BY score DESC) AS rn
  FROM users u
) t
WHERE rn <= 3;

-- latest row per user
SELECT DISTINCT ON (user_id) *
FROM orders
ORDER BY user_id, created_at DESC;
```

- Default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`; `last_value` therefore returns the current row unless you specify `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
- Frames: `ROWS` (physical rows), `RANGE` (value peers), `GROUPS` (peer groups, PG 11+); `EXCLUDE CURRENT ROW | TIES | GROUP`.
- Named windows keep queries readable:

```sql
SELECT sum(total) OVER w, avg(total) OVER w
FROM orders
WINDOW w AS (PARTITION BY user_id ORDER BY created_at);
```

- Window functions run after `WHERE`/`GROUP BY`/`HAVING` and before `ORDER BY`/`LIMIT`; they cannot appear in `WHERE` — wrap the query in a subquery or CTE.
- `sum(total) OVER ()` gives the grand total for percent-of-total calculations.
- MySQL 8.0+ and SQLite 3.25+ support window functions; MariaDB 10.2+.

## 14) Operators & precedence

| Group | Operators |
|---|---|
| Arithmetic | `+ - * / %`, `^` (power), `|/` (sqrt), `||/` (cbrt), `@` (abs), `div`/`mod` (MySQL) |
| Comparison | `= <> != < <= > >=`, `IS [NOT] NULL`, `IS [NOT] DISTINCT FROM` |
| Range / set | `BETWEEN ... AND ...`, `IN (...)`, `NOT IN`, `ANY`, `ALL`, `SOME` |
| Pattern | `LIKE`, `ILIKE` (PG), `SIMILAR TO`, `~ ~* !~ !~*` (regex) |
| Logical | `AND`, `OR`, `NOT` (three-valued) |
| String | `||` concat (PG/SQLite); MySQL `CONCAT()` (`||` is OR unless `PIPES_AS_CONCAT`) |
| Bitwise | `& | # << >> ~` (PG uses `#` for XOR; MySQL uses `^`) |
| JSON | `-> ->> #> #>> @> <@ ? ?| ?& #-` |
| Array / range | `@> <@ && ||` |

Precedence, highest to lowest:

| Level | Operators | Associativity |
|---|---|---|
| 1 | `.` (column/table separator) | left |
| 2 | `::` cast | left |
| 3 | `[ ]` array subscript | left |
| 4 | unary `+ -` | right |
| 5 | `^` | left |
| 6 | `* / %` | left |
| 7 | `+ -` | left |
| 8 | any other operator (`||`, `->`, `@>`, …) | left |
| 9 | `BETWEEN`, `IN`, `LIKE`, `ILIKE`, `SIMILAR TO` | — |
| 10 | `< > = <= >= <>` | — |
| 11 | `IS`, `ISNULL`, `NOTNULL` | — |
| 12 | `NOT` | right |
| 13 | `AND` | left |
| 14 | `OR` | left |

- Add parentheses whenever mixing `AND`/`OR` — precedence bugs are silent.
- Three-valued logic:

| `a AND b` | TRUE | FALSE | NULL |
|---|---|---|---|
| TRUE | TRUE | FALSE | NULL |
| FALSE | FALSE | FALSE | FALSE |
| NULL | NULL | FALSE | NULL |

| `a OR b` | TRUE | FALSE | NULL |
|---|---|---|---|
| TRUE | TRUE | TRUE | TRUE |
| FALSE | TRUE | FALSE | NULL |
| NULL | TRUE | NULL | NULL |

- `NOT NULL` is `NULL`; `NULL = NULL` is `NULL`, so `WHERE x = NULL` never matches. Use `IS NULL` or `IS NOT DISTINCT FROM`.
- `!=` and `<>` are equivalent; `<>` is standard.

## 15) Strings, regex & full-text search

| Task | PostgreSQL | MySQL 8 | SQLite |
|---|---|---|---|
| Length | `length(s)`, `char_length(s)` | `CHAR_LENGTH(s)` | `length(s)` |
| Bytes | `octet_length(s)` | `LENGTH(s)` | `length(CAST(s AS BLOB))` |
| Case | `lower`, `upper`, `initcap` | `LOWER`, `UPPER` | `lower`, `upper` |
| Trim | `trim`, `ltrim`, `rtrim`, `btrim` | `TRIM`, `LTRIM`, `RTRIM` | `trim`, `ltrim`, `rtrim` |
| Substring | `substring(s from 2 for 3)`, `substr` | `SUBSTRING(s,2,3)` | `substr(s,2,3)` |
| Position | `position('x' in s)`, `strpos` | `LOCATE('x', s)`, `INSTR` | `instr(s,'x')` |
| Replace | `replace(s, 'a', 'b')` | `REPLACE` | `replace` |
| Pad | `lpad`, `rpad` | `LPAD`, `RPAD` | `printf('%5s', s)` |
| Concat | `s1 || s2`, `concat`, `concat_ws` | `CONCAT`, `CONCAT_WS` | `s1 || s2` |
| Split | `split_part(s, ',', 1)`, `string_to_array` | `SUBSTRING_INDEX` | no built-in |
| Join | `array_to_string(arr, ',')` | `GROUP_CONCAT` | `group_concat` |
| Repeat/reverse | `repeat`, `reverse` | `REPEAT`, `REVERSE` | `replace(hex(zeroblob(n)), '00', 'x')` |

```sql
SELECT length('night'), upper('night'), initcap('night pulse');
SELECT substring('2026-01-31' from 1 for 4);       -- 2026
SELECT split_part('a,b,c', ',', 2);                 -- b
SELECT concat_ws('-', '2026', '01', '31');          -- 2026-01-31
SELECT format('%s has %s orders', u.name, count(o.id))
FROM users u LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id;
SELECT format('%I = %L', 'email', 'a@example.com'); -- identifier + quoted literal
```

- `format()` with `%I` (identifier) and `%L` (literal) is the safe way to build dynamic SQL inside functions.
- PostgreSQL strings are UTF-8 when the database encoding is UTF-8; `length` counts characters, `octet_length` counts bytes.
- `char(n)` comparisons ignore trailing spaces; `varchar`/`text` do not.
- MySQL collations are case-insensitive by default (`utf8mb4_0900_ai_ci`); PostgreSQL is case-sensitive unless `citext` or `lower()`.

### Regular expressions

```sql
SELECT 'abc123' ~ '^[a-z]+\d+$';                    -- true, case-sensitive
SELECT 'ABC' ~* '^abc$';                            -- true, case-insensitive
SELECT 'abc' !~ '\d';                               -- true, no digit
SELECT regexp_replace('2026-01-31', '(\d+)-(\d+)-(\d+)', '\3/\2/\1');
SELECT regexp_match('key=value', '(\w+)=(\w+)');    -- {key,value}
SELECT regexp_split_to_table('a,b,c', ',');
SELECT substring('abc123' from '\d+');              -- 123
SELECT regexp_count('a1b2', '\d');                  -- 2 (PG 15+)
```

- PostgreSQL uses POSIX ARE regex; `~` match, `~*` case-insensitive, `!~`/`!~*` negated.
- `SIMILAR TO` is SQL-standard and weaker than POSIX; prefer `~`.
- MySQL: `REGEXP`, `REGEXP_REPLACE`, `REGEXP_SUBSTR`, `REGEXP_INSTR` (8.0); `RLIKE` is a synonym.
- SQLite: no regex by default; the CLI may expose `REGEXP` via a user function, and `GLOB` handles simple wildcards.

### Full-text search (PostgreSQL)

```sql
SELECT to_tsvector('english', 'The quick brown foxes') @@
       plainto_tsquery('english', 'fox');            -- true (stemming)

SELECT id, ts_rank(tsv, q) AS rank
FROM (SELECT id, to_tsvector('english', body) AS tsv,
             websearch_to_tsquery('english', '"brown fox" -cat') AS q
      FROM docs) d
WHERE tsv @@ q
ORDER BY rank DESC;

CREATE INDEX idx_docs_fts ON docs USING gin (to_tsvector('english', body));
```

- `websearch_to_tsquery` accepts Google-style input (`"phrase"`, `-word`, `or`); `plainto_tsquery` ANDs words; `to_tsquery` uses `& | ! <->` syntax.
- `ts_headline('english', body, q)` returns highlighted snippets.
- Accent folding: `CREATE EXTENSION unaccent;` then `to_tsvector('english', unaccent(body))`.
- Fuzzy `LIKE '%x%'` can use `pg_trgm` GIN/GiST indexes.
- MySQL: `FULLTEXT` indexes with `MATCH ... AGAINST` (InnoDB, 5.6+); SQLite: `FTS5` virtual tables.

## 16) Date & time

```sql
SELECT now(),                       -- transaction start, timestamptz
       statement_timestamp(),       -- statement start
       clock_timestamp(),           -- actual clock, changes during a query
       current_date,
       current_time;

SELECT date_trunc('month', now());            -- 2026-12-01 00:00:00+00
SELECT extract(year from now()), date_part('dow', now());
SELECT age(timestamptz '2026-12-14', timestamptz '2020-01-01');  -- interval
SELECT make_date(2026, 12, 14), make_interval(days => 30);
SELECT to_char(now(), 'YYYY-MM-DD"T"HH24:MI:SSOF');
SELECT to_date('31/01/2026', 'DD/MM/YYYY');
SELECT to_timestamp('2026-01-31 12:00', 'YYYY-MM-DD HH24:MI');
```

```sql
-- date arithmetic
SELECT now() + interval '1 day';
SELECT now() - interval '90 days';
SELECT (date '2026-01-31' + 1) AS next_day;
SELECT (timestamptz '2026-01-01 00:00+00' AT TIME ZONE 'Europe/Paris');
SELECT (timestamp '2026-01-01 12:00' AT TIME ZONE 'UTC');   -- -> timestamptz
```

| Expression | Result |
|---|---|
| `timestamptz AT TIME ZONE 'zone'` | `timestamp` in that zone |
| `timestamp AT TIME ZONE 'zone'` | `timestamptz` interpreting the input |
| `extract(epoch from ts)` | seconds since 1970, `numeric` |
| `date_trunc('hour', ts)` | truncate to unit |
| `date_bin('15 minutes', ts, origin)` | fixed-width buckets (PG 14+) |

```sql
-- one row per day in 2026
SELECT d::date AS day
FROM generate_series(date '2026-01-01', date '2026-12-31', interval '1 day') AS d;

-- counts per month, including empty months
SELECT m.month, count(o.id)
FROM generate_series(date '2026-01-01', date '2026-12-01', interval '1 month') AS m(month)
LEFT JOIN orders o ON date_trunc('month', o.created_at) = m.month
GROUP BY m.month ORDER BY m.month;
```

- Store instants as `timestamptz`; set the session/database `TimeZone` to `UTC` and convert at the edges.
- `timestamp` (without zone) is a wall-clock value — use it for future local events or when the zone is stored separately.
- `BETWEEN` on timestamps includes the end at 00:00:00 of the next day only by accident; use `>= start AND < end`.
- MySQL: `NOW()`, `CURDATE()`, `DATE_ADD(d, INTERVAL 1 DAY)`, `TIMESTAMPDIFF(DAY, a, b)`, `DATE_FORMAT(d, '%Y-%m')`, `STR_TO_DATE`, `LAST_DAY`, `UNIX_TIMESTAMP`/`FROM_UNIXTIME`; no interval data type.
- SQLite: `date('now')`, `datetime('now','+1 day')`, `strftime('%Y-%m', ts)`, `julianday(ts)`, `unixepoch(ts)`; modifiers `'utc'`, `'localtime'`, `'start of month'`.

## 17) Math, random, UUID & hashing

| Task | PostgreSQL | MySQL 8 | SQLite |
|---|---|---|---|
| Absolute / sign | `abs(x)`, `sign(x)` | `ABS`, `SIGN` | `abs` |
| Rounding | `ceil`, `floor`, `round(x, n)`, `trunc` | `CEIL`, `FLOOR`, `ROUND`, `TRUNCATE` | `round` |
| Powers / roots | `power`, `sqrt`, `cbrt`, `exp`, `ln`, `log` | `POW`, `SQRT`, `EXP`, `LN`, `LOG` | `pow`, `sqrt`, `exp`, `ln`, `log` |
| Trig | `sin`, `cos`, `tan`, `pi()`, `degrees` | `SIN`, `COS`, `TAN`, `PI` | `sin`, `cos`, `tan`, `pi` |
| Random | `random()`, `setseed(x)` | `RAND()` | `random()` |
| UUID | `gen_random_uuid()` (PG 13+) | `UUID()` | `hex(randomblob(16))` (app-side better) |
| Hash | `md5(text)`, `sha256(bytea)` (PG 14+) | `MD5`, `SHA2` | no built-in (app-side) |

```sql
SELECT abs(-3), ceil(1.2), floor(1.8), round(1.2345, 2), trunc(1.9);
SELECT power(2, 10), sqrt(144), ln(exp(1)), log(100);       -- log base 10
SELECT random();                                            -- 0 <= x < 1
SELECT floor(random() * 100) + 1;                           -- 1..100
SELECT gen_random_uuid();
```

```sql
-- hashing and encoding
SELECT md5('night');                                        -- 32 hex chars
SELECT encode(sha256(convert_to('night', 'UTF8')), 'hex');
SELECT encode(convert_to('hi', 'UTF8'), 'base64');          -- aGk=
SELECT decode('aGk=', 'base64');                            -- bytea
```

- `md5()` is for checksums, not passwords. For passwords use `pgcrypto`:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
SELECT crypt('secret', gen_salt('bf', 12));                 -- store this
SELECT crypt('secret', stored_hash) = stored_hash;          -- verify
```

- `gen_random_uuid()` is built in since PG 13; `uuid_generate_v4()` needs the `uuid-ossp` extension.
- PostgreSQL 18 adds `uuidv7()` (time-ordered, index-friendly).
- Hashing in the database exposes plaintext in logs/`pg_stat_activity`; hash in the application when possible.
- Environment: `SHOW`/`current_setting('app.env', true)`, `set_config('app.user_id', '42', true)`; `current_database()`, `current_user`, `version()`, `inet_server_addr()`.
- psql exit codes: `0` success, `1` fatal error (bad file, out of memory), `2` connection failed, `3` script error when `ON_ERROR_STOP=1`.

## 18) Conditional expressions & NULL handling

```sql
SELECT
  CASE status
    WHEN 'paid' THEN 1
    WHEN 'refunded' THEN -1
    ELSE 0
  END AS sign,

  CASE WHEN total > 1000 THEN 'vip'
       WHEN total > 100  THEN 'regular'
       ELSE 'small'
  END AS tier
FROM orders;

SELECT COALESCE(phone, mobile, 'n/a') AS contact,
       NULLIF(trim(name), '')          AS clean_name,
       GREATEST(a, b), LEAST(a, b)
FROM users;
```

| Function | Behavior |
|---|---|
| `CASE WHEN cond THEN x ELSE y END` | first true branch wins; no branch → NULL |
| `COALESCE(a, b, c)` | first non-NULL |
| `NULLIF(a, b)` | NULL if `a = b`, else `a` |
| `GREATEST` / `LEAST` | PostgreSQL ignores NULLs; MySQL returns NULL if any argument is NULL |
| `IS DISTINCT FROM` | NULL-safe inequality (`a <> b` that treats NULLs as comparable) |

- `IF(cond, a, b)` is MySQL; `iif(cond, a, b)` is SQLite; use `CASE` for portability.
- `WHERE NOT (x = 1)` does not match `x IS NULL`; write `WHERE x IS DISTINCT FROM 1` if NULLs should count.
- `CHECK` constraints pass on NULL — add `NOT NULL` if the column is mandatory.
- `NULLIF` is the standard trick to avoid division by zero: `total / NULLIF(qty, 0)`.

## 19) JSON/JSONB & arrays

### JSON operators (PostgreSQL)

| Operator | Returns |
|---|---|
| `data -> 'key'` / `data -> 0` | `jsonb` element |
| `data ->> 'key'` / `data ->> 0` | `text` element |
| `data #> '{a,b}'` | `jsonb` at path |
| `data #>> '{a,b}'` | `text` at path |
| `data @> '{"type":"login"}'` | containment (indexable with GIN) |
| `data <@ other` | contained by |
| `data ? 'key'` | key/element exists |
| `data ?| array['a','b']` | any key exists |
| `data ?& array['a','b']` | all keys exist |
| `data - 'key'`, `data #- '{a,b}'` | delete key/path |

```sql
SELECT data->>'name' AS name,
       data->'tags'->>0 AS first_tag,
       data#>>'{address,city}' AS city
FROM events;

SELECT * FROM events WHERE data @> '{"type":"login"}';
SELECT * FROM events WHERE data ? 'error';
SELECT jsonb_path_query(data, '$.items[*] ? (@.qty > 2)') FROM events;
```

```sql
SELECT jsonb_build_object('id', id, 'email', email) FROM users;
SELECT jsonb_agg(t ORDER BY t.id) FROM users t;
SELECT * FROM jsonb_each('{"a":1,"b":2}');
SELECT * FROM jsonb_array_elements('[1,2,3]');
SELECT jsonb_set('{"a":1}', '{a}', '2');
SELECT jsonb_strip_nulls('{"a":1,"b":null}');
SELECT jsonb_pretty(data) FROM events LIMIT 1;
```

- `json` keeps the original text (duplicate keys, whitespace); `jsonb` is parsed, deduplicated, key-order-free and indexable. Prefer `jsonb`.
- GIN index for containment: `CREATE INDEX idx_events_data ON events USING gin (data jsonb_path_ops);`
- Subscripting since PG 14: `data['user']['id']`, and `UPDATE t SET data['x'] = '1'`.
- MySQL: `JSON_EXTRACT(data, '$.name')`, `data->>'$.name'`, `JSON_SET`, `JSON_TABLE` (8.0), generated column + index for hot fields.
- SQLite: `json_extract(data, '$.name')`, `data ->> '$.name'`, `json_each`, `json_group_array`, `json_valid`; JSON stored as `TEXT`.

### Arrays (PostgreSQL)

```sql
SELECT ARRAY[1, 2, 3] AS a, '{1,2,3}'::int[] AS b;
SELECT array_agg(name ORDER BY name) FROM users;
SELECT unnest(ARRAY[1, 2, 3]) AS n;
SELECT * FROM users WHERE id = ANY(ARRAY[1, 2, 3]);
SELECT array_length(a, 1), cardinality(a), a[1], a[1:2] FROM t;
SELECT array_position(a, 2), array_remove(a, 2), array_append(a, 4) FROM t;
SELECT array_to_string(ARRAY['a','b'], ','), string_to_array('a,b', ',');
SELECT a @> ARRAY[1], a && ARRAY[2,3] FROM t;   -- contains / overlaps
```

- Arrays are 1-based; `a[0]` is NULL; multidimensional arrays must be rectangular.
- `ANY(array)` replaces `IN (list)` and works with parameters.
- GIN index supports `@>`, `<@`, `&&`: `CREATE INDEX ... USING gin (tags);`
- Normalize repeated values into a child table when you need joins, constraints or per-element indexes.
- MySQL/SQLite have no array type — use JSON or a child table.

## 20) Variables, parameters & session settings

SQL has no general-purpose variables in plain statements. The options:

```sql
-- psql client variables
\set limit 10
\set owner 'night'
SELECT * FROM users LIMIT :limit;
SELECT * FROM users WHERE name = :'owner';   -- quoted literal
\gexec                                       -- execute query result as SQL
```

```sql
-- server-side prepared statement
PREPARE get_user(int) AS SELECT * FROM users WHERE id = $1;
EXECUTE get_user(42);
DEALLOCATE get_user;

-- session settings
SET search_path TO app, public;
SET TIME ZONE 'UTC';
SET statement_timeout = '5s';
SET LOCAL lock_timeout = '2s';        -- transaction-scoped
SHOW statement_timeout;
SELECT current_setting('app.tenant_id', true);
SELECT set_config('app.tenant_id', '42', false);
RESET statement_timeout;
```

- Driver placeholders: psycopg `%s`, asyncpg `$1`, node-postgres `$1`, JDBC `?`, PDO `?`/`:name`, SQLite `?`/`:name`.
- Placeholders bind values only — never identifiers, table names or `ORDER BY` directions. Allowlist those.
- MySQL user variables: `SET @x := 1; SELECT @x;` (session-scoped, not portable).
- SQLite: no variables; bind parameters through the API or use a CTE of constants.
- Sequences: `nextval('users_id_seq')`, `currval`, `setval`; identity columns manage them automatically.
- `SET LOCAL` reverts at `COMMIT`/`ROLLBACK`; plain `SET` lasts for the session.

## 21) Control flow, functions & procedures

Plain SQL has no `IF`/loops. Use `CASE` for expressions and a procedural language for logic.

```sql
DO $$
DECLARE
  n integer;
BEGIN
  SELECT count(*) INTO n FROM users;
  IF n = 0 THEN
    RAISE NOTICE 'no users yet';
  ELSE
    RAISE NOTICE 'users: %', n;
  END IF;
END $$;
```

```sql
CREATE OR REPLACE FUNCTION order_total(p_user_id bigint)
RETURNS numeric
LANGUAGE sql
STABLE
AS $$
  SELECT COALESCE(sum(total), 0)
  FROM orders
  WHERE user_id = p_user_id AND status = 'paid';
$$;

SELECT order_total(42);
```

```sql
CREATE OR REPLACE FUNCTION bump(p_id bigint)
RETURNS void
LANGUAGE plpgsql
AS $$
BEGIN
  UPDATE counters SET n = n + 1 WHERE id = p_id;
  IF NOT FOUND THEN
    RAISE EXCEPTION 'counter % not found', p_id USING ERRCODE = 'P0002';
  END IF;
END $$;
```

| Clause | Meaning |
|---|---|
| `LANGUAGE sql` / `plpgsql` / `c` | implementation language |
| `IMMUTABLE` | same args → same result, no DB access; usable in indexes |
| `STABLE` | constant within a statement; safe in read-only queries |
| `VOLATILE` | may change per call (default) |
| `STRICT` | return NULL if any argument is NULL |
| `SECURITY DEFINER` | run with the owner's privileges — always set `search_path` |
| `PARALLEL SAFE` / `RESTRICTED` / `UNSAFE` | parallel query eligibility |
| `RETURNS TABLE (...)` | set-returning function with named columns |

```sql
CREATE FUNCTION recent_orders(p_days int DEFAULT 30)
RETURNS TABLE (id bigint, total numeric)
LANGUAGE sql STABLE AS $$
  SELECT o.id, o.total
  FROM orders o
  WHERE o.created_at >= now() - make_interval(days => p_days);
$$;

CREATE FUNCTION add_all(VARIADIC nums int[]) RETURNS int
LANGUAGE sql IMMUTABLE AS $$ SELECT coalesce(sum(x), 0) FROM unnest(nums) x $$;
```

- Functions can be overloaded by argument types; resolution is by exact/assignable types.
- PL/pgSQL control flow: `IF/ELSIF/ELSE`, `LOOP ... EXIT WHEN ... END LOOP`, `WHILE`, `FOR i IN 1..10 LOOP`, `FOR rec IN SELECT ... LOOP`, `FOREACH x IN ARRAY arr LOOP`, `CONTINUE`.
- `RETURN QUERY SELECT ...` streams rows from a `SETOF`/`RETURNS TABLE` function.
- Procedures (PG 11+) are called with `CALL`, return nothing, and may `COMMIT`/`ROLLBACK` when not inside an explicit transaction block:

```sql
CREATE PROCEDURE archive_done_jobs()
LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO jobs_archive SELECT * FROM jobs WHERE status = 'done';
  DELETE FROM jobs WHERE status = 'done';
  COMMIT;
END $$;

CALL archive_done_jobs();
```

- MySQL: `DELIMITER $$ CREATE PROCEDURE ... BEGIN ... END $$ DELIMITER ;`, `CALL p()`, `DECLARE ... HANDLER`.
- SQLite has no stored procedures or functions; register them from the host language.

## 22) Schemas, search_path & extensions

```sql
CREATE SCHEMA app;
CREATE SCHEMA audit AUTHORIZATION auditor;
SET search_path TO app, public;
SELECT current_schema();
```

- `search_path` is the resolution order for unqualified names; put `pg_catalog` implicitly first, and keep `public` last.
- Security: never put a writable schema before `pg_temp`/`public` in a `SECURITY DEFINER` function's path; prefer `SET search_path = app, pg_temp`.
- PostgreSQL 15+ makes `public` owned by `pg_database_owner` and revokes `CREATE` from `PUBLIC` by default.
- MySQL has no schemas separate from databases: `USE appdb;` and `appdb.users`; SQLite uses `main`, `temp` and attached databases.

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
SELECT * FROM pg_available_extensions ORDER BY name;
ALTER EXTENSION pgcrypto UPDATE;
DROP EXTENSION IF EXISTS pg_trgm;
```

| Extension | Purpose |
|---|---|
| `pgcrypto` | `crypt()`, `gen_salt()`, `digest()`, `hmac()` |
| `pg_trgm` | trigram similarity, fast `LIKE '%x%'` |
| `unaccent` | accent-insensitive search |
| `citext` | case-insensitive text |
| `hstore` | key/value store |
| `btree_gist` | GiST operator classes for scalar types (needed for EXCLUDE) |
| `uuid-ossp` | legacy UUID generators |
| `postgres_fdw` / `dblink` | query other PostgreSQL databases |
| `pg_stat_statements` | query statistics (needs `shared_preload_libraries`) |
| `postgis` | spatial types and functions |

```sql
-- foreign data wrapper
CREATE EXTENSION postgres_fdw;
CREATE SERVER remote FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host 'db2', dbname 'app', port '5432');
CREATE USER MAPPING FOR app SERVER remote OPTIONS (user 'app', password 'secret');
IMPORT FOREIGN SCHEMA public FROM SERVER remote INTO public;
```

## 23) Composite types, domains & polymorphism

```sql
CREATE TYPE address AS (street text, city text, zip text);

CREATE TABLE customers (
  id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  addr address
);

SELECT (addr).city FROM customers;
SELECT * FROM customers WHERE (addr).city = 'Rabat';
```

- Parentheses are required around a column when accessing a composite field.
- A table name is also a row type: a function can accept `users` and return `SETOF users`.
- Domains add constraints/reusability:

```sql
CREATE DOMAIN email AS text
  CHECK (VALUE ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$');

CREATE DOMAIN positive_int AS integer CHECK (VALUE > 0);
```

- Enums are ordered by declaration; adding a value is cheap, removing one requires a type rewrite.
- Polymorphic pseudo-types: `anyelement`, `anyarray`, `anynonarray`, `anyenum`, and `anycompatible*` (PG 14+):

```sql
CREATE FUNCTION array_head(anyarray) RETURNS anyelement
LANGUAGE sql IMMUTABLE AS $$ SELECT $1[1] $$;
```

- There are no generics or classes in SQL; composite types + domains + polymorphic functions are the closest tools.
- Table inheritance (`CREATE TABLE child () INHERITS (parent)`) exists but is legacy: indexes, unique and FK constraints are not inherited. Prefer declarative partitioning.
- MySQL: no composite/domain types; `ENUM`/`SET` inline. SQLite: none; use `CHECK`.

## 24) Error handling

| SQLSTATE | Name | Typical cause |
|---|---|---|
| `23505` | `unique_violation` | duplicate key |
| `23503` | `foreign_key_violation` | missing/blocked parent row |
| `23502` | `not_null_violation` | NULL in a NOT NULL column |
| `23514` | `check_violation` | CHECK/EXCLUDE predicate failed |
| `22P02` | `invalid_text_representation` | bad cast (`'abc'::int`) |
| `22012` | `division_by_zero` | `/ 0` |
| `40001` | `serialization_failure` | serializable conflict — retry |
| `40P01` | `deadlock_detected` | lock cycle — retry |
| `42P01` | `undefined_table` | missing table/alias |
| `42703` | `undefined_column` | missing column |
| `57014` | `query_canceled` | statement timeout / cancel |
| `42501` | `insufficient_privilege` | GRANT missing |

```sql
-- after an error the transaction is aborted; only ROLLBACK is accepted
BEGIN;
SAVEPOINT before_insert;
INSERT INTO users (email) VALUES ('a@example.com');
ROLLBACK TO SAVEPOINT before_insert;   -- recover and continue
COMMIT;
```

```sql
CREATE FUNCTION safe_insert(p_email text) RETURNS bigint
LANGUAGE plpgsql AS $$
DECLARE
  new_id bigint;
BEGIN
  INSERT INTO users (email) VALUES (p_email) RETURNING id INTO new_id;
  RETURN new_id;
EXCEPTION
  WHEN unique_violation THEN
    SELECT id INTO new_id FROM users WHERE email = p_email;
    RETURN new_id;
  WHEN check_violation THEN
    RAISE NOTICE 'invalid email: %', p_email;
    RETURN NULL;
END $$;
```

- `GET STACKED DIAGNOSTICS msg = MESSAGE_TEXT, code = RETURNED_SQLSTATE;` inspects the caught error.
- `RAISE EXCEPTION 'msg %', val USING ERRCODE = 'P0001';` raises a custom error; `RAISE NOTICE` only logs.
- `ASSERT condition, 'message';` is available in PL/pgSQL (enabled by default).
- Application retry loop: retry `40001` and `40P01` with jittered backoff; never retry constraint violations.
- MySQL: `DECLARE CONTINUE HANDLER FOR SQLEXCEPTION ...`, `SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = '...'`.
- SQLite: `RAISE(ABORT, 'msg')` only inside triggers; otherwise handle errors in the host language.

## 25) Storage, MVCC & transactions

- ACID: Atomicity (all-or-nothing), Consistency (constraints), Isolation (concurrent snapshots), Durability (WAL + fsync).
- PostgreSQL stores rows in 8 KB pages; large values are compressed/out-of-line in TOAST tables.
- Each row version carries `xmin` (creating transaction) and `xmax` (deleting transaction). `UPDATE` writes a new version; the old one stays until vacuum.
- Dead tuples bloat tables and indexes; `VACUUM` marks space reusable, `VACUUM FULL` rewrites and locks the table.
- Long-running transactions hold back the xmin horizon, so vacuum cannot clean newer dead tuples — monitor `pg_stat_activity` and `pg_stat_database`.
- WAL: changes are written to the log before data pages; `synchronous_commit = on` guarantees durability, `off` risks losing recent commits on crash.
- Checkpoints flush dirty pages; `max_wal_size` and `checkpoint_timeout` control frequency and write spikes.

### Isolation levels

| Level | Dirty read | Non-repeatable read | Phantom read | Notes |
|---|---|---|---|---|
| Read uncommitted | allowed (standard) | allowed | allowed | PostgreSQL treats it as Read Committed |
| Read committed | no | yes | yes | PostgreSQL default; new snapshot per statement |
| Repeatable read | no | no | no (PG) | one snapshot per transaction; write conflicts abort |
| Serializable | no | no | no | SSI; aborts with `40001` when a cycle is detected |

- MySQL default is `REPEATABLE READ`; InnoDB uses next-key locks for locking reads and a consistent snapshot for plain reads.
- SQLite serializes writers; WAL mode allows concurrent readers with one writer.
- Lost updates and write skew are only fully prevented by `SERIALIZABLE` (or explicit locks/version checks).

```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- ...
COMMIT;

BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;
SELECT count(*) FROM orders;
COMMIT;

BEGIN;
SAVEPOINT s1;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
ROLLBACK TO SAVEPOINT s1;
COMMIT;
```

- Autocommit: PostgreSQL/MySQL commit each statement unless a transaction is open; SQLite starts one implicitly per statement.
- `BEGIN ... COMMIT` in a script should be idempotent and short; never wait on user input inside a transaction.
- `SET TRANSACTION ... DEFERRABLE` (serializable read-only) is useful for long reports — it waits for a safe snapshot instead of aborting.

## 26) Locks, deadlocks & concurrency patterns

| Lock mode | Acquired by | Blocks |
|---|---|---|
| `ACCESS SHARE` | `SELECT` | `ACCESS EXCLUSIVE` only |
| `ROW SHARE` | `SELECT FOR UPDATE/SHARE` | `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `ROW EXCLUSIVE` | `INSERT`/`UPDATE`/`DELETE` | `SHARE`, `SHARE ROW EXCLUSIVE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE UPDATE EXCLUSIVE` | `VACUUM`, `CREATE INDEX CONCURRENTLY` | itself, `SHARE`, `EXCLUSIVE`, `ACCESS EXCLUSIVE` |
| `SHARE` | `CREATE INDEX` (non-concurrent) | `ROW EXCLUSIVE` and above |
| `EXCLUSIVE` | rare | everything except `ACCESS SHARE` |
| `ACCESS EXCLUSIVE` | `ALTER TABLE`, `DROP`, `TRUNCATE` | everything |

```sql
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;          -- strongest row lock
SELECT * FROM accounts WHERE id = 1 FOR NO KEY UPDATE;   -- does not block FK checks
SELECT * FROM accounts WHERE id = 1 FOR SHARE;           -- shared read lock
SELECT * FROM accounts WHERE id = 1 FOR KEY SHARE;
COMMIT;
```

- `FOR UPDATE` locks existing rows; it does not prevent new rows from being inserted (use `SERIALIZABLE` or advisory locks for that).
- `NOWAIT` fails immediately instead of waiting; `SKIP LOCKED` ignores locked rows — the basis of database-backed queues:

```sql
WITH next_jobs AS (
  SELECT id FROM jobs
  WHERE status = 'queued'
  ORDER BY created_at
  FOR UPDATE SKIP LOCKED
  LIMIT 10
)
UPDATE jobs j
SET status = 'running', started_at = now()
FROM next_jobs n
WHERE j.id = n.id
RETURNING j.*;
```

- Advisory locks are application-defined: `pg_advisory_lock(bigint)`, `pg_try_advisory_lock`, `pg_advisory_xact_lock` (released at commit). Use them for singleton jobs, not for row data.
- Deadlocks happen when two transactions lock the same rows in different orders. Prevent them by locking in a consistent order, keeping transactions short, and retrying `40P01`.
- Monitor blocking:

```sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by,
       wait_event_type, wait_event, left(query, 80) AS query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```

- Cancel vs terminate: `pg_cancel_backend(pid)` stops the query, `pg_terminate_backend(pid)` closes the connection.
- Optimistic concurrency avoids locks for read-heavy flows:

```sql
UPDATE documents
SET body = $1, version = version + 1
WHERE id = $2 AND version = $3;   -- 0 rows updated => conflict, reload and retry
```

- MySQL: `SELECT ... FOR UPDATE`, `SKIP LOCKED` (8.0+), `GET_LOCK(name, timeout)`; SQLite: one writer, use `BEGIN IMMEDIATE` and `PRAGMA busy_timeout`.

## 27) Views, materialized views, triggers & rules

```sql
CREATE VIEW active_users AS
SELECT id, email, created_at FROM users WHERE active;

CREATE OR REPLACE VIEW active_users AS          -- same column list/order required
SELECT id, email, created_at FROM users WHERE active AND deleted_at IS NULL;

CREATE VIEW v WITH (security_invoker = true) AS -- PG 15+: run as caller
SELECT * FROM users;

CREATE VIEW cheap_orders AS
SELECT * FROM orders WHERE total < 100
WITH CHECK OPTION;                              -- rejects rows that leave the view
```

- Simple views (one table, no aggregates/distinct/limit) are auto-updatable; complex ones need `INSTEAD OF` triggers.
- Views store the query, not the data; they are expanded/inlined by the planner.
- `security_invoker` prevents a view from bypassing the caller's RLS/permissions.

```sql
CREATE MATERIALIZED VIEW monthly_revenue AS
SELECT date_trunc('month', created_at) AS month, sum(total) AS revenue
FROM orders
GROUP BY 1
WITH NO DATA;

REFRESH MATERIALIZED VIEW monthly_revenue;                -- locks reads
CREATE UNIQUE INDEX ON monthly_revenue (month);           -- required for CONCURRENTLY
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_revenue;   -- readers stay available
```

- Materialized views are snapshots; schedule refreshes (cron, `pg_cron`) and monitor staleness.
- `REFRESH ... CONCURRENTLY` is slower and needs a unique index; it can run inside a transaction block only in recent versions — keep it standalone.

```sql
CREATE FUNCTION touch_updated_at() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  NEW.updated_at := now();
  RETURN NEW;                 -- NULL cancels the operation in BEFORE triggers
END $$;

CREATE TRIGGER trg_users_touch
BEFORE UPDATE ON users
FOR EACH ROW
WHEN (OLD.* IS DISTINCT FROM NEW.*)
EXECUTE FUNCTION touch_updated_at();
```

- `BEFORE` row triggers can modify `NEW`; `AFTER` row triggers see the final row and can query other tables.
- `FOR EACH STATEMENT` fires once per statement; transition tables (`REFERENCING NEW TABLE AS new_rows`) are available for `AFTER` triggers only (PG 10+).
- `WHEN` avoids firing on no-op updates.
- Trigger functions return `TRIGGER`; the same function can serve multiple triggers via `TG_TABLE_NAME`, `TG_OP`, `TG_WHEN`.
- Disable for bulk loads: `ALTER TABLE t DISABLE TRIGGER ALL;` (requires owner; also disables FK triggers — be careful).
- Event triggers fire on DDL: `CREATE EVENT TRIGGER ... ON ddl_command_end EXECUTE FUNCTION ...`.
- Rules (`CREATE RULE ... DO INSTEAD`) predate triggers and are mostly legacy; use triggers for row logic, views for redirection.

## 28) I/O, COPY & files

```sql
-- server-side: file must be readable by the postgres OS user
COPY users (id, email, name) FROM '/data/users.csv'
  WITH (FORMAT csv, HEADER true, DELIMITER ',', NULL '');

COPY (SELECT id, email FROM users WHERE active)
  TO '/tmp/active_users.csv' WITH (FORMAT csv, HEADER true);

COPY users TO STDOUT WITH (FORMAT csv, HEADER true);
```

```bash
# client-side, uses your OS permissions
psql -d app -c "\copy users FROM 'users.csv' WITH (FORMAT csv, HEADER true)"
psql -d app -c "\copy (SELECT * FROM users) TO 'users.csv' WITH (FORMAT csv, HEADER true)"
```

| Option | Values |
|---|---|
| `FORMAT` | `text` (default), `csv`, `binary` |
| `HEADER` | `true` / `false` / `MATCH` |
| `DELIMITER` | single character, default tab |
| `NULL` | string representing NULL, default `\N` |
| `QUOTE` / `ESCAPE` | CSV quoting character |
| `ENCODING` | file encoding, e.g. `'UTF8'` |
| `ON_ERROR` | `stop` (default) or `ignore` |

```sql
-- export rows as one JSON array
COPY (SELECT jsonb_agg(t) FROM users t) TO STDOUT;

-- import a JSON array through a staging table
CREATE TEMP TABLE staging (data jsonb);
\copy staging FROM 'users.json'
INSERT INTO users (id, email)
SELECT (r).id, (r).email
FROM staging, jsonb_populate_recordset(NULL::users, data) AS r;
```

```bash
# PostgreSQL backups
pg_dump -Fc -d app -f app.dump              # custom format, compressed
pg_dump -Fp -d app -f app.sql               # plain SQL
pg_dump -d app --schema-only -f schema.sql
pg_dump -d app -t users --data-only -f users.sql
pg_restore -d app2 -Fc app.dump
pg_dumpall --globals-only -f roles.sql
psql -d app -f app.sql
```

- `pg_dump` takes a consistent snapshot without blocking writes; `pg_dumpall` adds roles/tablespaces.
- Restore into a fresh database, then verify row counts and constraints; a backup is untested until restored.
- MySQL: `LOAD DATA INFILE '/tmp/u.csv' INTO TABLE users FIELDS TERMINATED BY ',' IGNORE 1 LINES;`, `SELECT ... INTO OUTFILE`, `mysqldump --single-transaction app > app.sql`, `mysql app < app.sql`.
- SQLite: `.import --csv users.csv users`, `.dump`, `.read`, `VACUUM INTO 'backup.db'` (3.27+).
- Large objects (`lo_import`, `lo_export`) are legacy; prefer `bytea` for files under ~1 GB.

## 29) Networking & pooling

```conf
# postgresql.conf
listen_addresses = 'localhost,10.0.0.5'
port = 5432
max_connections = 200
ssl = on
ssl_cert_file = '/etc/ssl/server.crt'
ssl_key_file  = '/etc/ssl/server.key'
```

```conf
# pg_hba.conf  (order matters: first match wins)
# TYPE     DATABASE  USER  ADDRESS         METHOD
local      all       all                   peer
host       app       app   10.0.0.0/8      scram-sha-256
hostssl    all       all   0.0.0.0/0       scram-sha-256
```

| `sslmode` | Behavior |
|---|---|
| `disable` | no TLS |
| `prefer` | TLS if available (default) |
| `require` | TLS required, no certificate verification |
| `verify-ca` | verify CA |
| `verify-full` | verify CA + hostname (use this) |

```bash
pg_isready -h db.internal -p 5432
psql "host=db.internal dbname=app user=app sslmode=verify-full sslrootcert=/etc/ssl/ca.crt"
```

- `pg_hba.conf` changes need `SELECT pg_reload_conf();`; `listen_addresses`/`port` need a restart.
- SCRAM-SHA-256 is the default password method since PG 14; `trust` means no authentication — never expose it.
- Pooling: PgBouncer in `transaction` mode (most efficient), `session` mode (needed for session state/advisory locks), `statement` mode (no multi-statement transactions). `pgpool-II` adds load balancing/failover.
- Application pools: HikariCP, SQLAlchemy `pool_size`/`max_overflow`, asyncpg `create_pool`, node-postgres `Pool`.
- Timeouts: `connect_timeout` (libpq), `statement_timeout`, `idle_in_transaction_session_timeout`, `lock_timeout`, TCP keepalives.
- MySQL: `bind-address`, `require_secure_transport=ON`, `wait_timeout`, `max_connections`; SQLite is a local file, not a network service.

## 30) Testing

```sql
-- transaction rollback pattern: test data disappears
BEGIN;
INSERT INTO users (email) VALUES ('test@example.com');
SELECT count(*) FROM users WHERE email = 'test@example.com';  -- expect 1
ROLLBACK;
```

```sql
-- pgTAP (extension)
BEGIN;
SELECT plan(3);
SELECT has_table('public', 'users', 'users table exists');
SELECT col_not_null('public', 'users', 'email', 'email is required');
SELECT is(
  (SELECT count(*) FROM users WHERE active),
  0::bigint,
  'no active users in fixture'
);
SELECT * FROM finish();
ROLLBACK;
```

```bash
pgbench -i -s 10 appdb                 # initialize 10x scale
pgbench -c 20 -j 4 -T 60 appdb         # 20 clients, 4 threads, 60 s
pgbench -c 10 -T 30 -f bench.sql appdb # custom script
```

- Unit/integration tests: spin up a disposable database (Testcontainers, docker compose), run all migrations from zero, seed fixtures, run the suite, drop it.
- Never mock the database for constraint/transaction behavior — test against the real engine.
- Fixtures: factories (factory_boy, FactoryBot), SQL seed files, or `COPY` from CSV.
- SQLite in-memory is convenient but differs (types, functions, locking); do not let it hide PostgreSQL-specific bugs.
- Test migrations both up and from a restored production-shaped dump.
- Assert on behavior and constraints, not on `EXPLAIN` plans (plans change with statistics).
- CI: database service container, healthcheck (`pg_isready`), migrations, tests, artifacts.

## 31) Migrations & ORMs

- Migrations are ordered, immutable, forward-only scripts recorded in a history table (`flyway_schema_history`, `alembic_version`, `schema_migrations`).
- Never edit a migration that has run in production; add a new one.
- Tools: Flyway (`V1__init.sql`, `R__views.sql`), Liquibase (XML/YAML/SQL), Alembic, Django migrations, Rails ActiveRecord, Prisma Migrate, golang-migrate, Sqitch, Atlas.

```sql
-- expand / contract for zero-downtime changes
ALTER TABLE users ADD COLUMN email_norm text;                  -- 1. expand (nullable)
UPDATE users SET email_norm = lower(email)
WHERE email_norm IS NULL AND id BETWEEN 1 AND 10000;           -- 2. backfill in batches
ALTER TABLE users ADD CONSTRAINT ck_email_norm
  CHECK (email_norm IS NOT NULL) NOT VALID;                    -- 3. constraint without lock
ALTER TABLE users VALIDATE CONSTRAINT ck_email_norm;           -- 4. validate (SHARE UPDATE EXCLUSIVE)
-- 5. switch reads/writes, then drop the old column in a later release
```

- `ADD COLUMN ... DEFAULT <constant>` is metadata-only since PG 11; a volatile default rewrites the table.
- `CREATE INDEX CONCURRENTLY` avoids blocking writes but cannot run inside a transaction and may leave an `INVALID` index — drop and retry.
- `ALTER TABLE ... ADD CONSTRAINT ... NOT VALID` + `VALIDATE CONSTRAINT` avoids a long `ACCESS EXCLUSIVE` lock.
- Backfill in id ranges with commits between batches; a single huge `UPDATE` bloats the table and holds locks.
- Renaming a column breaks deployed code; add the new column, dual-write, backfill, then remove the old one.
- Check migration locks: `SET lock_timeout = '3s';` so DDL fails fast instead of queueing behind a long query.
- ORMs: SQLAlchemy, Django ORM, ActiveRecord, Prisma, TypeORM, Sequelize, Hibernate, GORM, Ecto.
- Watch ORM traps: N+1 queries, lazy loading after serialization, missing indexes on FK columns, `SELECT *` hydration, and migrations that silently drop defaults.
- Eager loading: SQLAlchemy `selectinload`/`joinedload`, Django `select_related`/`prefetch_related`, Rails `includes`, Prisma `include`.
- Use raw SQL for reports and bulk operations; ORMs are weakest at window functions, CTEs and upserts.

## 32) Debugging & profiling

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS)
SELECT u.id, count(o.id)
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id;
```

```text
HashAggregate  (cost=12.30..14.30 rows=200 width=12) (actual time=0.180..0.190 rows=3 loops=1)
  Group Key: u.id
  Buffers: shared hit=5
  ->  Hash Left Join  (cost=1.09..10.80 rows=300 width=12) (actual time=0.050..0.120 rows=3 loops=1)
        Hash Cond: (o.user_id = u.id)
        ->  Seq Scan on users u  (cost=0.00..1.03 rows=3 width=8) (actual time=0.010..0.020 rows=3 loops=1)
        ->  Hash  (cost=1.05..1.05 rows=5 width=8) (actual time=0.020..0.020 rows=5 loops=1)
              ->  Seq Scan on orders o  (cost=0.00..1.05 rows=5 width=8)
Planning Time: 0.200 ms
Execution Time: 0.300 ms
```

| Field | Meaning |
|---|---|
| `cost=start..total` | planner's arbitrary units (page reads dominate) |
| `rows=` (estimate) | planner estimate from statistics |
| `actual time=first..last` | milliseconds per loop |
| `rows=` (actual) | real rows; compare with estimate |
| `loops=` | executions of that node; multiply time by loops |
| `Buffers: shared hit/read` | cache hits vs disk reads |

| Node | Meaning |
|---|---|
| `Seq Scan` | full table scan — fine for small tables, suspicious for large selective queries |
| `Index Scan` | index lookup + heap fetch |
| `Index Only Scan` | all columns in the index; heap fetches depend on the visibility map |
| `Bitmap Heap/Index Scan` | medium-selectivity scans, batches page access |
| `Nested Loop` | good for small outer sets; bad when `loops` is huge |
| `Hash Join` / `Merge Join` | large joins; hash needs `work_mem` |
| `Sort` | `external merge` on disk means `work_mem` too small |
| `Memoize` | caches repeated parameterized results (PG 14+) |
| `Gather` / `Gather Merge` | parallel workers |

- Red flags: actual vs estimated rows off by >10× (run `ANALYZE`, raise `default_statistics_target`, add extended statistics), nested loop with high `loops`, heap fetches on an index-only scan (vacuum), external sorts.
- `auto_explain` logs plans of slow queries; `pg_stat_statements` aggregates time/calls/rows per normalized query:

```sql
SELECT calls, round(total_exec_time::numeric, 2) AS ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       rows, left(query, 100) AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

- Enable with `shared_preload_libraries = 'pg_stat_statements'` + restart, then `CREATE EXTENSION pg_stat_statements;`.
- Session debugging: `\timing`, `\watch 2`, `\x`, `\d+ table`, `SELECT * FROM pg_locks;`, `pg_blocking_pids(pid)`.
- Slow query logging: `log_min_duration_statement = '500ms'`, `log_lock_waits = on`, `log_temp_files = 0`.
- MySQL: `EXPLAIN`, `EXPLAIN ANALYZE` (8.0.18+), `SHOW PROCESSLIST`, `performance_schema`, slow query log.
- SQLite: `EXPLAIN QUERY PLAN`, `.timer on`, `PRAGMA optimize;`, `ANALYZE;`.

## 33) Indexes

| Type | Best for | Operators |
|---|---|---|
| B-tree (default) | equality, ranges, sorting, prefix `LIKE 'abc%'` | `= < <= > >= BETWEEN IN` |
| Hash | equality only, large values | `=` |
| GIN | arrays, JSONB, `tsvector`, trigrams | `@> <@ && ? @@` |
| GiST | geometry, ranges, exclusion constraints, nearest-neighbor | `&& @> <@ <->` |
| SP-GiST | non-balanced structures, text prefixes | depends on opclass |
| BRIN | huge append-only tables with physical correlation | ranges on sorted columns |

```sql
CREATE INDEX idx_orders_user_created ON orders (user_id, created_at DESC);
CREATE INDEX idx_users_lower_email ON users (lower(email));
CREATE UNIQUE INDEX uq_users_email_active ON users (email) WHERE deleted_at IS NULL;
CREATE INDEX idx_orders_covering ON orders (user_id) INCLUDE (total, status);
CREATE INDEX idx_docs_fts ON docs USING gin (to_tsvector('english', body));
CREATE INDEX idx_events_data ON events USING gin (data jsonb_path_ops);
CREATE INDEX idx_events_created_brin ON events USING brin (created_at);
CREATE INDEX CONCURRENTLY idx_events_type ON events (type);
```

- Composite index order: equality columns first, then range/sort columns; only a leftmost prefix is usable for lookups.
- Partial index: the `WHERE` must match the query predicate for the planner to use it.
- Expression index: the query must use the same expression (`lower(email)`, not `email`).
- `INCLUDE` adds payload columns for index-only scans; it does not affect ordering or uniqueness.
- Index-only scans depend on the visibility map — keep autovacuum healthy.
- `CREATE INDEX CONCURRENTLY` cannot run in a transaction, is slower, and can leave an invalid index (`indisvalid = false`).
- Every index costs writes, disk and cache; drop unused ones after checking `pg_stat_user_indexes.idx_scan`:

```sql
SELECT relname, indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

- `REINDEX INDEX CONCURRENTLY idx;` rebuilds without blocking writes (PG 12+); `REINDEX TABLE` for all indexes.
- Duplicate/redundant indexes (same columns, or a prefix of another) waste writes — audit them.
- MySQL: B-tree only (plus `FULLTEXT`/`SPATIAL`); functional indexes since 8.0.13; no partial/`INCLUDE`/`CONCURRENTLY`.
- SQLite: B-tree; partial and expression indexes supported; no `INCLUDE`, no concurrent build.

## 34) Query performance & pagination

- Measure first: `EXPLAIN (ANALYZE, BUFFERS)` with production-sized data; plans on 100 rows prove nothing.
- Make predicates sargable — no functions or casts on the indexed column:

```sql
-- slow: function on the column
WHERE date_trunc('day', created_at) = date '2026-01-31'
-- fast: range on the raw column
WHERE created_at >= timestamptz '2026-01-31 00:00+00'
  AND created_at <  timestamptz '2026-02-01 00:00+00'
```

```sql
-- slow: cast breaks the index
WHERE user_id::text = '42'
-- fast
WHERE user_id = 42
```

- Reduce rows early: filter in `WHERE`, aggregate before joining when possible, select only needed columns.
- `EXISTS` beats `IN (subquery)` for semi-joins and is NULL-safe; `NOT EXISTS` beats `NOT IN`.
- Large `IN` lists: use `= ANY(array)` with a parameter, or a `VALUES` join / temp table.
- Join order is the planner's job; help it with accurate statistics (`ANALYZE`), higher `default_statistics_target` on skewed columns, and extended statistics:

```sql
CREATE STATISTICS st_city_country (dependencies, ndistinct)
ON city, country FROM users;
ANALYZE users;
```

- `work_mem` is per sort/hash node per connection; raising it globally with 200 connections can exhaust RAM. Set it per session for reports.
- CTE materialization can be a barrier; use `NOT MATERIALIZED` when the CTE is cheap and should be inlined.
- Bulk load: multi-row `INSERT` or `COPY`, drop/disable indexes and triggers for huge loads, then recreate and `ANALYZE`.
- Commit in batches for big writes; one transaction for millions of rows creates bloat and long locks.

### Keyset pagination

```sql
-- first page
SELECT id, created_at, title
FROM posts
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- next page: pass last row's (created_at, id)
SELECT id, created_at, title
FROM posts
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

- Keyset pagination is stable and O(page size); `OFFSET` scans and discards all preceding rows.
- The sort key must be unique (add `id`) and backed by an index matching the order.
- Exact `count(*)` is expensive on large tables; use an estimate (`reltuples`) or omit the total.
- N+1: one query per row from the application. Detect in query logs/`pg_stat_statements`; fix with joins, `IN` batches or eager loading.
- Cache hot aggregates in materialized views or the application; invalidate deliberately.
- Partition pruning requires predicates on the partition key; too many partitions slows planning.
- Connection overhead matters: pool connections, avoid reconnecting per request.

## 35) Security

```sql
-- group role + login role
CREATE ROLE app_read NOLOGIN;
CREATE ROLE app_rw NOLOGIN;
CREATE ROLE app_user LOGIN PASSWORD 'use-a-secret-manager' IN ROLE app_rw;

GRANT CONNECT ON DATABASE app TO app_read, app_rw;
GRANT USAGE ON SCHEMA app TO app_read, app_rw;
GRANT SELECT ON ALL TABLES IN SCHEMA app TO app_read;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA app TO app_rw;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA app TO app_rw;

ALTER DEFAULT PRIVILEGES IN SCHEMA app
  GRANT SELECT ON TABLES TO app_read;

REVOKE ALL ON SCHEMA public FROM PUBLIC;
```

| Privilege | Applies to |
|---|---|
| `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, `REFERENCES`, `TRIGGER` | tables |
| `USAGE`, `SELECT` | sequences |
| `USAGE`, `CREATE` | schemas |
| `EXECUTE` | functions/procedures |
| `CONNECT`, `CREATE`, `TEMP` | databases |
| `USAGE` | types/domains |

- Least privilege: the application role gets DML only; migrations run as a separate owner role; reporting gets a read-only role.
- `SET ROLE` switches within a session; `RESET ROLE` returns. `INHERIT` (default) uses granted privileges automatically.
- Superuser bypasses everything; never let the app connect as `postgres`.

### Row-level security

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY orders_owner ON orders
  FOR ALL
  TO app_user
  USING (user_id = current_setting('app.user_id', true)::bigint)
  WITH CHECK (user_id = current_setting('app.user_id', true)::bigint);

ALTER TABLE orders FORCE ROW LEVEL SECURITY;   -- also applies to the table owner
```

- Separate policies per command: `FOR SELECT USING (...)`, `FOR INSERT WITH CHECK (...)`, `FOR UPDATE USING (...) WITH CHECK (...)`, `FOR DELETE USING (...)`.
- The table owner bypasses RLS unless `FORCE ROW LEVEL SECURITY`; roles with `BYPASSRLS` always bypass.
- Set the tenant/user context per transaction (`SET LOCAL app.user_id = '42'`) and reset it when returning pooled connections.
- RLS predicates must be index-friendly; test plans with a non-superuser role.

### SQL injection

```python
# vulnerable: string concatenation
cur.execute("SELECT * FROM users WHERE email = '" + email + "'")

# safe: bound parameter
cur.execute("SELECT * FROM users WHERE email = %s", (email,))
```

```php
$stmt = $pdo->prepare('SELECT * FROM users WHERE id = ?');
$stmt->execute([$id]);
```

- Values can be parameterized; identifiers cannot. Allowlist table/column names or use `quote_ident()`.
- Dynamic SQL inside PL/pgSQL: `EXECUTE format('SELECT count(*) FROM %I WHERE %I = $1', tbl, col) USING val;`
- Never build `ORDER BY` from raw input; map user choices to fixed column names.
- Escape `%` and `_` in user-supplied `LIKE` patterns (`ESCAPE '\'`) to avoid wildcard injection.
- ORM raw fragments (`.raw()`, `extra()`, `whereRaw`) are injection points too.
- Secrets: never commit passwords; use `.pgpass` (mode 0600), a secret manager, or IAM/cloud auth. `PGPASSWORD` is visible in the process list.
- TLS: `sslmode=verify-full` with a pinned CA; restrict `pg_hba.conf` by network; disable `trust`.
- Auditing: `pgaudit` extension, `log_statement = 'ddl'` (or `all` briefly), `log_connections`, audit triggers into an append-only table.
- `SECURITY DEFINER` functions: `SET search_path = app, pg_temp`, `REVOKE EXECUTE ... FROM PUBLIC`.
- MySQL: `CREATE USER`, `GRANT ... ON db.*`, roles (8.0), no native RLS. SQLite: no users/grants — protect the file and use application-level authorization.

## 36) Administration basics

```conf
# postgresql.conf — starting points, tune with measurement
shared_buffers = 4GB                 # ~25% of RAM
effective_cache_size = 12GB         # ~50-75% of RAM, planner hint only
work_mem = 64MB                     # per sort/hash node, per connection
maintenance_work_mem = 1GB
max_connections = 200
wal_level = replica
max_wal_size = 4GB
checkpoint_timeout = 15min
random_page_cost = 1.1              # SSD
default_statistics_target = 100
autovacuum = on
```

```sql
ALTER SYSTEM SET work_mem = '64MB';
SELECT pg_reload_conf();             -- reloadable params
SHOW work_mem;
SELECT name, setting, unit, context FROM pg_settings WHERE name = 'work_mem';
```

- `postgresql.auto.conf` holds `ALTER SYSTEM` values; `postgresql.conf` is the base file; `pg_hba.conf` controls authentication.
- `context` in `pg_settings` tells you whether a change needs `reload`, `superuser`, `postmaster` restart or is `user`-settable.
- `shared_buffers`, `max_connections`, `wal_level`, `listen_addresses` require a restart.

### Backup and restore

```bash
pg_dump -Fc -d app -f /backup/app-$(date +%F).dump
pg_restore -d app_new -Fc /backup/app-2026-12-14.dump
pg_dumpall --globals-only -f /backup/roles.sql
pg_basebackup -D /backup/base -Fp -Xs -P -R
```

- Logical backups (`pg_dump`) are portable across versions; physical backups (`pg_basebackup`) enable PITR with WAL archiving.
- Test restores on a schedule; verify counts, constraints and application queries.
- Point-in-time recovery requires `archive_mode = on`, `archive_command`/`archive_libpq`, and a base backup.

### Maintenance

```sql
VACUUM (VERBOSE, ANALYZE) orders;
VACUUM FULL orders;                  -- rewrites the table, ACCESS EXCLUSIVE lock
ANALYZE orders;
REINDEX INDEX CONCURRENTLY idx_orders_user_created;
```

- Autovacuum handles routine cleanup; tune `autovacuum_vacuum_scale_factor` per large table (e.g. 0.01) and monitor `n_dead_tup`.
- `VACUUM FULL` and `CLUSTER` rewrite tables and block access; prefer `pg_repack` for online bloat removal.
- Transaction ID wraparound: monitor `age(datfrozenxid)` and never disable autovacuum.

### Monitoring queries

```sql
-- active sessions
SELECT pid, usename, state, wait_event_type, wait_event,
       now() - query_start AS duration, left(query, 80) AS query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY duration DESC;

-- table bloat indicators
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 10;

-- largest tables
SELECT relname, pg_size_pretty(pg_total_relation_size(relid)) AS total
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 10;

-- database activity
SELECT datname, numbackends, xact_commit, xact_rollback, blks_read, blks_hit,
       round(100.0 * blks_hit / nullif(blks_hit + blks_read, 0), 2) AS cache_hit_pct
FROM pg_stat_database;

-- replication lag
SELECT client_addr, state, sent_lsn, replay_lsn,
       pg_wal_lsn_diff(sent_lsn, replay_lsn) AS lag_bytes
FROM pg_stat_replication;
```

- `pg_stat_statements` for query cost; `pg_locks` + `pg_blocking_pids()` for contention; `pg_stat_progress_vacuum` for vacuum progress.
- MySQL: `SHOW STATUS`, `SHOW PROCESSLIST`, `performance_schema`, `mysqldump --single-transaction`, `mysqladmin status`.
- SQLite: `PRAGMA integrity_check;`, `PRAGMA journal_mode=WAL;`, `PRAGMA busy_timeout=5000;`, `VACUUM;`.
- Upgrades: minor versions in place; major versions via `pg_upgrade --link` or logical replication. Always read the release notes for breaking changes.

## 37) Style & idioms

- Uppercase keywords, lowercase snake_case identifiers; one clause per line; indent joins and subqueries.
- Always list columns explicitly; `SELECT *` breaks on schema changes and wastes I/O.
- Use explicit `JOIN ... ON`; avoid `NATURAL JOIN` and implicit comma joins.
- Schema-qualify objects in migrations and `SECURITY DEFINER` functions; set `search_path` deliberately.
- Prefer `timestamptz` + UTC in storage; convert in the application or at presentation.
- Use `numeric` for money, `bigint` identity keys, `text` + `CHECK` instead of arbitrary `varchar(n)` limits.
- Make columns `NOT NULL` by default; add `CHECK` for enums/status; declare FKs and index them.
- Name every constraint and index; unnamed constraints are painful to migrate later.
- Prefer `EXISTS` over `IN (subquery)`; prefer `count(*)` over `count(1)` (identical, but `*` is idiomatic).
- Write idempotent migrations (`IF NOT EXISTS`, guarded DDL); PostgreSQL supports transactional DDL — use it.
- Comment schemas/tables/columns with `COMMENT ON TABLE/COLUMN ... IS '...';`.
- Format with pgFormatter, sqlfluff or sql-formatter; lint migrations in CI.
- Keep transactions short; never hold one open across a network call or user interaction.
- Use `RETURNING` instead of a follow-up `SELECT`; use `ON CONFLICT` instead of check-then-insert races.
- Batch operations; avoid loops of single-row statements from the application.

## 38) Common pitfalls

| Pitfall | Fix |
|---|---|
| `WHERE col = NULL` | `IS NULL` / `IS NOT DISTINCT FROM` |
| `NOT IN (subquery)` with NULLs | `NOT EXISTS` |
| `COUNT(col)` misses NULLs | `COUNT(*)` for row count |
| Missing columns in `GROUP BY` | group by all non-aggregated columns |
| Integer division `7/2 = 3` | cast to `numeric`: `7::numeric / 2` |
| Function/cast on indexed column | rewrite as a range or add an expression index |
| `timestamp` vs `timestamptz` | store `timestamptz`, set session `TimeZone` |
| `now()` inside a long transaction | use `clock_timestamp()` when real time matters |
| `LIMIT` without `ORDER BY` | add a deterministic `ORDER BY` |
| `OFFSET` pagination drifts | keyset pagination on `(sort_key, id)` |
| `BETWEEN` on timestamps | `>= start AND < next_day` |
| N+1 queries | joins, `IN` batches, eager loading |
| Missing FK index | index every FK column |
| Over-indexing | drop unused indexes; measure write cost |
| `SELECT *` in app code | explicit column list |
| Sequence gaps | normal; never assume contiguous IDs |
| `ON CONFLICT` without unique index | add the unique constraint/index |
| `UPDATE ... FROM` with duplicate matches | make the join unique |
| DDL blocks reads/writes | `lock_timeout`, `CONCURRENTLY`, `NOT VALID` |
| Long transactions bloat tables | commit often; monitor `pg_stat_activity` |
| Deadlocks from inconsistent order | lock rows in a fixed order, retry `40P01` |
| String-concatenated SQL | bound parameters; allowlist identifiers |
| `char(n)` padding surprises | use `text`/`varchar` |
| Float equality | compare with tolerance or use `numeric` |
| Case/accent assumptions | explicit `lower()`/`citext`/`unaccent` |
| MySQL `||` is OR | use `CONCAT()` or enable `PIPES_AS_CONCAT` |
| SQLite dynamic typing | `STRICT` tables (3.37+) or `CHECK` |
| Unquoted reserved word | quote it or rename |

## 39) Dialect differences

| Feature | PostgreSQL 16 | MySQL 8 | SQLite 3 |
|---|---|---|---|
| Auto increment | `GENERATED ... AS IDENTITY`, `serial` | `AUTO_INCREMENT` | `INTEGER PRIMARY KEY` (+ `AUTOINCREMENT`) |
| Upsert | `ON CONFLICT ... DO UPDATE` | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT ... DO UPDATE` (3.24+) |
| `RETURNING` | yes (DML) | no (MariaDB yes) | yes (3.35+) |
| `MERGE` | yes (15+) | no (uses upsert) | no |
| Limit/offset | `LIMIT n OFFSET m` | `LIMIT m, n` or `LIMIT n OFFSET m` | `LIMIT n OFFSET m` |
| Boolean | native `boolean` | `TINYINT(1)` | 0/1, no type |
| JSON | `json`, `jsonb` + operators/GIN | `JSON` + `JSON_TABLE` | JSON functions on `TEXT` |
| String concat | `||` | `CONCAT()` (`||` = OR) | `||` |
| `ILIKE` | yes | no (case-insensitive collation) | no (`LIKE` is case-insensitive for ASCII) |
| Regex | `~`, `regexp_*` | `REGEXP`, `REGEXP_*` | no default |
| `FULL OUTER JOIN` | yes | no (emulate with `UNION`) | 3.39+ |
| `DISTINCT ON` | yes | no (window/`GROUP BY`) | no |
| Window functions | yes | 8.0+ | 3.25+ |
| Recursive CTE | yes | 8.0+ | 3.8.3+ |
| Partial index | yes | no | yes |
| Expression index | yes | functional index 8.0.13+ | yes |
| Covering `INCLUDE` | yes | no | no |
| Index types | B-tree, hash, GIN, GiST, SP-GiST, BRIN | B-tree, fulltext, spatial | B-tree |
| Materialized view | yes | no | no |
| Stored procedures | `CREATE PROCEDURE` (11+) | `CREATE PROCEDURE` | no |
| Triggers | row + statement, transition tables | row only | row + statement |
| RLS | yes | no | no |
| Schemas | yes (`search_path`) | database = schema | `main`/`temp`/attached |
| Arrays / enums | native | `JSON` / inline `ENUM` | `JSON` / `CHECK` |
| UUID | `uuid` type | `CHAR(36)`/`BINARY(16)` | `TEXT`/`BLOB` |
| `UPDATE ... FROM` | yes | `UPDATE ... JOIN` | 3.33+ |
| `DELETE ... USING` | yes | `DELETE ... JOIN` | no |
| `generate_series` | yes | no (recursive CTE) | no (recursive CTE) |
| `COPY` / bulk load | `COPY`, `\copy` | `LOAD DATA INFILE` | `.import` |
| Transactional DDL | yes | no (implicit commit) | yes |
| Default isolation | Read Committed | Repeatable Read | Serializable |
| Case sensitivity | case-sensitive text | collation-dependent | `LIKE` ASCII-insensitive |

## 40) Command appendix

```bash
# connection
psql -h HOST -p 5432 -U USER -d DB
psql "postgresql://USER:PASS@HOST:5432/DB?sslmode=verify-full"
mysql -h HOST -P 3306 -u USER -p DB
sqlite3 FILE.db

# inspect
psql -c '\l' -c '\dt' -c '\d users' -c '\dn' -c '\du' -c '\dx'
mysql -e 'SHOW DATABASES; SHOW TABLES; DESCRIBE users;'
sqlite3 FILE.db '.tables' '.schema users' '.indexes'

# execute scripts
psql -v ON_ERROR_STOP=1 -f schema.sql -d DB
psql -c "SELECT 1" -d DB
mysql DB < schema.sql
sqlite3 FILE.db < schema.sql

# export / import
psql -c "\copy users TO 'users.csv' CSV HEADER" -d DB
psql -c "\copy users FROM 'users.csv' CSV HEADER" -d DB
mysql -e "SELECT * FROM users" DB > users.tsv
sqlite3 FILE.db '.mode csv' '.import users.csv users'

# backup / restore
pg_dump -Fc -d DB -f db.dump
pg_restore -d DB2 -Fc db.dump
pg_dumpall --globals-only -f roles.sql
mysqldump --single-transaction DB > db.sql
mysql DB2 < db.sql
sqlite3 FILE.db "VACUUM INTO 'backup.db'"

# maintenance / diagnostics
psql -c "VACUUM (ANALYZE) users" -d DB
psql -c "REINDEX INDEX CONCURRENTLY idx" -d DB
psql -c "SELECT * FROM pg_stat_activity" -d DB
pg_isready -h HOST -p 5432
pgbench -i -s 10 DB && pgbench -c 20 -T 60 DB
mysqladmin status
sqlite3 FILE.db 'PRAGMA integrity_check;'
```

## 41) Official resources

- PostgreSQL 16 documentation: <https://www.postgresql.org/docs/16/>
- PostgreSQL 17 documentation: <https://www.postgresql.org/docs/17/>
- PostgreSQL source and release notes: <https://www.postgresql.org/docs/release/>
- MySQL 8.0 Reference Manual: <https://dev.mysql.com/doc/refman/8.0/en/>
- MySQL 8.4 Reference Manual: <https://dev.mysql.com/doc/refman/8.4/en/>
- SQLite documentation: <https://www.sqlite.org/docs.html>
- SQLite language reference: <https://www.sqlite.org/lang.html>
- SQL standard overview (ISO/IEC 9075:2023): <https://www.iso.org/standard/76583.html>
- pgTAP documentation: <https://pgtap.org/documentation.html>
- PgBouncer documentation: <https://www.pgbouncer.org/usage.html>


