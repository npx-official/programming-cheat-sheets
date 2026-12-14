# SQL — Cheat Sheet

> لغة استعلام علائقية تصريحية — PostgreSQL 16 أولًا، مع ملاحظات فروق MySQL 8 وSQLite.

## 1) نظرة عامة

| الجانب | ملاحظات |
|---|---|
| نموذج البرمجة | تصريحي، موجّه للمجموعات: تصف النتيجة، والمخطّط يختار خطة التنفيذ |
| النوع | مخطط قوي ثابت؛ التحويلات صريحة أو محكومة بقواعد الإسناد |
| التنفيذ | تحليل ← إعادة كتابة ← تخطيط/تحسين ← تنفيذ؛ القراءات تستخدم لقطات MVCC |
| المعيار | SQL:2023؛ كل محرك يوسّعه (PL/pgSQL، T-SQL، PL/SQL) |
| التخزين | جداول heap + فهارس + WAL؛ فهرس InnoDB المجمّع (MySQL)؛ ملف واحد (SQLite) |
| الاستخدام النموذجي | تطبيقات OLTP، تقارير، تحليلات، قوائم مهام، مستندات JSON (JSONB)، مضمّن (SQLite) |

- SQL وحده لا حلقات ولا متغيرات؛ الإضافات الإجرائية تضيفها (PL/pgSQL، T-SQL، روتينات MySQL).
- نفس الجملة قد تكون سريعة أو بطيئة حسب الفهارس والإحصاءات وحجم البيانات — قِس دائمًا.
- الإصدارات المرجعية هنا: PostgreSQL 16 (2023) و17 (2024) و18 (2025)؛ MySQL 8.0/8.4 LTS؛ SQLite ‏3.45+.

## 2) التثبيت والعملاء والاتصال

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

| ‏URI / DSN | مثال |
|---|---|
| PostgreSQL URI | `postgresql://user:pass@host:5432/dbname?sslmode=require` |
| ‏libpq keyword DSN | `host=db port=5432 dbname=app user=app password=secret sslmode=verify-full` |
| MySQL DSN | `mysql://user:pass@host:3306/dbname` |
| مسار SQLite | `file:app.db?mode=rwc` (وضع URI) |

### أوامر وصفية تفاعلية

| المهمة | psql | mysql | sqlite3 |
|---|---|---|---|
| سرد قواعد البيانات | `\l` | `SHOW DATABASES;` | غير موجود (ملفات) |
| الاتصال | `\c appdb` | `USE appdb;` | `.open app.db` |
| سرد الجداول | `\dt` | `SHOW TABLES;` | `.tables` |
| وصف جدول | `\d users`، `\d+ users` | `DESCRIBE users;` | `.schema users` |
| سرد المخططات | `\dn` | `SHOW DATABASES;` | `.databases` |
| سرد الدوال | `\df` | `SHOW FUNCTION STATUS;` | غير موجود |
| سرد الأدوار | `\du` | `SELECT user, host FROM mysql.user;` | غير موجود |
| الإضافات | `\dx` | `SHOW PLUGINS;` | غير موجود |
| تشغيل ملف | `\i schema.sql` | `source schema.sql` | `.read schema.sql` |
| تحرير المخزن | `\e` | `edit` | غير موجود |
| إخراج موسّع | `\x` | منهي `\G` | `.mode box` |
| التوقيت | `\timing` | `SHOW PROFILES;` | `.timer on` |
| تكرار الاستعلام | `\watch 5` | غير موجود | غير موجود |
| خروج | `\q` | `quit` | `.quit` |

- ‏`\copy` يعمل جانب العميل (بأذوناتك)؛ و`COPY` جانب الخادم (يحتاج `pg_read_server_files` أو مستخدمًا فائقًا).
- ‏`\gexec` ينفّذ نتيجة استعلام كنص SQL — مفيد لـ DDL المولّد.

### أدوات GUI وCLI والنظام البيئي

- GUI: ‏pgAdmin وDBeaver وDataGrip وTablePlus وBeekeeper Studio وHeidiSQL ‏(MySQL) وDB Browser for SQLite.
- ‏CLI أفضل: pgcli وmycli وlitecli (إكمال تلقائي + تلوين بناء).
- أدوات الهجرة: Flyway وLiquibase وAlembic ‏(SQLAlchemy) وهجرات Django وRails ActiveRecord وPrisma Migrate وgolang-migrate وSqitch وAtlas.
- ‏ORMs: ‏SQLAlchemy وDjango ORM وActiveRecord وHibernate/JPA وPrisma وSequelize وTypeORM وGORM وEcto.
- ‏Drivers: ‏psycopg 3 وasyncpg وnode-postgres ‏(`pg`) وpgx ‏(Go) وJDBC وmysql2 وbetter-sqlite3.
- ‏ORM يكتب SQL نيابة عنك؛ تعلّم قراءة مخرجات `EXPLAIN` وسجل الاستعلامات المولّدة على أي حال.

## 3) البنية والمعرّفات والكلمات المحجوزة

```sql
-- line comment
/* block comment (nested in PostgreSQL) */

SELECT id, email AS mail
FROM public.users u          -- schema-qualified, alias without AS
WHERE u.active
ORDER BY u.id DESC
LIMIT 10;
```
- الجمل تنتهي بـ `;`. الكلمات غير حساسة لحالة الأحرف؛ المعرّفات غير المقتبسة تُطوى إلى أحرف صغيرة في PostgreSQL.
- ‏`"MixedCase"` حسّاس للحالة؛ و`'text'` حرفي سلسلة؛ و`$$body$$` اقتباس دولاري (أجسام الدوال).
- نمط المعرّف: `[A-Za-z_][A-Za-z0-9_$]*`. ‏PostgreSQL يبتّر عند 63 بايتًا؛ ‏MySQL يسمح بـ 64 حرفًا؛ ‏SQLite لا حد عملي له.
- استخدم `SELECT * FROM pg_get_keywords();` للتحقق من الكلمات المحجوزة؛ اقتبس بـ `"..."` ‏(PostgreSQL/SQLite) أو علامات التنصيص العكسي (MySQL).
- ‏`NULL` يعني غير معروف، لا فارغ؛ و`TRUE`/`FALSE` حرفيا منطق.
- عائلات الجمل: DDL ‏(`CREATE`، `ALTER`، `DROP`)، DML ‏(`INSERT`، `UPDATE`، `DELETE`، `MERGE`)، DQL ‏(`SELECT`)، DCL ‏(`GRANT`، `REVOKE`)، TCL ‏(`BEGIN`، `COMMIT`، `ROLLBACK`).

| اتفاقية التسمية | مثال |
|---|---|
| جداول بصيغة الجمع snake_case | `order_items` |
| أعمدة بصيغة المفرد snake_case | `created_at`، `user_id` |
| المفتاح الأساسي | `id` |
| المفتاح الخارجي | `<table>_id` ‏(`user_id`) |
| فهرس | `idx_<table>_<columns>` |
| قيد فريد / FK / check | بادئات `uq_`، `fk_`، `ck_` |

## 4) أنواع البيانات والحرفيات

### الأعداد

| النوع | الحجم | المدى / الدقة |
|---|---|---|
| `smallint` ‏(`int2`) | ‏2 بايت | -32768 … 32767 |
| `integer` ‏(`int`، `int4`) | ‏4 بايت | -2147483648 … 2147483647 |
| `bigint` ‏(`int8`) | ‏8 بايت | -9223372036854775808 … 9223372036854775807 |
| `numeric(p,s)` / `decimal` | متغيّر | دقيق؛ ‏p ≤ 131072 رقمًا، ‏s ≤ 16383 ‏(PostgreSQL) |
| `real` ‏(`float4`) | ‏4 بايت | ~6 أرقام معنوية |
| `double precision` ‏(`float8`) | ‏8 بايت | ~15 رقمًا معنويًا |
| `smallserial` / `serial` / `bigserial` | 2/4/8 | زيادة تلقائية قديمة (تسلسل + افتراضي) |

- المال: `numeric(12,2)`، أبدًا `real`/`double`. ‏`money` يعتمد على locale — تجنّبه.
- ‏MySQL يضيف `TINYINT` و`MEDIUMINT` وصيغ `UNSIGNED` و`DECIMAL`؛ ‏SQLite يخزّن `INTEGER`/`REAL`/`NUMERIC` بعرض ديناميكي ولا نوع عشري حقيقي (خزّن السنتات كعدد صحيح أو نص).

### النص والمنطق والثنائي

| النوع | ملاحظات |
|---|---|
| `text` | طول غير محدود (≈1 GB)، بلا حشو |
| `varchar(n)` | حد بالأحرف؛ نفس أداء `text` في PostgreSQL |
| `char(n)` | طول ثابت بحشو مسافات — المقارنات تتجاهل المسافات الختامية |
| `boolean` | ‏`TRUE`/`FALSE`/`NULL`؛ PostgreSQL يقبل أيضًا `t` و`f` و`yes` و`no` و`1` و`0` |
| `bytea` | ثنائي: `'\xDEADBEEF'` أو `decode('DEADBEEF','hex')` |

- ‏MySQL: ‏`VARCHAR(n)` حتى 65535 بايتًا لكل صف؛ ‏`TEXT`/`BLOB` تُخزّن خارج الصفحة؛ فضّل `utf8mb4`.
- ‏MySQL لا منطق حقيقي — ‏`TINYINT(1)` بقيمتي 0/1؛ ‏SQLite لا نوع منطق، استخدم 0/1 (الكلمتان `TRUE`/`FALSE` منذ 3.23).
- ‏SQLite لا يفرض طولًا؛ ‏`VARCHAR(50)` مجرد affinity.

### التاريخ والوقت

| النوع | المعنى |
|---|---|
| `date` | تاريخ تقويمي |
| `time` / `timetz` | وقت اليوم، مع/دون منطقة زمنية |
| `timestamp` | تاريخ + وقت، دون منطقة زمنية |
| `timestamptz` | لحظة، تُخزّن UTC وتُعرض بمنطقة جلسة `TimeZone` |
| `interval` | مدة (`'1 day 02:30:00'`) |

```sql
SELECT DATE '2026-01-31',
       TIME '12:30:00',
       TIMESTAMP '2026-01-31 12:30:00',
       TIMESTAMPTZ '2026-01-31 12:30:00+01',
       INTERVAL '1 day 2 hours';
```
- ‏MySQL: ‏`DATETIME` (دون منطقة) مقابل `TIMESTAMP` (يُحوّل إلى UTC، ينتهي مداه 2038)؛ ‏`TIME` و`YEAR`.
- ‏SQLite: لا نوع تاريخ؛ خزّن نص ISO-8601 ‏`TEXT` أو epoch يونكس `INTEGER` أو يوم جوليان `REAL`، واستخدم `date()`/`datetime()`/`strftime()`.

### ‏UUID وJSON والمصفوفات والعددات

| النوع | PostgreSQL | MySQL 8 | SQLite |
|---|---|---|---|
| UUID | `uuid` + `gen_random_uuid()` | `CHAR(36)` أو `BINARY(16)` | `TEXT`/`BLOB` |
| JSON | `json` (نص) / `jsonb` (ثنائي، قابل للفهرسة) | `JSON` | `TEXT` + دوال JSON |
| مصفوفة | `int[]`، `text[][]`، `ARRAY[1,2,3]`، `'{1,2,3}'` | `JSON` أو جدول فرعي | `JSON` أو جدول فرعي |
| عدّاد | `CREATE TYPE mood AS ENUM (...)` | `ENUM(...)` ضمني | `CHECK (x IN (...))` |

