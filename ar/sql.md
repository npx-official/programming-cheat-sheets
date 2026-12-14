# SQL — Cheat Sheet

> SQL قياسي (PostgreSQL 16 / MySQL 8). الفروق مذكورة عند الحاجة.

## 1) الاستعلام الأساسي

```sql
SELECT id, name, email
FROM users
WHERE active = TRUE
  AND created_at >= DATE '2026-01-01'
ORDER BY name ASC
LIMIT 10 OFFSET 0;
```

```sql
SELECT DISTINCT country FROM users;
SELECT COUNT(*) FROM users;
SELECT AVG(age), MIN(age), MAX(age) FROM users;
```

| جملة | الترتيب المنطقي |
|---|---|
| `SELECT` | 5 |
| `FROM` | 1 |
| `WHERE` | 2 |
| `GROUP BY` | 3 |
| `HAVING` | 4 |
| `ORDER BY` | 6 |
| `LIMIT` | 7 |

## 2) التصفية

```sql
WHERE age BETWEEN 18 AND 30
WHERE country IN ('MA', 'FR')
WHERE email LIKE '%@example.com'
WHERE name ILIKE 'night%'          -- PostgreSQL (غير حساس)
WHERE deleted_at IS NULL
WHERE id <> 0
WHERE score > 10 OR role = 'admin'
```

> `NULL` لا يساوي أي شيء: استخدم `IS NULL` / `IS NOT NULL`.

## 3) الربط (JOIN)

```sql
SELECT u.name, o.total
FROM users u
JOIN orders o ON o.user_id = u.id;

LEFT JOIN orders o ON o.user_id = u.id     -- كل المستخدمين
RIGHT JOIN ...
FULL OUTER JOIN ...
CROSS JOIN ...
```

```sql
-- المستخدمون بلا طلبات
SELECT u.*
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

## 4) التجميع

```sql
SELECT country, COUNT(*) AS users
FROM users
GROUP BY country
HAVING COUNT(*) > 100
ORDER BY users DESC;
```

```sql
SELECT
  COUNT(*) FILTER (WHERE active) AS active_users,   -- PostgreSQL
  SUM(CASE WHEN active THEN 1 ELSE 0 END) AS active_users2
FROM users;
```

## 5) استعلامات فرعية وCTE

```sql
SELECT name
FROM users
WHERE id IN (SELECT user_id FROM orders WHERE total > 100);

-- CTE
WITH big_orders AS (
  SELECT user_id, SUM(total) AS spent
  FROM orders
  GROUP BY user_id
)
SELECT u.name, b.spent
FROM users u
JOIN big_orders b ON b.user_id = u.id;
```

```sql
-- CTE متكررة (PostgreSQL)
WITH RECURSIVE tree AS (
  SELECT id, parent_id, 0 AS depth FROM nodes WHERE parent_id IS NULL
  UNION ALL
  SELECT n.id, n.parent_id, t.depth + 1
  FROM nodes n JOIN tree t ON n.parent_id = t.id
)
SELECT * FROM tree;
```

## 6) الدوال النافذة (Window)

```sql
SELECT
  name,
  country,
  ROW_NUMBER() OVER (PARTITION BY country ORDER BY created_at) AS rn,
  SUM(total) OVER (PARTITION BY user_id) AS user_total,
  LAG(total) OVER (ORDER BY created_at) AS prev_total,
  RANK() OVER (ORDER BY score DESC) AS rank
FROM users;
```

```sql
-- أعلى 3 لكل بلد
SELECT * FROM (
  SELECT u.*, ROW_NUMBER() OVER (PARTITION BY country ORDER BY score DESC) AS rn
  FROM users u
) t
WHERE rn <= 3;
```

## 7) التعديل (DML)

```sql
INSERT INTO users (name, email)
VALUES ('night', 'night@example.com')
RETURNING id;                       -- PostgreSQL

INSERT INTO users (name) VALUES ('a'), ('b');

UPDATE users
SET active = FALSE, updated_at = NOW()
WHERE last_login < NOW() - INTERVAL '90 days';

DELETE FROM sessions WHERE expires_at < NOW();
```

> لا تنفّذ `UPDATE`/`DELETE` بلا `WHERE` — اختبر أولاً بـ`SELECT`.

## 8) التعريف (DDL)

```sql
CREATE TABLE users (
  id          BIGSERIAL PRIMARY KEY,
  email       TEXT NOT NULL UNIQUE,
  name        TEXT NOT NULL,
  active      BOOLEAN NOT NULL DEFAULT TRUE,
  score       INT CHECK (score >= 0),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users (email);
CREATE UNIQUE INDEX idx_users_email_lower ON users (LOWER(email));

ALTER TABLE users ADD COLUMN phone TEXT;
ALTER TABLE users DROP COLUMN phone;
ALTER TABLE users RENAME COLUMN name TO full_name;

DROP TABLE IF EXISTS sessions;
TRUNCATE TABLE logs;
```

### المفاتيح

```sql
CREATE TABLE orders (
  id       BIGSERIAL PRIMARY KEY,
  user_id  BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  total    NUMERIC(12,2) NOT NULL
);
```

## 9) المعاملات

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
-- أو ROLLBACK;
```

```sql
BEGIN;
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;   -- قفل الصف
```

## 10) وجهات النظر

```sql
CREATE VIEW active_users AS
SELECT id, name FROM users WHERE active;

CREATE MATERIALIZED VIEW stats AS
SELECT country, COUNT(*) FROM users GROUP BY country;
REFRESH MATERIALIZED VIEW stats;
```

## 11) JSON (PostgreSQL)

```sql
SELECT data->>'name' FROM events;
SELECT data->'tags'->0 FROM events;
SELECT * FROM events WHERE data @> '{"type":"login"}';
```

## 12) الأمان

```sql
-- مستخدم قراءة فقط
CREATE ROLE reader LOGIN PASSWORD 'change-me';
GRANT CONNECT ON DATABASE app TO reader;
GRANT USAGE ON SCHEMA public TO reader;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO reader;
```

### منع الحقن

```python
cur.execute("SELECT * FROM users WHERE id = %s", (user_id,))   # psycopg
```

```php
$stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$id]);
```

> لا تجمع نصوص الاستعلام أبداً. Prepared statements فقط.

## 13) أداء

```sql
EXPLAIN ANALYZE SELECT ...;
```

- فهرس على أعمدة `WHERE`/`JOIN`/`ORDER BY`.
- `SELECT *` مكلف في الشبكة.
- `EXISTS` غالباً أفضل من `IN` لقوائم كبيرة.
- تجنّب الدوال على العمود المفهرس: `WHERE LOWER(email) = ...` يحتاج فهرس تعبيري.
- `LIMIT` بلا `ORDER BY` غير حتمي.

## 14) أخطاء شائعة

| الخطأ | الحل |
|---|---|
| `WHERE col = NULL` | `IS NULL` |
| `GROUP BY` ناقص | أضف كل الأعمدة غير المجمّعة |
| مقارنة نص برقم | تحويل صريح `CAST` |
| `DELETE` بلا شرط | اختبر بـ`SELECT` أولاً |
| `OFFSET` كبير | keyset pagination |
| `COUNT(col)` يهمل NULL | `COUNT(*)` |
| فروق المنطقة الزمنية | `TIMESTAMPTZ` |
| SQL injection | معاملات/Prepared |