```sql
CREATE TYPE mood AS ENUM ('sad', 'ok', 'happy');
ALTER TYPE mood ADD VALUE 'great';              -- PG 12+, cannot be used in same transaction

SELECT ARRAY[1, 2, 3] AS a, '{1,2,3}'::int[] AS b;
SELECT '{"k": [1, 2]}'::jsonb;
SELECT '\xDEADBEEF'::bytea;
```
- إضافات PostgreSQL: ‏`inet` و`cidr` و`macaddr` و`tsvector`/`tsquery` وأنواع المدى (`int4range`، `tstzrange`) والمديات المتعددة (PG 14+) و`bit`/`varbit` و`xml` والأنواع الهندسية؛ و`citext` و`hstore` إضافات.
- النطاقات تغلّف نوعًا بقيود: `CREATE DOMAIN email AS text CHECK (VALUE ~ '^[^@]+@[^@]+$');`

## 5) التحويل والتنسيق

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
- ‏`::` اختصار PostgreSQL؛ المعياري `CAST(x AS type)`.
- ‏MySQL: ‏`CAST(x AS SIGNED | UNSIGNED | CHAR | DECIMAL(10,2) | DATETIME | JSON)`.
- ‏SQLite: ‏`CAST(x AS INTEGER | REAL | TEXT | BLOB)` زائد قواعد affinity للعمود؛ القيم قد تتغيّر نوعًا لكل صف.
- تحويل سلسلة إلى عدد يرفع `22P02 invalid_text_representation` عند مدخل سيئ. تحقق أولًا:

```sql
SELECT CASE WHEN v ~ '^\d+$' THEN v::int END FROM t;
SELECT pg_input_is_valid('abc', 'integer');        -- false (PG 16+)
SELECT * FROM pg_input_error_info('abc', 'integer');
```
- تنسيق الأعداد/التواريخ واعٍ بـ locale؛ اضبط `lc_monetary`/`lc_time` عن قصد أو نسّق في التطبيق.
- ‏`NULL::int` لا بأس به؛ ‏`COALESCE(x, 0)` هو أسلوب الافتراضي المعتاد.

## 6) ‏DDL — قواعد البيانات والمخططات والجداول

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
- ‏MySQL: ‏`CREATE DATABASE appdb CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;` و`ENGINE=InnoDB` و`ALTER TABLE ... MODIFY COLUMN` و`RENAME TABLE a TO b`.
- ‏SQLite: ملف واحد لكل قاعدة؛ ‏`ATTACH DATABASE 'other.db' AS other;`. ‏`ALTER TABLE` يدعم فقط `ADD COLUMN` و`RENAME COLUMN` (منذ 3.25) و`DROP COLUMN` (منذ 3.35) و`RENAME TO`؛ التغييرات الأخرى تحتاج نمط إعادة الإنشاء-نسخ-إعادة التسمية.
- DDL معاملاتي في PostgreSQL وSQLite؛ ‏MySQL DDL يسبب commit ضمنيًا.

## 7) القيود والمفاتيح والأعمدة المولّدة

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

| القيد | الغرض / ملاحظات |
|---|---|
| `NOT NULL` | يرفض NULL؛ الافتراضي قابل للفراغ |
| `DEFAULT` | تعبير يُقيّم لكل صف (`now()`، `gen_random_uuid()`) |
| `PRIMARY KEY` | فريد + غير فارغ؛ واحد لكل جدول |
| `UNIQUE` | يسمح بـ NULLs متعددة في PostgreSQL (واحد في SQL Server) |
| `FOREIGN KEY` | سلامة مرجعية؛ إجراءات: `CASCADE` و`SET NULL` و`SET DEFAULT` و`RESTRICT` و`NO ACTION` |
| `CHECK` | مسند صف؛ ‏`NOT VALID` ثم `VALIDATE CONSTRAINT` يتجنب قفلًا طويلًا |
| `EXCLUDE` | PostgreSQL فقط: يمنع تداخل المدى/القيم (يحتاج GiST) |
| `DEFERRABLE` | التحقق عند `COMMIT` بدل كل جملة (FK/فريد) |

```sql
-- no two bookings of the same room may overlap
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE bookings ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (room_id WITH =, tstzrange(starts_at, ends_at) WITH &&);
```
- ‏PostgreSQL **لا** يفهرس أعمدة المفاتيح الخارجية تلقائيًا — أضف فهرسًا على كل FK تربط عبره أو تحذف متسلسلًا.
- هوية مقابل serial:

```sql
id bigint GENERATED ALWAYS AS IDENTITY;   -- SQL standard, PG 10+, rejects manual inserts
id bigint GENERATED BY DEFAULT AS IDENTITY; -- allows explicit values
id bigserial;                              -- legacy: sequence + DEFAULT nextval()
```
- ‏`OVERRIDING SYSTEM VALUE` يسمح بقيم صريحة في عمود `GENERATED ALWAYS`.
- أعمدة مولّدة (PG 12+، مخزّنة فقط حتى يضيف PG 18 الافتراضي):

```sql
total numeric GENERATED ALWAYS AS (qty * price) STORED;
```
- ‏MySQL: ‏`AUTO_INCREMENT` و`GENERATED ALWAYS AS (...) STORED|VIRTUAL` و`UNIQUE KEY` و`FOREIGN KEY ... ON DELETE`.
- ‏SQLite: ‏`INTEGER PRIMARY KEY` مرادف لـ `rowid`؛ ‏`AUTOINCREMENT` يمنع فقط إعادة استخدام rowid؛ ‏`PRAGMA foreign_keys = ON;` مطلوب لكل اتصال؛ أعمدة مولّدة منذ 3.31.

## 8) ‏DML — ‏INSERT وUPDATE وDELETE وMERGE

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
- ‏`ON CONFLICT` يحتاج فهرسًا فريدًا أو استثنائيًا على هدف التعارض؛ ‏`EXCLUDED` هو الصف المقترح.
- إدخال مشروط upsert: ‏`DO UPDATE SET ... WHERE counters.n < 100`.
- ‏MySQL: ‏`INSERT ... ON DUPLICATE KEY UPDATE n = n + VALUES(n)` (مهمل) أو alias صف `INSERT ... AS new ... SET n = n + new.n` (منذ 8.0.19)؛ ‏`REPLACE INTO` يحذف ثم يدخل (مدمّر)؛ ‏`INSERT IGNORE` يبتلع الأخطاء.
- ‏SQLite: ‏`INSERT ... ON CONFLICT (col) DO UPDATE SET ...` (منذ 3.24)، ‏`INSERT OR IGNORE/REPLACE`، ‏`RETURNING` (منذ 3.35).
- ‏`RETURNING` يعمل لـ `INSERT`/`UPDATE`/`DELETE` في PostgreSQL وSQLite؛ ‏MySQL لا `RETURNING` (MariaDB نعم).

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
- ‏MySQL لا `UPDATE ... FROM`: استخدم `UPDATE orders o JOIN users u ON u.id = o.user_id SET ...`.
- ‏SQLite يدعم `UPDATE ... FROM` منذ 3.33.
- إذا طابق `FROM`/الربط صف هدف أكثر من مرة، النتيجة غير محددة — اجعل الربط فريدًا.

```sql
DELETE FROM sessions WHERE expires_at < now() RETURNING id;

DELETE FROM orders o
USING users u
WHERE u.id = o.user_id AND u.deleted_at IS NOT NULL;
```
- ‏`TRUNCATE` أسرع بكثير من `DELETE` لكن يأخذ `ACCESS EXCLUSIVE` وليس آمنًا بـ MVCC للقارئين المتزامنين.
- اختبر الجمل المدمّرة بتشغيل نفس `WHERE` كـ `SELECT` وداخل معاملة أولًا.

```sql
-- MERGE (PostgreSQL 15+, SQL:2003)
MERGE INTO customers c
USING staging s ON c.id = s.id
WHEN MATCHED AND s.deleted THEN DELETE
WHEN MATCHED THEN UPDATE SET name = s.name, updated_at = now()
WHEN NOT MATCHED THEN INSERT (id, name) VALUES (s.id, s.name);
```

## 9) ‏SELECT وترتيب التقييم المنطقي

| الترتيب | البند | يرى |
|---|---|---|
| 1 | `FROM` / `JOIN` | جداول أساسية، تنتج صفوفًا |
| 2 | `WHERE` | صفوف فردية (لا تجميعات، لا أسماء مستعارة) |
| 3 | `GROUP BY` | مجموعات |
| 4 | `HAVING` | مجموعات + تجميعات |
| 5 | `WINDOW` | تعريفات نوافذ مسماة |
| 6 | `SELECT` | تعبيرات، أسماء مستعارة |
| 7 | `DISTINCT` | إزالة تكرار صفوف الإخراج |
| 8 | `ORDER BY` | أسماء مستعارة وتعبيرات |
| 9 | `LIMIT` / `OFFSET` | عدد الصفوف النهائي |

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
- ‏`DISTINCT ON` يحتفظ بأول صف لكل مجموعة وفق `ORDER BY`؛ ‏MySQL يحاكيه بـ `GROUP BY` + `ANY_VALUE()` أو دالة نافذة.
- ‏MySQL يدعم `NULLS FIRST/LAST`؟ لا — حاكِ بـ `ORDER BY col IS NULL, col`. ‏SQLite يدعم منذ 3.30.
- ‏`ORDER BY 1` (ترتيبي) يعمل لكن ينكسر عند تغيّر قائمة التحديد؛ فضّل الأسماء.
- ‏`LIMIT n OFFSET m` في PostgreSQL/SQLite؛ المعياري `FETCH FIRST n ROWS ONLY`؛ ‏MySQL يقبل أيضًا `LIMIT m, n`.
- ‏`LIMIT` دون `ORDER BY` يعيد مجموعة عشوائية من الصفوف.
- ‏`TABLESAMPLE SYSTEM (1)` يقرأ عينة عشوائية من الصفحات (PostgreSQL).

## 10) الربط وعملية المجموعات

| الربط | يعيد |
|---|---|
| `INNER JOIN` | صفوف مطابقة على الجانبين |
| `LEFT JOIN` | كل صفوف اليسار، NULLs عند عدم التطابق |
| `RIGHT JOIN` | كل صفوف اليمين |
| `FULL OUTER JOIN` | كل الصفوف من الجانبين |
| `CROSS JOIN` | حاصل ضرب ديكارتي |
| `LATERAL` | استعلام فرعي مرتبط لكل صف يساري |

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
- شرط في `ON` يصفّي الجانب المربوط؛ نفس الشرط في `WHERE` يحوّل الربط الخارجي إلى داخلي.
- ‏`USING (id)` تدمج عمود الربط؛ ‏`NATURAL JOIN` يربط كل عمود متماثل الاسم — تجنّبه في استعلامات الإنتاج.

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
- ‏MySQL يدعم `LATERAL` منذ 8.0.14؛ ‏SQLite لا `LATERAL` — استخدم استعلامًا فرعيًا مرتبطًا أو دالة نافذة.
- ‏MySQL لا `FULL OUTER JOIN`؛ حاكِ بـ `LEFT JOIN ... UNION ALL ... WHERE right.id IS NULL`.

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
- عمليات المجموعات تتطلب نفس عدد الأعمدة وأنواعًا متوافقة؛ ‏`ORDER BY`/`LIMIT` ينطبقان على النتيجة كلها.
- ‏`INTERSECT ALL` / `EXCEPT ALL` يحتفظان بالتعددية (PostgreSQL).
- ‏MySQL أضاف `INTERSECT`/`EXCEPT` في 8.0.31؛ ‏SQLite لديه الأربعة.

## 11) الاستعلامات الفرعية وCTEs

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
- ‏`NOT IN (subquery)` يعيد لا صفوف إذا أنتج الاستعلام الفرعي NULL؛ فضّل `NOT EXISTS`.
- ‏`EXISTS` يتوقف عند أول تطابق؛ المخطّط يحوّل `IN`/`EXISTS` إلى semi-joins.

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
- ‏PostgreSQL 12+ يدمج CTEs افتراضيًا؛ ‏`WITH x AS MATERIALIZED (...)` يفرض حاجزًا، و`NOT MATERIALIZED` يفرض الدمج.
- ‏CTE مرئي فقط للجملة التي تليه؛ سلسل عدة منها بفواصل.
- ‏MySQL 8.0+ وSQLite 3.8.3+ يدعمان CTEs.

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
- ‏`UNION ALL` في الحد العودي مطلوب للتكرار؛ ‏`UNION` يزيل التكرار وقد يدخل في حلقة لا نهائية على بيانات غير مستقرة.
- ‏PostgreSQL 14+ لديه `CYCLE id SET is_cycle USING path` للكشف عن الدورات تصريحيًا.
- ‏CTEs المعدّلة للبيانات (PostgreSQL فقط) تنفّذ في نفس اللقطة:

```sql
WITH moved AS (
  DELETE FROM jobs WHERE status = 'done' RETURNING *
)
INSERT INTO jobs_archive SELECT * FROM moved;
```

## 12) التجميع ومجموعات التجميع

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

| المجمع | ملاحظات |
|---|---|
| `count(*)` | صفوف، شاملة صفوف كلها NULL |
| `count(col)` | قيم غير NULL فقط |
| `sum`، `avg` | ‏`avg` للأعداد الصحيحة `numeric` في PostgreSQL |
| `bool_and`، `bool_or`، `every` | تلخيصات منطقية |
| `string_agg(col, ', ' ORDER BY col)` | إلحاق لكل مجموعة |
| `array_agg(col)`، `jsonb_agg(col)`، `jsonb_object_agg(k, v)` | جمع في مصفوفات/JSON |
| `percentile_cont(0.5) WITHIN GROUP (ORDER BY x)` | وسيط/استيفاء |
| `mode() WITHIN GROUP (ORDER BY x)` | القيمة الأكثر تكرارًا |
| `stddev_*`، `variance`، `corr`، `regr_slope` | إحصاءات |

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
- ‏`GROUPING(col)` يعيد 1 عندما لُفّ العمود إلى NULL، مميزًا NULL الحقيقي عن المجموع الفرعي.
- ‏MySQL يدعم `GROUP BY ... WITH ROLLUP` و`GROUPING()` لكن لا `GROUPING SETS`/`CUBE`؛ ‏SQLite لا أيًا منها.
- كل عمود تحديد غير مجمّع يجب أن يظهر في `GROUP BY` (‏MySQL يفرض بـ `ONLY_FULL_GROUP_BY`، افتراضي منذ 8.0).

## 13) الدوال النافذة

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

| الدالة | النتيجة |
|---|---|
| `row_number()` | ‏1، 2، 3 … فريد لكل قسم |
| `rank()` | التعادلات تشارك رتبة ثم فجوة (1، 1، 3) |
| `dense_rank()` | التعادلات تشارك رتبة دون فجوة (1، 1، 2) |
| `ntile(n)` | رقم المجموعة 1..n |
| `lag(col, offset, default)` / `lead(...)` | قيمة الصف السابق/التالي |
| `first_value` / `last_value` / `nth_value` | قيمة عند حافة الإطار |
| `percent_rank` / `cume_dist` | رتبة نسبية / توزيع تراكمي |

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
- الإطار الافتراضي `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`؛ ‏`last_value` يعيد الصف الحالي لذلك إلا إذا حددت `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.
- الأطر: `ROWS` (صفوف فيزيائية)، `RANGE` (نقّاد قيم)، `GROUPS` (مجموعات نقّاد، PG 11+)؛ ‏`EXCLUDE CURRENT ROW | TIES | GROUP`.
- النوافذ المسماة تبقي الاستعلامات مقروءة:

```sql
SELECT sum(total) OVER w, avg(total) OVER w
FROM orders
WINDOW w AS (PARTITION BY user_id ORDER BY created_at);
```
- الدوال النافذة تنفّذ بعد `WHERE`/`GROUP BY`/`HAVING` وقبل `ORDER BY`/`LIMIT`؛ لا تظهر في `WHERE` — غلّف الاستعلام في استعلام فرعي أو CTE.
- ‏`sum(total) OVER ()` يعطي المجموع الكلي لحسابات النسبة من المجموع.
- ‏MySQL 8.0+ وSQLite 3.25+ يدعمان الدوال النافذة؛ MariaDB 10.2+.

## 14) العوامل والأولوية

| المجموعة | العوامل |
|---|---|
| حسابية | `+ - * / %`، `^` (أس)، `|/` (جذر)، `||/` (جذر تكعيبي)، `@` (مطلق)، `div`/`mod` ‏(MySQL) |
| مقارنة | `= <> != < <= > >=`، ‏`IS [NOT] NULL`، ‏`IS [NOT] DISTINCT FROM` |
| مدى / مجموعة | `BETWEEN ... AND ...`، ‏`IN (...)`، ‏`NOT IN`، ‏`ANY`، ‏`ALL`، ‏`SOME` |
| نمط | `LIKE`، ‏`ILIKE` ‏(PG)، ‏`SIMILAR TO`، ‏`~ ~* !~ !~*` ‏(regex) |
| منطقي | `AND`، ‏`OR`، ‏`NOT` (ثلاثي القيم) |
| سلسلة | `||` إلحاق (PG/SQLite)؛ ‏MySQL ‏`CONCAT()` ‏(`||` هو OR إلا مع `PIPES_AS_CONCAT`) |
| بتّي | `& | # << >> ~` ‏(PG يستخدم `#` لـ XOR؛ ‏MySQL يستخدم `^`) |
| JSON | `-> ->> #> #>> @> <@ ? ?\| ?& #-` |
| مصفوفة / مدى | `@> <@ && \|\|` |

الأولوية، من الأعلى للأدنى:

| المستوى | العوامل | الترابط |
|---|---|---|
| 1 | `.` (فاصل عمود/جدول) | يسار |
| 2 | تحويل `::` | يسار |
| 3 | `[ ]` اشتراك مصفوفة | يسار |
| 4 | أحادي `+ -` | يمين |
| 5 | `^` | يسار |
| 6 | `* / %` | يسار |
| 7 | `+ -` | يسار |
| 8 | أي عامل آخر (`||`، `->`، `@>`، …) | يسار |
| 9 | `BETWEEN`، `IN`، `LIKE`، `ILIKE`، `SIMILAR TO` | — |
| 10 | `< > = <= >= <>` | — |
| 11 | `IS`، `ISNULL`، `NOTNULL` | — |
| 12 | `NOT` | يمين |
| 13 | `AND` | يسار |
| 14 | `OR` | يسار |

- أضف أقواسًا عند خلط `AND`/`OR` — أخطاء الأولوية صامتة.
- منطق ثلاثي القيم:

| ‏`a AND b` | TRUE | FALSE | NULL |
|---|---|---|---|
| TRUE | TRUE | FALSE | NULL |
| FALSE | FALSE | FALSE | FALSE |
| NULL | NULL | FALSE | NULL |

| ‏`a OR b` | TRUE | FALSE | NULL |
|---|---|---|---|
| TRUE | TRUE | TRUE | TRUE |
| FALSE | TRUE | FALSE | NULL |
| NULL | TRUE | NULL | NULL |

- ‏`NOT NULL` هو `NULL`؛ ‏`NULL = NULL` هو `NULL`، لذا `WHERE x = NULL` لا يطابق أبدًا. استخدم `IS NULL` أو `IS NOT DISTINCT FROM`.
- ‏`!=` و`<>` متكافئان؛ ‏`<>` هو المعياري.

## 15) السلاسل والتعبيرات المنتظمة والبحث النصي الكامل

| المهمة | PostgreSQL | MySQL 8 | SQLite |
|---|---|---|---|
| الطول | `length(s)`، `char_length(s)` | `CHAR_LENGTH(s)` | `length(s)` |
| بايتات | `octet_length(s)` | `LENGTH(s)` | `length(CAST(s AS BLOB))` |
| حالة | `lower`، `upper`، `initcap` | `LOWER`، `UPPER` | `lower`، `upper` |
| تقليم | `trim`، `ltrim`، `rtrim`، `btrim` | `TRIM`، `LTRIM`، `RTRIM` | `trim`، `ltrim`، `rtrim` |
| جزئي | `substring(s from 2 for 3)`، `substr` | `SUBSTRING(s,2,3)` | `substr(s,2,3)` |
| موضع | `position('x' in s)`، `strpos` | `LOCATE('x', s)`، `INSTR` | `instr(s,'x')` |
| استبدال | `replace(s, 'a', 'b')` | `REPLACE` | `replace` |
| حشو | `lpad`، `rpad` | `LPAD`، `RPAD` | `printf('%5s', s)` |
| إلحاق | `s1 || s2`، `concat`، `concat_ws` | `CONCAT`، `CONCAT_WS` | `s1 || s2` |
| تقسيم | `split_part(s, ',', 1)`، `string_to_array` | `SUBSTRING_INDEX` | لا مدمج |
| ضمّ | `array_to_string(arr, ',')` | `GROUP_CONCAT` | `group_concat` |
| تكرار/عكس | `repeat`، `reverse` | `REPEAT`، `REVERSE` | ‏`replace(hex(zeroblob(n)), '00', 'x')` |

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
- ‏`format()` مع `%I` (معرّف) و`%L` (حرفي) هي الطريقة الآمنة لبناء SQL ديناميكي داخل الدوال.
- سلاسل PostgreSQL UTF-8 عندما ترميز القاعدة UTF-8؛ ‏`length` يعدّ أحرفًا، ‏`octet_length` يعدّ بايتات.
- مقارنات `char(n)` تتجاهل المسافات الختامية؛ ‏`varchar`/`text` لا.
- ‏MySQL collations غير حساسة للحالة افتراضيًا (`utf8mb4_0900_ai_ci`)؛ PostgreSQL حسّاس إلا مع `citext` أو `lower()`.

### التعبيرات المنتظمة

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
- ‏PostgreSQL يستخدم regex ‏POSIX ARE؛ ‏`~` مطابقة، ‏`~*` غير حسّاس، ‏`!~`/`!~*` نفي.
- ‏`SIMILAR TO` معياري SQL وأضعف من POSIX؛ فضّل `~`.
- ‏MySQL: ‏`REGEXP` و`REGEXP_REPLACE` و`REGEXP_SUBSTR` و`REGEXP_INSTR` (8.0)؛ ‏`RLIKE` مرادف.
- ‏SQLite: لا regex افتراضيًا؛ CLI قد يعرض `REGEXP` بدالة مستخدم، و`GLOB` يعالج أحرف بدل بسيطة.

### البحث النصي الكامل (PostgreSQL)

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
- ‏`websearch_to_tsquery` يقبل مدخلًا بأسلوب Google ‏(`"phrase"`، ‏`-word`، ‏`or`)؛ ‏`plainto_tsquery` يجمع AND؛ ‏`to_tsquery` يستخدم بناء `& | ! <->`.
- ‏`ts_headline('english', body, q)` يعيد مقتطفات مميزة.
- طيّ اللهجات: `CREATE EXTENSION unaccent;` ثم `to_tsvector('english', unaccent(body))`.
- ‏`LIKE '%x%'` ضبابي قد يستخدم فهارس `pg_trgm` ‏GIN/GiST.
- ‏MySQL: فهارس `FULLTEXT` مع `MATCH ... AGAINST` ‏(InnoDB، 5.6+)؛ ‏SQLite: جداول افتراضية `FTS5`.

## 16) التاريخ والوقت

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

| التعبير | النتيجة |
|---|---|
| `timestamptz AT TIME ZONE 'zone'` | ‏`timestamp` بتلك المنطقة |
| `timestamp AT TIME ZONE 'zone'` | ‏`timestamptz` بتفسير المدخل |
| `extract(epoch from ts)` | ثوانٍ منذ 1970، ‏`numeric` |
| `date_trunc('hour', ts)` | بتر لوحدة |
| `date_bin('15 minutes', ts, origin)` | دلاء ثابتة العرض (PG 14+) |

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
- خزّن اللحظات كـ `timestamptz`؛ اضبط `TimeZone` الجلسة/القاعدة على `UTC` وحوّل عند الحواف.
- ‏`timestamp` (دون منطقة) قيمة ساعة حائط — استخدمه للأحداث المحلية المستقبلية أو عندما تُخزّن المنطقة منفصلة.
- ‏`BETWEEN` على الطوابع الزمنية يشمل النهاية عند 00:00:00 من اليوم التالي صدفة فقط؛ استخدم `>= start AND < end`.
- ‏MySQL: ‏`NOW()` و`CURDATE()` و`DATE_ADD(d, INTERVAL 1 DAY)` و`TIMESTAMPDIFF(DAY, a, b)` و`DATE_FORMAT(d, '%Y-%m')` و`STR_TO_DATE` و`LAST_DAY` و`UNIX_TIMESTAMP`/`FROM_UNIXTIME`؛ لا نوع بيانات فاصل.
- ‏SQLite: ‏`date('now')` و`datetime('now','+1 day')` و`strftime('%Y-%m', ts)` و`julianday(ts)` و`unixepoch(ts)`؛ معدّلات `'utc'` و`'localtime'` و`'start of month'`.

## 17) الرياضيات والعشوائية وUUID والتجزئة

| المهمة | PostgreSQL | MySQL 8 | SQLite |
|---|---|---|---|
| مطلق / إشارة | `abs(x)`، `sign(x)` | `ABS`، `SIGN` | `abs` |
| تقريب | `ceil`، `floor`، `round(x, n)`، `trunc` | `CEIL`، `FLOOR`، `ROUND`، `TRUNCATE` | `round` |
| قوى / جذور | `power`، `sqrt`، `cbrt`، `exp`، `ln`، `log` | `POW`، `SQRT`، `EXP`، `LN`، `LOG` | `pow`، `sqrt`، `exp`، `ln`، `log` |
| مثلثي | `sin`، `cos`، `tan`، `pi()`، `degrees` | `SIN`، `COS`، `TAN`، `PI` | `sin`، `cos`، `tan`، `pi` |
| عشوائي | `random()`، `setseed(x)` | `RAND()` | `random()` |
| UUID | `gen_random_uuid()` (PG 13+) | `UUID()` | `hex(randomblob(16))` (جانب التطبيق أفضل) |
| تجزئة | `md5(text)`، `sha256(bytea)` (PG 14+) | `MD5`، `SHA2` | لا مدمج (جانب تطبيق) |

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
- ‏`md5()` للمجاميع الاختبارية، لا كلمات المرور. لكلمات المرور استخدم `pgcrypto`:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
SELECT crypt('secret', gen_salt('bf', 12));                 -- store this
SELECT crypt('secret', stored_hash) = stored_hash;          -- verify
```
- ‏`gen_random_uuid()` مدمج منذ PG 13؛ ‏`uuid_generate_v4()` يحتاج إضافة `uuid-ossp`.
- ‏PostgreSQL 18 يضيف `uuidv7()` (مرتّب زمنيًا، صديق للفهارس).
- التجزئة داخل القاعدة تعرّض النص الصريح في السجلات/`pg_stat_activity`؛ جزّئ في التطبيق عند الإمكان.
- البيئة: `SHOW`/`current_setting('app.env', true)`، ‏`set_config('app.user_id', '42', true)`؛ ‏`current_database()` و`current_user` و`version()` و`inet_server_addr()`.
- رموز خروج psql: ‏`0` نجاح، ‏`1` خطأ قاتل (ملف سيئ، ذاكرة منتهية)، ‏`2` فشل اتصال، ‏`3` خطأ سكربت عند `ON_ERROR_STOP=1`.

## 18) التعبيرات الشرطية ومعالجة NULL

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

| الدالة | السلوك |
|---|---|
| `CASE WHEN cond THEN x ELSE y END` | أول فرع صحيح يفوز؛ لا فرع ← NULL |
| `COALESCE(a, b, c)` | أول غير NULL |
| `NULLIF(a, b)` | NULL إذا `a = b`، وإلا `a` |
| `GREATEST` / `LEAST` | ‏PostgreSQL يتجاهل NULLs؛ ‏MySQL يعيد NULL إذا أي وسيط NULL |
| `IS DISTINCT FROM` | عدم مساواة آمنة لـ NULL ‏(`a <> b` يعامل NULLs قابلة للمقارنة) |

- ‏`IF(cond, a, b)` في MySQL؛ ‏`iif(cond, a, b)` في SQLite؛ استخدم `CASE` للقابلية للنقل.
- ‏`WHERE NOT (x = 1)` لا يطابق `x IS NULL`؛ اكتب `WHERE x IS DISTINCT FROM 1` إذا يجب عدّ NULLs.
- قيود `CHECK` تمرّ على NULL — أضف `NOT NULL` إذا العمود إلزامي.
- ‏`NULLIF` حيلة معيارية لتجنب القسمة على صفر: ‏`total / NULLIF(qty, 0)`.

## 19) ‏JSON/JSONB والمصفوفات

### عوامل JSON ‏(PostgreSQL)

| العامل | يعيد |
|---|---|
| `data -> 'key'` / `data -> 0` | عنصر `jsonb` |
| `data ->> 'key'` / `data ->> 0` | عنصر `text` |
| `data #> '{a,b}'` | ‏`jsonb` عند مسار |
| `data #>> '{a,b}'` | ‏`text` عند مسار |
| `data @> '{"type":"login"}'` | احتواء (قابل للفهرسة بـ GIN) |
| `data <@ other` | محتوي داخل |
| `data ? 'key'` | مفتاح/عنصر موجود |
| `data ?| array['a','b']` | أي مفتاح موجود |
| `data ?& array['a','b']` | كل المفاتيح موجودة |
| `data - 'key'`، `data #- '{a,b}'` | حذف مفتاح/مسار |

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
- ‏`json` يحتفظ بالنص الأصلي (مفاتيح مكررة، مسافات)؛ ‏`jsonb` محلّلة، بلا تكرار، بلا ترتيب مفاتيح وقابلة للفهرسة. فضّل `jsonb`.
- فهرس GIN للاحتواء: `CREATE INDEX idx_events_data ON events USING gin (data jsonb_path_ops);`
- الاشتراك منذ PG 14: ‏`data['user']['id']`، و`UPDATE t SET data['x'] = '1'`.
- ‏MySQL: ‏`JSON_EXTRACT(data, '$.name')` و`data->>'$.name'` و`JSON_SET` و`JSON_TABLE` (8.0)، عمود مولّد + فهرس للحقول الساخنة.
- ‏SQLite: ‏`json_extract(data, '$.name')` و`data ->> '$.name'` و`json_each` و`json_group_array` و`json_valid`؛ JSON مخزّن كـ `TEXT`.

### المصفوفات (PostgreSQL)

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
- المصفوفات 1-أساسية؛ ‏`a[0]` هو NULL؛ المصفوفات متعددة الأبعاد يجب أن تكون مستطيلة.
- ‏`ANY(array)` تستبدل `IN (list)` وتعمل مع المعاملات.
- فهرس GIN يدعم `@>` و`<@` و`&&`: ‏`CREATE INDEX ... USING gin (tags);`
- عوّد القيم المتكررة إلى جدول فرعي عندما تحتاج ربطًا أو قيودًا أو فهارس لكل عنصر.
- ‏MySQL/SQLite لا نوع مصفوفة — استخدم JSON أو جدول فرعي.

## 20) المتغيرات والمعاملات وإعدادات الجلسة

SQL لا متغيرات عامة في جمل عادية. الخيارات:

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
- نائبات المشغّلات: ‏psycopg ‏`%s`، ‏asyncpg ‏`$1`، ‏node-postgres ‏`$1`، ‏JDBC ‏`?`، ‏PDO ‏`?`/`:name`، ‏SQLite ‏`?`/`:name`.
- النائبات تربط قيمًا فقط — أبدًا معرّفات أو أسماء جداول أو اتجاهات `ORDER BY`. اسمح قوائم بيضاء لتلك.
- متغيرات مستخدم MySQL: ‏`SET @x := 1; SELECT @x;` (نطاق جلسة، غير محمول).
- ‏SQLite: لا متغيرات؛ اربط المعاملات عبر API أو استخدم CTE ثوابت.
- التسلسلات: `nextval('users_id_seq')` و`currval` و`setval`؛ أعمدة الهوية تديرها تلقائيًا.
- ‏`SET LOCAL` يرتد عند `COMMIT`/`ROLLBACK`؛ ‏`SET` عادي يدوم للجلسة.

## 21) التحكم بالتدفق والدوال والإجراءات

SQL العادي لا `IF`/حلقات. استخدم `CASE` للتعبيرات ولغة إجرائية للمنطق.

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

| البند | المعنى |
|---|---|
| `LANGUAGE sql` / `plpgsql` / `c` | لغة التنفيذ |
| `IMMUTABLE` | نفس الوسائط ← نفس النتيجة، لا وصول لقاعدة؛ قابل للاستخدام في فهارس |
| `STABLE` | ثابت داخل جملة؛ آمن في استعلامات قراءة فقط |
| `VOLATILE` | قد يتغيّر لكل استدعاء (افتراضي) |
| `STRICT` | يعيد NULL إذا أي وسيط NULL |
| `SECURITY DEFINER` | يعمل بامتيازات المالك — اضبط دائمًا `search_path` |
| `PARALLEL SAFE` / `RESTRICTED` / `UNSAFE` | أهلية الاستعلام المتوازي |
| `RETURNS TABLE (...)` | دالة معيدة لمجموعة بأعمدة مسماة |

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
- الدوال يمكن تحميلها زائدًا بأنواع وسائط؛ الحل بأنواع دقيقة/قابلة للإسناد.
- تحكم PL/pgSQL: ‏`IF/ELSIF/ELSE` و`LOOP ... EXIT WHEN ... END LOOP` و`WHILE` و`FOR i IN 1..10 LOOP` و`FOR rec IN SELECT ... LOOP` و`FOREACH x IN ARRAY arr LOOP` و`CONTINUE`.
- ‏`RETURN QUERY SELECT ...` يبثّ صفوفًا من دالة `SETOF`/`RETURNS TABLE`.
- الإجراءات (PG 11+) تُستدعى بـ `CALL`، لا تعيد شيئًا، وقد `COMMIT`/`ROLLBACK` عندما ليست داخل كتلة معاملة صريحة:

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
- ‏MySQL: ‏`DELIMITER $$ CREATE PROCEDURE ... BEGIN ... END $$ DELIMITER ;` و`CALL p()` و`DECLARE ... HANDLER`.
- ‏SQLite لا إجراءات أو دوال مخزّنة؛ سجّلها من لغة المضيف.

## 22) المخططات و‏search_path والإضافات

```sql
CREATE SCHEMA app;
CREATE SCHEMA audit AUTHORIZATION auditor;
SET search_path TO app, public;
SELECT current_schema();
```
- ‏`search_path` هو ترتيب حلّ الأسماء غير المؤهلة؛ ضع `pg_catalog` ضمنيًا أولًا، وابقِ `public` أخيرًا.
- أمنيًا: لا تضع مخططًا قابلًا للكتابة قبل `pg_temp`/`public` في مسار دالة `SECURITY DEFINER`؛ فضّل `SET search_path = app, pg_temp`.
- ‏PostgreSQL 15+ يجعل `public` مملوكًا لـ `pg_database_owner` ويسحب `CREATE` من `PUBLIC` افتراضيًا.
- ‏MySQL لا مخططات منفصلة عن قواعد البيانات: ‏`USE appdb;` و`appdb.users`؛ ‏SQLite يستخدم `main` و`temp` وقواعد مرفقة.

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
SELECT * FROM pg_available_extensions ORDER BY name;
ALTER EXTENSION pgcrypto UPDATE;
DROP EXTENSION IF EXISTS pg_trgm;
```

| الإضافة | الغرض |
|---|---|
| `pgcrypto` | ‏`crypt()` و`gen_salt()` و`digest()` و`hmac()` |
| `pg_trgm` | تشابه ثلاثي، ‏`LIKE '%x%'` سريع |
| `unaccent` | بحث غير حسّاس للّهجات |
| `citext` | نص غير حسّاس للحالة |
| `hstore` | مخزن مفتاح/قيمة |
| `btree_gist` | فئات عوامل GiST لأنواع عددية (مطلوبة لـ EXCLUDE) |
| `uuid-ossp` | مولّدات UUID قديمة |
| `postgres_fdw` / `dblink` | استعلام قواعد PostgreSQL أخرى |
| `pg_stat_statements` | إحصاءات استعلامات (يحتاج `shared_preload_libraries`) |
| `postgis` | أنواع ودوال مكانية |

```sql
-- foreign data wrapper
CREATE EXTENSION postgres_fdw;
CREATE SERVER remote FOREIGN DATA WRAPPER postgres_fdw
  OPTIONS (host 'db2', dbname 'app', port '5432');
CREATE USER MAPPING FOR app SERVER remote OPTIONS (user 'app', password 'secret');
IMPORT FOREIGN SCHEMA public FROM SERVER remote INTO public;
```

## 23) الأنواع المركّبة والنطاقات وتعدد الأشكال

```sql
CREATE TYPE address AS (street text, city text, zip text);

CREATE TABLE customers (
  id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  addr address
);

SELECT (addr).city FROM customers;
SELECT * FROM customers WHERE (addr).city = 'Rabat';
```
- الأقواس مطلوبة حول العمود عند الوصول لحقل مركّب.
- اسم الجدول أيضًا نوع صف: دالة تقبل `users` وتعید `SETOF users`.
- النطاقات تضيف قيودًا/قابلية إعادة استخدام:

```sql
CREATE DOMAIN email AS text
  CHECK (VALUE ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$');

CREATE DOMAIN positive_int AS integer CHECK (VALUE > 0);
```
- العدادات مرتّبة بإعلانها؛ إضافة قيمة رخيصة، إزالة قيمة تحتاج إعادة كتابة نوع.
- أنواع زائفة متعددة الأشكال: `anyelement` و`anyarray` و`anynonarray` و`anyenum` و`anycompatible*` (منذ PG 14):

```sql
CREATE FUNCTION array_head(anyarray) RETURNS anyelement
LANGUAGE sql IMMUTABLE AS $$ SELECT $1[1] $$;
```
- لا جنريكيات ولا فئات في SQL؛ الأنواع المركّبة + النطاقات + الدوال المتعددة الأشكال أقرب الأدوات.
- وراثة الجداول (`CREATE TABLE child () INHERITS (parent)`) موجودة لكنها قديمة: الفهارس والفريد وقيود FK لا تُورّث. فضّل التقسيم التصريحي.
- ‏MySQL: لا أنواع مركّبة/نطاق؛ ‏`ENUM`/`SET` ضمني. ‏SQLite: لا؛ استخدم `CHECK`.

## 24) معالجة الأخطاء

| ‏SQLSTATE | الاسم | سبب نموذجي |
|---|---|---|
| `23505` | `unique_violation` | مفتاح مكرر |
| `23503` | `foreign_key_violation` | صف والد مفقود/محظور |
| `23502` | `not_null_violation` | NULL في عمود NOT NULL |
| `23514` | `check_violation` | فشل مسند CHECK/EXCLUDE |
| `22P02` | `invalid_text_representation` | تحويل سيئ (`'abc'::int`) |
| `22012` | `division_by_zero` | ‏`/ 0` |
| `40001` | `serialization_failure` | تعارض تسلسل — أعد المحاولة |
| `40P01` | `deadlock_detected` | دورة أقفال — أعد المحاولة |
| `42P01` | `undefined_table` | جدول/اسم مستعار مفقود |
| `42703` | `undefined_column` | عمود مفقود |
| `57014` | `query_canceled` | مهلة جملة / إلغاء |
| `42501` | `insufficient_privilege` | ‏GRANT مفقود |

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
- ‏`GET STACKED DIAGNOSTICS msg = MESSAGE_TEXT, code = RETURNED_SQLSTATE;` يفحص الخطأ الملتقط.
- ‏`RAISE EXCEPTION 'msg %', val USING ERRCODE = 'P0001';` يرفع خطأ مخصصًا؛ ‏`RAISE NOTICE` يسجّل فقط.
- ‏`ASSERT condition, 'message';` متاح في PL/pgSQL (مفعّل افتراضيًا).
- حلقة إعادة محاولة التطبيق: أعد `40001` و`40P01` بتراجع مضطرب؛ لا تعد محاولة انتهاكات القيود أبدًا.
- ‏MySQL: ‏`DECLARE CONTINUE HANDLER FOR SQLEXCEPTION ...`، ‏`SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = '...'`.
- ‏SQLite: ‏`RAISE(ABORT, 'msg')` داخل المشغلات فقط؛ وإلا عالِج الأخطاء في لغة المضيف.

## 25) التخزين وMVCC والمعاملات

- ACID: الذرية (الكل أو لا شيء)، الاتساق (القيود)، العزل (لقطات متزامنة)، الديمومة (WAL + fsync).
- ‏PostgreSQL يخزّن الصفوف في صفحات 8 KB؛ القيم الكبيرة تُضغط/تُخزّن خارجيًا في جداول TOAST.
- كل نسخة صف تحمل `xmin` (معاملة المنشئ) و`xmax` (معاملة الحاذف). ‏`UPDATE` يكتب نسخة جديدة؛ القديمة تبقى حتى vacuum.
- الصفوف الميتة تنفخ الجداول والفهارس؛ ‏`VACUUM` يعلّم المساحة قابلة لإعادة الاستخدام، ‏`VACUUM FULL` يعيد كتابة الجدول ويقفله.
- المعاملات طويلة الأمد تحجب أفق xmin، فلا vacuum ينظّف صفوفًا ميتة أحدث — راقب `pg_stat_activity` و`pg_stat_database`.
- WAL: التغييرات تُكتب للسجل قبل صفحات البيانات؛ ‏`synchronous_commit = on` يضمن الديمومة، ‏`off` يخاطر بفقدان commits حديثة عند الانهيار.
- نقاط التفتيش تفرغ الصفحات القذرة؛ ‏`max_wal_size` و`checkpoint_timeout` يتحكمان بالتردد وذروات الكتابة.

### مستويات العزل

| المستوى | قراءة قذرة | قراءة غير قابلة للتكرار | قراءة شبحية | ملاحظات |
|---|---|---|---|---|
| Read uncommitted | مسموحة (معياريًا) | مسموحة | مسموحة | PostgreSQL يعامله كـ Read Committed |
| Read committed | لا | نعم | نعم | افتراضي PostgreSQL؛ لقطة جديدة لكل جملة |
| Repeatable read | لا | لا | لا (PG) | لقطة واحدة لكل معاملة؛ تعارضات الكتابة تجهض |
| Serializable | لا | لا | لا | SSI؛ يجهض بـ `40001` عند كشف دورة |

- افتراضي MySQL ‏`REPEATABLE READ`؛ ‏InnoDB يستخدم أقفال next-key للقراءات المغلقة ولقطة متسقة للقراءات العادية.
- ‏SQLite يسلسل الكتّاب؛ وضع WAL يسمح بقارئين متزامنين مع كاتب واحد.
- التحديثات المفقودة وانحرافات الكتابة تمنعها كاملًا إلا `SERIALIZABLE` (أو أقفال صريحة/فحوص نسخ).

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
- Autocommit: ‏PostgreSQL/MySQL ‏commit لكل جملة إلا إذا معاملة مفتوحة؛ ‏SQLite يبدأ واحدة ضمنيًا لكل جملة.
- ‏`BEGIN ... COMMIT` في سكربت يجب أن يكون متكررًا وقصيرًا؛ لا تنتظر مدخل مستخدم داخل معاملة أبدًا.
- ‏`SET TRANSACTION ... DEFERRABLE` (متسلسل قراءة فقط) مفيد للتقارير الطويلة — ينتظر لقطة آمنة بدل الإجهاض.

## 26) الأقفال والجمود وأنماط التزامن

| وضع قفل | يُكتسب بـ | يحجب |
|---|---|---|
| `ACCESS SHARE` | `SELECT` | `ACCESS EXCLUSIVE` فقط |
| `ROW SHARE` | ‏`SELECT FOR UPDATE/SHARE` | ‏`EXCLUSIVE`، `ACCESS EXCLUSIVE` |
| `ROW EXCLUSIVE` | ‏`INSERT`/`UPDATE`/`DELETE` | ‏`SHARE`، `SHARE ROW EXCLUSIVE`، `EXCLUSIVE`، `ACCESS EXCLUSIVE` |
| `SHARE UPDATE EXCLUSIVE` | ‏`VACUUM`، ‏`CREATE INDEX CONCURRENTLY` | نفسه، ‏`SHARE`، ‏`EXCLUSIVE`، ‏`ACCESS EXCLUSIVE` |
| `SHARE` | ‏`CREATE INDEX` (غير متزامن) | ‏`ROW EXCLUSIVE` وما أعلى |
| `EXCLUSIVE` | نادر | كل شيء إلا `ACCESS SHARE` |
| `ACCESS EXCLUSIVE` | ‏`ALTER TABLE`، ‏`DROP`، ‏`TRUNCATE` | كل شيء |

```sql
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;          -- strongest row lock
SELECT * FROM accounts WHERE id = 1 FOR NO KEY UPDATE;   -- does not block FK checks
SELECT * FROM accounts WHERE id = 1 FOR SHARE;           -- shared read lock
SELECT * FROM accounts WHERE id = 1 FOR KEY SHARE;
COMMIT;
```
- ‏`FOR UPDATE` يقفل صفوفًا قائمة؛ لا يمنع إدراج صفوف جديدة (استخدم `SERIALIZABLE` أو أقفال استشارية لذلك).
- ‏`NOWAIT` يفشل فورًا بدل الانتظار؛ ‏`SKIP LOCKED` يتجاهل صفوفًا مقفلة — أساس قوائم المهام المدعومة بقاعدة:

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
- الأقفال الاستشارية يعرّفها التطبيق: ‏`pg_advisory_lock(bigint)` و`pg_try_advisory_lock` و`pg_advisory_xact_lock` (يُحرّر عند commit). استخدمها لمهام مفردة، لا لبيانات صفوف.
- الجمود يحدث عندما تقفل معاملتان نفس الصفوف بترتيبين مختلفين. منعه بقفل ترتيب موحد، معاملات قصيرة، وإعادة محاولة `40P01`.
- مراقبة الحجب:

```sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by,
       wait_event_type, wait_event, left(query, 80) AS query
FROM pg_stat_activity
WHERE cardinality(pg_blocking_pids(pid)) > 0;
```
- إلغاء مقابل إنهاء: ‏`pg_cancel_backend(pid)` يوقف الاستعلام، ‏`pg_terminate_backend(pid)` يغلق الاتصال.
- التزامن المتفائل يتجنب الأقفال لتدفقات كثيفة القراءة:

```sql
UPDATE documents
SET body = $1, version = version + 1
WHERE id = $2 AND version = $3;   -- 0 rows updated => conflict, reload and retry
```
- ‏MySQL: ‏`SELECT ... FOR UPDATE` و`SKIP LOCKED` (8.0+) و`GET_LOCK(name, timeout)`؛ ‏SQLite: كاتب واحد، استخدم `BEGIN IMMEDIATE` و`PRAGMA busy_timeout`.

## 27) العروض والعروض المادية والمشغلات والقواعد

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
- العروض البسيطة (جدول واحد، لا تجميعات/distinct/limit) قابلة للتحديث تلقائيًا؛ المعقدة تحتاج مشغلات `INSTEAD OF`.
- العروض تخزّن الاستعلام، لا البيانات؛ يوسّعها/يدمجها المخطّط.
- ‏`security_invoker` يمنع عرضًا من تجاوز RLS/أذونات المستدعي.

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
- العروض المادية لقطات؛ جدوِل التحديثات (cron، ‏`pg_cron`) وراقب القدم.
- ‏`REFRESH ... CONCURRENTLY` أبطأ ويحتاج فهرسًا فريدًا؛ قد يعمل داخل كتلة معاملة في إصدارات حديثة فقط — أبقِه مستقلًا.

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
- مشغلات `BEFORE` صفية تعدّل `NEW`؛ ‏`AFTER` صفية ترى الصف النهائي وتستعلم جداول أخرى.
- ‏`FOR EACH STATEMENT` تُطلق مرة لكل جملة؛ جداول انتقال (`REFERENCING NEW TABLE AS new_rows`) متاحة لمشغلات `AFTER` فقط (PG 10+).
- ‏`WHEN` تتجنب الإطلاق على تحديثات لا-عملية.
- دوال المشغلات تعيد `TRIGGER`؛ نفس الدالة تخدم مشغلات متعددة عبر `TG_TABLE_NAME` و`TG_OP` و`TG_WHEN`.
- عطّل للتحميل بالجملة: ‏`ALTER TABLE t DISABLE TRIGGER ALL;` (يحتاج مالكًا؛ يعطّل أيضًا مشغلات FK — احذر).
- مشغلات الأحداث تُطلق على DDL: ‏`CREATE EVENT TRIGGER ... ON ddl_command_end EXECUTE FUNCTION ...`.
- القواعد (`CREATE RULE ... DO INSTEAD`) أقدم من المشغلات وغالبًا قديمة؛ استخدم مشغلات لمنطق الصف، وعروض لإعادة التوجيه.

## 28) الإدخال/الإخراج وCOPY والملفات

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

| الخيار | القيم |
|---|---|
| `FORMAT` | ‏`text` (افتراضي)، `csv`، `binary` |
| `HEADER` | ‏`true` / `false` / `MATCH` |
| `DELIMITER` | حرف واحد، افتراضي tab |
| `NULL` | سلسلة تمثل NULL، افتراضي `\N` |
| `QUOTE` / `ESCAPE` | حرف اقتباس CSV |
| `ENCODING` | ترميز ملف، مثل `'UTF8'` |
| `ON_ERROR` | ‏`stop` (افتراضي) أو `ignore` |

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
- ‏`pg_dump` يأخذ لقطة متسقة دون حجب كتابات؛ ‏`pg_dumpall` يضيف أدوار/tablespaces.
- استعد إلى قاعدة جديدة، ثم تحقق من عدّادات الصفوف والقيود؛ نسخة احتياطية غير مختبرة حتى تُستعاد.
- ‏MySQL: ‏`LOAD DATA INFILE '/tmp/u.csv' INTO TABLE users FIELDS TERMINATED BY ',' IGNORE 1 LINES;` و`SELECT ... INTO OUTFILE` و`mysqldump --single-transaction app > app.sql` و`mysql app < app.sql`.
- ‏SQLite: ‏`.import --csv users.csv users` و`.dump` و`.read` و`VACUUM INTO 'backup.db'` (منذ 3.27).
- الكائنات الكبيرة (`lo_import`، `lo_export`) قديمة؛ فضّل `bytea` لملفات تحت ~1 GB.

## 29) الشبكات والتجميع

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

| ‏`sslmode` | السلوك |
|---|---|
| `disable` | لا TLS |
| `prefer` | TLS إذا متاح (افتراضي) |
| `require` | TLS مطلوب، دون تحقق شهادة |
| `verify-ca` | تحقق CA |
| `verify-full` | تحقق CA + اسم مضيف (استخدم هذا) |

```bash
pg_isready -h db.internal -p 5432
psql "host=db.internal dbname=app user=app sslmode=verify-full sslrootcert=/etc/ssl/ca.crt"
```
- تغييرات `pg_hba.conf` تحتاج `SELECT pg_reload_conf();`؛ ‏`listen_addresses`/`port` تحتاج إعادة تشغيل.
- ‏SCRAM-SHA-256 طريقة كلمة المرور الافتراضية منذ PG 14؛ ‏`trust` يعني لا مصادقة — لا تعرّضه أبدًا.
- التجميع: ‏PgBouncer بوضع `transaction` (الأكفأ)، وضع `session` (يلزم لحالة جلسة/أقفال استشارية)، وضع `statement` (لا معاملات متعددة الجمل). ‏`pgpool-II` يضيف موازنة حمل/تجاوز فشل.
- مجمّعات تطبيقات: HikariCP و`pool_size`/`max_overflow` في SQLAlchemy و`create_pool` في asyncpg و`Pool` في node-postgres.
- مهلات: ‏`connect_timeout` ‏(libpq)، ‏`statement_timeout`، ‏`idle_in_transaction_session_timeout`، ‏`lock_timeout`، نبضات TCP keepalive.
- ‏MySQL: ‏`bind-address` و`require_secure_transport=ON` و`wait_timeout` و`max_connections`؛ ‏SQLite ملف محلي، لا خدمة شبكة.

## 30) الاختبار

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
- اختبارات وحدة/تكامل: شغّل قاعدة مؤقتة (Testcontainers، docker compose)، نفّذ كل الهجرات من صفر، ازرع fixtures، شغّل الحزمة، احذفها.
- لا تسخر قاعدة البيانات أبدًا لسلوك قيود/معاملات — اختبر ضد المحرك الحقيقي.
- ‏Fixtures: مصانع (factory_boy، FactoryBot)، ملفات بذر SQL، أو `COPY` من CSV.
- ‏SQLite داخل الذاكرة ملائم لكنه يختلف (أنواع، دوال، أقفال)؛ لا تدعه يخفي أخطاء خاصة بـ PostgreSQL.
- اختبر الهجرات صعودًا ومن تفريغ مستعاد بشكل الإنتاج.
- أكّد على السلوك والقيود، لا خطط `EXPLAIN` (الخطط تتغيّر بالإحصاءات).
- ‏CI: خدمة قاعدة حاوية، فحص صحة (`pg_isready`)، هجرات، اختبارات، مصنوعات.

## 31) الهجرات وORMs

- الهجرات سكربتات مرتبة غير قابلة للتعديل للأمام فقط مسجلة في جدول تاريخ (`flyway_schema_history`، `alembic_version`، `schema_migrations`).
- لا تحرّر أبدًا هجرة نُفّذت في الإنتاج؛ أضف جديدة.
- أدوات: Flyway ‏(`V1__init.sql`، ‏`R__views.sql`) وLiquibase ‏(XML/YAML/SQL) وAlembic وهجرات Django وRails ActiveRecord وPrisma Migrate وgolang-migrate وSqitch وAtlas.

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
- ‏`ADD COLUMN ... DEFAULT <constant>` وصف-بيانات فقط منذ PG 11؛ افتراضي متطاير يعيد كتابة الجدول.
- ‏`CREATE INDEX CONCURRENTLY` يتجنب حجب الكتابات لكن لا يعمل داخل معاملة وقد يترك فهرسًا `INVALID` — احذف وأعد.
- ‏`ALTER TABLE ... ADD CONSTRAINT ... NOT VALID` + `VALIDATE CONSTRAINT` يتجنب قفل `ACCESS EXCLUSIVE` طويل.
- املأ بدفعات بنطاقات id وcommits بين الدفعات؛ ‏`UPDATE` ضخم واحد ينفخ الجدول ويحمل أقفالًا.
- إعادة تسمية عمود تكسر كودًا منشورًا؛ أضف العمود الجديد، اكتب مزدوجًا، املأ، ثم أزل القديم.
- تحقق أقفال الهجرة: ‏`SET lock_timeout = '3s';` لي DDL يفشل سريعًا بدل التحشيد خلف استعلام طويل.
- ‏ORMs: ‏SQLAlchemy وDjango ORM وActiveRecord وPrisma وTypeORM وSequelize وHibernate وGORM وEcto.
- راقب فخاخ ORM: استعلامات N+1، تحميل كسول بعد تسلسل، فهارس مفقودة على أعمدة FK، ترطيب `SELECT *`، وهجرات تسقط افتراضيات بصمت.
- تحميل حريص: ‏`selectinload`/`joinedload` في SQLAlchemy، ‏`select_related`/`prefetch_related` في Django، ‏`includes` في Rails، ‏`include` في Prisma.
- استخدم SQL خام للتقارير والعمليات بالجملة؛ ‏ORMs أضعف في الدوال النافذة وCTEs وupserts.

## 32) التصحيح والتنميط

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

| الحقل | المعنى |
|---|---|
| `cost=start..total` | وحدات مخطّط اعتباطية (قراءات الصفحات تهيمن) |
| `rows=` (تقدير) | تقدير المخطّط من إحصاءات |
| `actual time=first..last` | مللي ثانية لكل حلقة |
| `rows=` (فعلي) | صفوف حقيقية؛ قارن بالتقدير |
| `loops=` | تنفيذات العقدة؛ اضرب الوقت في loops |
| `Buffers: shared hit/read` | ضربات ذاكرة مقابل قراءات قرص |

| العقدة | المعنى |
|---|---|
| `Seq Scan` | مسح جدول كامل — جيد لجداول صغيرة، مشبوه لاستعلامات انتقائية كبيرة |
| `Index Scan` | بحث فهرس + جلب heap |
| `Index Only Scan` | كل الأعمدة في الفهرس؛ جلبات heap تعتمد على visibility map |
| `Bitmap Heap/Index Scan` | مسحات انتقائية متوسطة، دفعات ولوج صفحات |
| `Nested Loop` | جيد لمجموعات خارجية صغيرة؛ سيئ عندما `loops` ضخمة |
| `Hash Join` / `Merge Join` | ربط كبير؛ hash يحتاج `work_mem` |
| `Sort` | ‏`external merge` على قرص يعني `work_mem` صغيرة جدًا |
| `Memoize` | يخزّن نتائج معاملاتية متكررة (PG 14+) |
| `Gather` / `Gather Merge` | عمّال متوازون |

- أعلام حمراء: فعلي مقابل مقدّر صفوف يختلف >10× (شغّل `ANALYZE`، ارفع `default_statistics_target`، أضف إحصاءات ممتدة)، nested loop بحلقات عالية، جلبات heap على مسح فهرس-فقط (vacuum)، فرز خارجي.
- ‏`auto_explain` يسجّل خطط استعلامات بطيئة؛ ‏`pg_stat_statements` يجمع وقت/استدعاءات/صفوف لكل استعلام معياري:

```sql
SELECT calls, round(total_exec_time::numeric, 2) AS ms,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       rows, left(query, 100) AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```
- فعّله بـ `shared_preload_libraries = 'pg_stat_statements'` + إعادة تشغيل، ثم `CREATE EXTENSION pg_stat_statements;`.
- تصحيح جلسة: ‏`\timing` و`\watch 2` و`\x` و`\d+ table` و`SELECT * FROM pg_locks;` و`pg_blocking_pids(pid)`.
- تسجيل استعلامات بطيئة: ‏`log_min_duration_statement = '500ms'` و`log_lock_waits = on` و`log_temp_files = 0`.
- ‏MySQL: ‏`EXPLAIN` و`EXPLAIN ANALYZE` (منذ 8.0.18) و`SHOW PROCESSLIST` و`performance_schema` وسجل استعلامات بطيئة.
- ‏SQLite: ‏`EXPLAIN QUERY PLAN` و`.timer on` و`PRAGMA optimize;` و`ANALYZE;`.

## 33) الفهارس

| النوع | الأفضل لـ | العوامل |
|---|---|---|
| B-tree (افتراضي) | مساواة، مدى، فرز، بادئة ‏`LIKE 'abc%'` | `= < <= > >= BETWEEN IN` |
| Hash | مساواة فقط، قيم كبيرة | `=` |
| GIN | مصفوفات، JSONB، ‏`tsvector`، ثلاثيات | `@> <@ && ? @@` |
| GiST | هندسة، مدى، قيود استثناء، أقرب جار | `&& @> <@ <->` |
| SP-GiST | بنى غير متوازنة، بادئات نص | يعتمد على opclass |
| BRIN | جداول ضخمة إلحاقية فقط بارتباط فيزيائي | مدى على أعمدة مرتبة |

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
- ترتيب فهرس مركّب: أعمدة مساواة أولًا، ثم أعمدة مدى/فرز؛ بادئة يسارية فقط قابلة للبحث.
- فهرس جزئي: ‏`WHERE` يجب أن يطابق مسند الاستعلام ليستخدمه المخطّط.
- فهرس تعبير: الاستعلام يجب أن يستخدم نفس التعبير (`lower(email)`، لا `email`).
- ‏`INCLUDE` يضيف أعمدة حمولة لمسحات فهرس-فقط؛ لا يؤثر على ترتيب أو فرادة.
- مسحات فهرس-فقط تعتمد على visibility map — أبقِ autovacuum صحيًا.
- ‏`CREATE INDEX CONCURRENTLY` لا يعمل في معاملة، أبطأ، وقد يترك فهرسًا غير صالح (`indisvalid = false`).
- كل فهرس يكلّف كتابات وقرص وذاكرة؛ احذف غير المستخدم بعد فحص `pg_stat_user_indexes.idx_scan`:

```sql
SELECT relname, indexrelname, idx_scan,
       pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```
- ‏`REINDEX INDEX CONCURRENTLY idx;` يعيد بناء دون حجب كتابات (منذ PG 12)؛ ‏`REINDEX TABLE` لكل الفهارس.
- فهارس مكررة/زائدة (نفس الأعمدة، أو بادئة أخرى) تهدر كتابات — دقّقها.
- ‏MySQL: ‏B-tree فقط (زائد `FULLTEXT`/`SPATIAL`)؛ فهارس وظيفية منذ 8.0.13؛ لا جزئي/`INCLUDE`/`CONCURRENTLY`.
- ‏SQLite: ‏B-tree؛ فهارس جزئية وتعبيرية مدعومة؛ لا `INCLUDE`، لا بناء متزامن.

## 34) أداء الاستعلامات وترقيم الصفحات

- قِس أولًا: ‏`EXPLAIN (ANALYZE, BUFFERS)` ببيانات حجم إنتاج؛ خطط على 100 صف لا تثبت شيئًا.
- اجعل المسندات قابلة للبحث sargable — لا دوال أو تحويلات على عمود مفهرس:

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
- قلّل الصفوف مبكرًا: صفِّ في `WHERE`، جمّع قبل الربط عند الإمكان، حدّد الأعمدة اللازمة فقط.
- ‏`EXISTS` يتفوق على `IN (subquery)` في semi-joins وهو آمن لـ NULL؛ ‏`NOT EXISTS` يتفوق على `NOT IN`.
- قوائم `IN` كبيرة: استخدم `= ANY(array)` بمعامل، أو ربط `VALUES` / جدول مؤقت.
- ترتيب الربط مهمة المخطّط؛ ساعده بإحصاءات دقيقة (`ANALYZE`)، ‏`default_statistics_target` أعلى على أعمدة منحرفة، وإحصاءات ممتدة:

```sql
CREATE STATISTICS st_city_country (dependencies, ndistinct)
ON city, country FROM users;
ANALYZE users;
```
- ‏`work_mem` لكل عقدة sort/hash لكل اتصال؛ رفعها عالميًا مع 200 اتصال قد ينفد RAM. اضبطها لكل جلسة للتقارير.
- تجسيد CTE قد يكون حاجزًا؛ استخدم `NOT MATERIALIZED` عندما CTE رخيصة ويجب دمجها.
- تحميل بالجملة: ‏`INSERT` متعدد الصفوف أو `COPY`، أسقط/عطّل فهارس ومشغلات لتحميلات ضخمة، ثم أعد وأجرِ `ANALYZE`.
- ‏Commit بدفعات للكتابات الكبيرة؛ معاملة واحدة لملايين الصفوف تصنع نفخًا وأقفالًا طويلة.

### ترقيم بمفتاح keyset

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
- ترقيم keyset مستقر بزمن يتناسب مع حجم الصفحة؛ ‏`OFFSET` يمسح ويتجاهل كل الصفوف السابقة.
- مفتاح الفرز يجب أن يكون فريدًا (أضف `id`) ومدعومًا بفهرس يطابق الترتيب.
- ‏`count(*)` دقيق مكلف على جداول كبيرة؛ استخدم تقديرًا (`reltuples`) أو احذف المجموع.
- N+1: استعلام لكل صف من التطبيق. اكشف في سجلات استعلامات/`pg_stat_statements`؛ أصلِح بربط، دفعات `IN`، تحميل حريص.
- خزّن تجميعات ساخنة في عروض مادية أو تطبيق؛ أبطل عن قصد.
- تقليم الأقسام يحتاج مسندات على مفتاح القسم؛ أقسام كثيرة جدًا تبطئ التخطيط.
- كلفة الاتصال مهمة: جمّع الاتصالات، تجنب إعادة الاتصال لكل طلب.

## 35) الأمان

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

| الامتياز | ينطبق على |
|---|---|
| `SELECT`، `INSERT`، `UPDATE`، `DELETE`، `TRUNCATE`، `REFERENCES`، `TRIGGER` | جداول |
| `USAGE`، `SELECT` | تسلسلات |
| `USAGE`، `CREATE` | مخططات |
| `EXECUTE` | دوال/إجراءات |
| `CONNECT`، `CREATE`، `TEMP` | قواعد بيانات |
| `USAGE` | أنواع/نطاقات |

- أقل امتياز: دور تطبيق يحصل DML فقط؛ هجرات تعمل كدور مالك منفصل؛ تقارير تحصل دور قراءة فقط.
- ‏`SET ROLE` يبدّل داخل جلسة؛ ‏`RESET ROLE` يعيد. ‏`INHERIT` (افتراضي) يستخدم امتيازات ممنوحة تلقائيًا.
- المستخدم الفائق يتجاوز كل شيء؛ لا تدع التطبيق يتصل كـ `postgres` أبدًا.

### أمان مستوى الصف RLS

```sql
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY orders_owner ON orders
  FOR ALL
  TO app_user
  USING (user_id = current_setting('app.user_id', true)::bigint)
  WITH CHECK (user_id = current_setting('app.user_id', true)::bigint);

ALTER TABLE orders FORCE ROW LEVEL SECURITY;   -- also applies to the table owner
```
- سياسات منفصلة لكل أمر: ‏`FOR SELECT USING (...)` و`FOR INSERT WITH CHECK (...)` و`FOR UPDATE USING (...) WITH CHECK (...)` و`FOR DELETE USING (...)`.
- مالك الجدول يتجاوز RLS إلا مع `FORCE ROW LEVEL SECURITY`؛ أدوار بـ `BYPASSRLS` تتجاوز دائمًا.
- اضبط سياق مستأجر/مستخدم لكل معاملة (`SET LOCAL app.user_id = '42'`) وأعده عند إعادة اتصالات مجمّعة.
- مسندات RLS يجب أن تكون صديقة للفهارس؛ اختبر خططًا بدور غير فائق.

### حقن SQL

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
- القيم قابلة للمعاملات؛ المعرّفات لا. اسمح أسماء جداول/أعمدة بيضاء أو استخدم `quote_ident()`.
- SQL ديناميكي داخل PL/pgSQL: ‏`EXECUTE format('SELECT count(*) FROM %I WHERE %I = $1', tbl, col) USING val;`
- لا تبنِ ‏`ORDER BY` من مدخل خام أبدًا؛ اربط خيارات مستخدم بأسماء أعمدة ثابتة.
- هرّب `%` و`_` في أنماط `LIKE` من المستخدم (`ESCAPE '\'`) لتجنب حقن بادئات.
- مقاطع خام ORM ‏(`.raw()`، ‏`extra()`، ‏`whereRaw`) نقاط حقن أيضًا.
- أسرار: لا تلزم كلمات مرور في git أبدًا؛ استخدم `.pgpass` (وضع 0600)، مدير أسرار، أو مصادقة IAM/سحابة. ‏`PGPASSWORD` مرئي في قائمة العمليات.
- TLS: ‏`sslmode=verify-full` بـ CA مثبت؛ قيّد `pg_hba.conf` بالشبكة؛ عطّل `trust`.
- تدقيق: إضافة `pgaudit`، ‏`log_statement = 'ddl'` (أو `all` بإيجاز)، ‏`log_connections`، مشغلات تدقيق في جدول إلحاقي فقط.
- دوال `SECURITY DEFINER`: ‏`SET search_path = app, pg_temp`، ‏`REVOKE EXECUTE ... FROM PUBLIC`.
- ‏MySQL: ‏`CREATE USER` و`GRANT ... ON db.*` وأدوار (8.0)، لا RLS أصلي. ‏SQLite: لا مستخدمون/grants — احمِ الملف واستخدم تفويض مستوى تطبيق.

## 36) أساسيات الإدارة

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
- ‏`postgresql.auto.conf` يحمل قيم `ALTER SYSTEM`؛ ‏`postgresql.conf` ملف أساس؛ ‏`pg_hba.conf` يتحكم بالمصادقة.
- ‏`context` في `pg_settings` يقول إن التغيير يحتاج `reload` أو `superuser` أو إعادة إقلاع `postmaster` أو قابل للضبط `user`.
- ‏`shared_buffers` و`max_connections` و`wal_level` و`listen_addresses` تحتاج إعادة تشغيل.

### النسخ الاحتياطي والاستعادة

```bash
pg_dump -Fc -d app -f /backup/app-$(date +%F).dump
pg_restore -d app_new -Fc /backup/app-2026-12-14.dump
pg_dumpall --globals-only -f /backup/roles.sql
pg_basebackup -D /backup/base -Fp -Xs -P -R
```
- نسخ منطقية (`pg_dump`) محمولة عبر إصدارات؛ نسخ فيزيائية (`pg_basebackup`) تمكّن PITR مع أرشفة WAL.
- اختبر الاستعادات بجدول؛ تحقق عدّادات وقيود واستعلامات تطبيق.
- استعادة نقطة زمنية تحتاج `archive_mode = on` و`archive_command`/`archive_libpq` ونسخة أساسية.

### الصيانة

```sql
VACUUM (VERBOSE, ANALYZE) orders;
VACUUM FULL orders;                  -- rewrites the table, ACCESS EXCLUSIVE lock
ANALYZE orders;
REINDEX INDEX CONCURRENTLY idx_orders_user_created;
```
- ‏Autovacuum يعالج تنظيفًا روتينيًا؛ اضبط `autovacuum_vacuum_scale_factor` لكل جدول كبير (مثلًا 0.01) وراقب `n_dead_tup`.
- ‏`VACUUM FULL` و`CLUSTER` يعيدان كتابة جداول ويحجبان وصولًا؛ فضّل `pg_repack` لإزالة نفخ عبر الإنترنت.
- التفاف معرّف معاملة: راقب `age(datfrozenxid)` ولا تعطّل autovacuum أبدًا.

### مراقبة الاستعلامات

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
- ‏`pg_stat_statements` لكلفة استعلامات؛ ‏`pg_locks` + ‏`pg_blocking_pids()` للتنازع؛ ‏`pg_stat_progress_vacuum` لتقديم vacuum.
- ‏MySQL: ‏`SHOW STATUS` و`SHOW PROCESSLIST` و`performance_schema` و`mysqldump --single-transaction` و`mysqladmin status`.
- ‏SQLite: ‏`PRAGMA integrity_check;` و`PRAGMA journal_mode=WAL;` و`PRAGMA busy_timeout=5000;` و`VACUUM;`.
- ترقيات: إصدارات صغرى في مكانها؛ إصدارات كبرى عبر `pg_upgrade --link` أو نسخ منطقي. اقرأ ملاحظات إطلاق لتغيّرات كاسرة دائمًا.

## 37) الأسلوب والاصطلاحات

- كلمات مفتاحية بأحرف كبيرة، معرّفات snake_case صغيرة؛ بند واحد لكل سطر؛ بادئ ربط واستعلامات فرعية.
- اسرد الأعمدة صراحة دائمًا؛ ‏`SELECT *` ينكسر مع تغيّر مخطط ويهدر I/O.
- استخدم ‏`JOIN ... ON` صراحة؛ تجنب ‏`NATURAL JOIN` وربط فواصل ضمني.
- أهّل مخططات في هجرات ودوال `SECURITY DEFINER`؛ اضبط `search_path` عن قصد.
- فضّل `timestamptz` + UTC في تخزين؛ حوّل في تطبيق أو عرض.
- استخدم `numeric` للمال، مفاتيح هوية `bigint`، ‏`text` + `CHECK` بدل حدود `varchar(n)` عشوائية.
- اجعل أعمدة `NOT NULL` افتراضيًا؛ أضف `CHECK` لعدادات/حالات؛ أعلن FKs وفهرسها.
- سمِّ كل قيد وفهرس؛ قيود بلا اسم مؤلمة للهجرة لاحقًا.
- فضّل `EXISTS` على `IN (subquery)`؛ فضّل `count(*)` على `count(1)` (متطابقتان، لكن `*` اصطلاحية).
- اكتب هجرات متكررة (`IF NOT EXISTS`، DDL محروس)؛ ‏PostgreSQL يدعم DDL معاملاتي — استخدمه.
- علّق مخططات/جداول/أعمدة بـ `COMMENT ON TABLE/COLUMN ... IS '...';`.
- نسّق بـ pgFormatter أو sqlfluff أو sql-formatter؛ لنت هجرات في CI.
- أبقِ معاملات قصيرة؛ لا تحتفظ بواحدة مفتوحة عبر مكالمة شبكة أو تفاعل مستخدم.
- استخدم `RETURNING` بدل `SELECT` لاحق؛ استخدم `ON CONFLICT` بدل سباقات فحص-ثم-إدخال.
- اجمع عمليات؛ تجنب حلقات جمل صف-مفردة من تطبيق.

## 38) أخطاء شائعة

| الفخ | الإصلاح |
|---|---|
| `WHERE col = NULL` | `IS NULL` / `IS NOT DISTINCT FROM` |
| `NOT IN (subquery)` بـ NULLs | `NOT EXISTS` |
| `COUNT(col)` يفوّت NULLs | `COUNT(*)` لعدّ صفوف |
| أعمدة مفقودة في `GROUP BY` | جمّع بكل أعمدة غير مجمّعة |
| قسمة صحيحة `7/2 = 3` | حوّل لـ `numeric`: ‏`7::numeric / 2` |
| دالة/تحويل على عمود مفهرس | أعد كتابة كمدى أو أضف فهرس تعبير |
| `timestamp` مقابل `timestamptz` | خزّن `timestamptz`، اضبط `TimeZone` جلسة |
| `now()` داخل معاملة طويلة | استخدم `clock_timestamp()` عندما وقت حقيقي مهم |
| `LIMIT` دون `ORDER BY` | أضف ‏`ORDER BY` حتميًا |
| ترقيم `OFFSET` ينحرف | ترقيم keyset على `(sort_key, id)` |
| `BETWEEN` على طوابع زمنية | `>= start AND < next_day` |
| استعلامات N+1 | ربط، دفعات `IN`، تحميل حريص |
| فهرس FK مفقود | فهرس كل عمود FK |
| إفراط فهرسة | احذف فهارس غير مستخدمة؛ قِس كلفة كتابة |
| `SELECT *` في كود تطبيق | قائمة أعمدة صريحة |
| فجوات تسلسل | طبيعي؛ لا تفترض IDs متجاورة أبدًا |
| `ON CONFLICT` دون فهرس فريد | أضف قيد/فهرس فريد |
| `UPDATE ... FROM` بمطابقات مكررة | اجعل الربط فريدًا |
| DDL يحجب قراءات/كتابات | `lock_timeout`، ‏`CONCURRENTLY`، ‏`NOT VALID` |
| معاملات طويلة تنفخ جداول | ‏commit كثيرًا؛ راقب `pg_stat_activity` |
| جمود من ترتيب غير موحد | اقفل صفوفًا بترتيب ثابت، أعد `40P01` |
| SQL مبني بإلحاق سلاسل | معاملات مربوطة؛ اسمح معرّفات بيضاء |
| مفاجآت حشو `char(n)` | استخدم `text`/`varchar` |
| مساواة عائمة | قارن بتسامح أو استخدم `numeric` |
| افتراضات حالة/لهجة | ‏`lower()`/`citext`/`unaccent` صريح |
| ‏MySQL `||` هو OR | استخدم `CONCAT()` أو فعّل `PIPES_AS_CONCAT` |
| كتابة ديناميكية SQLite | جداول `STRICT` (منذ 3.37) أو `CHECK` |
| كلمة محجوزة غير مقتبسة | اقتبسها أو أعد تسميتها |

## 39) فروق اللهجات

| الميزة | PostgreSQL 16 | MySQL 8 | SQLite 3 |
|---|---|---|---|
| زيادة تلقائية | `GENERATED ... AS IDENTITY`، `serial` | `AUTO_INCREMENT` | `INTEGER PRIMARY KEY` (+ `AUTOINCREMENT`) |
| Upsert | `ON CONFLICT ... DO UPDATE` | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT ... DO UPDATE` (منذ 3.24) |
| `RETURNING` | نعم (DML) | لا (MariaDB نعم) | نعم (منذ 3.35) |
| `MERGE` | نعم (15+) | لا (يستخدم upsert) | لا |
| حد/إزاحة | `LIMIT n OFFSET m` | `LIMIT m, n` أو `LIMIT n OFFSET m` | `LIMIT n OFFSET m` |
| منطق | `boolean` أصلي | `TINYINT(1)` | 0/1، لا نوع |
| JSON | `json`، `jsonb` + عوامل/GIN | `JSON` + `JSON_TABLE` | دوال JSON على `TEXT` |
| إلحاق سلسلة | `||` | `CONCAT()` ‏(`||` = OR) | `||` |
| `ILIKE` | نعم | لا (ترتيب غير حسّاس) | لا ‏(`LIKE` غير حسّاس ASCII) |
| Regex | `~`، ‏`regexp_*` | `REGEXP`، ‏`REGEXP_*` | لا افتراضي |
| `FULL OUTER JOIN` | نعم | لا (حاكِ بـ `UNION`) | منذ 3.39 |
| `DISTINCT ON` | نعم | لا (نافذة/`GROUP BY`) | لا |
| دوال نافذة | نعم | منذ 8.0 | منذ 3.25 |
| CTE عودي | نعم | منذ 8.0 | منذ 3.8.3 |
| فهرس جزئي | نعم | لا | نعم |
| فهرس تعبير | نعم | فهرس وظيفي منذ 8.0.13 | نعم |
| تغطية `INCLUDE` | نعم | لا | لا |
| أنواع فهارس | B-tree، hash، GIN، GiST، SP-GiST، BRIN | B-tree، fulltext، spatial | B-tree |
| عرض مادي | نعم | لا | لا |
| إجراءات مخزّنة | `CREATE PROCEDURE` (منذ 11+) | `CREATE PROCEDURE` | لا |
| مشغلات | صف + جملة، جداول انتقال | صف فقط | صف + جملة |
| RLS | نعم | لا | لا |
| مخططات | نعم (`search_path`) | قاعدة = مخطط | `main`/`temp`/مرفقة |
| مصفوفات / عدّادات | أصلي | `JSON` / ‏`ENUM` ضمني | `JSON` / ‏`CHECK` |
| UUID | نوع `uuid` | `CHAR(36)`/`BINARY(16)` | `TEXT`/`BLOB` |
| `UPDATE ... FROM` | نعم | `UPDATE ... JOIN` | منذ 3.33 |
| `DELETE ... USING` | نعم | `DELETE ... JOIN` | لا |
| `generate_series` | نعم | لا (CTE عودي) | لا (CTE عودي) |
| `COPY` / تحميل بالجملة | `COPY`، ‏`\copy` | `LOAD DATA INFILE` | `.import` |
| DDL معاملاتي | نعم | لا (commit ضمني) | نعم |
| عزل افتراضي | Read Committed | Repeatable Read | Serializable |
| حساسية حالة | نص حسّاس | يعتمد على ترتيب | ‏`LIKE` غير حسّاس ASCII |

## 40) ملحق الأوامر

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

## 41) موارد رسمية

- وثائق PostgreSQL 16: <https://www.postgresql.org/docs/16/>
- وثائق PostgreSQL 17: <https://www.postgresql.org/docs/17/>
- مصدر PostgreSQL وملاحظات إطلاق: <https://www.postgresql.org/docs/release/>
- دليل مرجعي MySQL 8.0: <https://dev.mysql.com/doc/refman/8.0/en/>
- دليل مرجعي MySQL 8.4: <https://dev.mysql.com/doc/refman/8.4/en/>
- وثائق SQLite: <https://www.sqlite.org/docs.html>
- مرجع لغة SQLite: <https://www.sqlite.org/lang.html>
- نظرة عامة على معيار SQL ‏(ISO/IEC 9075:2023): <https://www.iso.org/standard/76583.html>
- وثائق pgTAP: <https://pgtap.org/documentation.html>
- وثائق PgBouncer: <https://www.pgbouncer.org/usage.html>

