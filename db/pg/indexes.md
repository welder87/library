# Эмпирические правила построения индексов

1. Один запрос — один индекс, но не наоборот. Q1 и Q2 требуют разных индексов,
   потому что фильтр по status меняет порядок колонок.
2. Порядок колонок: равенство → IN → диапазон → сортировка. Это правило работает
   в 90% случаев.
3. Частичный индекс — когда есть «горячее» подмножество (2%, 0.5%), и условие
   иммутабельное (не зависит от времени)
4. INCLUDE — когда нужен Index Only Scan, но колонки не являются ключевыми.
5. Функциональный + составной комбинируются: (lower(email), created_at DESC).
6. Аналитика (Q5) — не всегда индекс; иногда материализованное представление или
   партиционирование.

### Notes

#### Когда Index Only Scan не сработает

Если visibility map показывает, что страницы не all-visible (были UPDATE/DELETE
без VACUUM), PostgreSQL всё равно сходит в heap проверить видимость. Тогда Heap
Fetches > 0, и выигрыш от INCLUDE частично теряется. Регулярный VACUUM (или
autovacuum) поддерживает visibility map в порядке.

#### GIN — это «движок», а не готовое решение.

Для каждого типа данных нужен свой операторный класс:

- gin_trgm_ops для подстрок;
- jsonb_ops для JSON;
- tsvector_ops для полнотекстового поиска.

Без указания операторного класса GIN по тексту бесполезен для LIKE '%...%'.

## Examples

### Orders

```sql
CREATE TABLE orders (
    id          bigserial PRIMARY KEY,
    user_id     bigint NOT NULL,
    status      text NOT NULL,          -- 'pending', 'paid', 'shipped', 'cancelled', 'refunded'
    total       numeric(12,2) NOT NULL,
    created_at  timestamptz NOT NULL DEFAULT now(),
    updated_at  timestamptz NOT NULL DEFAULT now()
);
```

Распределение данных (примерно):

- `status = 'pending' — 2% строк
- `status = 'paid' — 15%
- `status = 'shipped' — 60%
- `status = 'cancelled' — 20%
- `status = 'refunded' — 3%

Всего строк: 50 млн. user_id — 500 тыс. уникальных пользователей, у активных
пользователей в среднем 100 заказов. created_at — равномерно за последние 3
года.

#### Список последних заказов

Пользователь открывает свой профиль - список последних заказов.

```sql
SELECT id, status, total, created_at
FROM orders
WHERE user_id = $1
ORDER BY created_at DESC
LIMIT 20;
```

Решение:

B-Tree

```sql
CREATE INDEX idx_orders_user_created
ON orders (user_id, created_at DESC);
```

Объяснение:

Тогда PostgreSQL:

- находит диапазон в индексе по user_id = $1;
- строки в этом диапазоне уже отсортированы по created_at DESC;
- делает Index Scan и берёт первые 20 строк без шага Sort.

Это особенно важно, если у пользователя не 100, а 10 000 заказов (у некоторых
«тяжёлых» пользователей). Тогда Sort 10 000 строк — уже заметная стоимость, а
составной индекс даёт LIMIT 20 почти мгновенно.

#### Заказы пользователя с фильтром по статусу, последние 20

```sql
SELECT id, total, created_at
FROM orders
WHERE user_id = $1
  AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

Решение:

B-Tree

```sql
CREATE INDEX idx_orders_user_status_created
ON orders (user_id, status, created_at DESC);
```

#### «Зависшие» заказы, созданные за последние сутки

Оператор поддержки ищет все «зависшие» заказы (pending), созданные за последние
сутки.

```sql
SELECT id, user_id, total, created_at
FROM orders
WHERE status = 'pending'
      AND created_at > now() - interval '1 day'
ORDER BY created_at;
```

Решение:

B-Tree

```sql
CREATE INDEX idx_orders_pending_created
ON orders (created_at)
WHERE status = 'pending';
```

Объяснение:

Тогда PostgreSQL:

- видит условие status = 'pending' в запросе;
- понимает, что частичный индекс применим;
- ищет в индексе по `created_at > now() - interval '1 day'` — диапазон, уже
  отсортированный;
- читает только нужные строки.

Размер индекса: ~1 млн строк вместо 50 млн. Это в 50 раз меньше, чем полный
индекс по (status, created_at).

#### Отчёт по крупным заказам: total > 100000, последние 50:

```sql
SELECT id, user_id, total, created_at
FROM orders
WHERE total > 100000
ORDER BY created_at DESC
LIMIT 50;
```

Решение:

B-Tree

```sql
CREATE INDEX idx_orders_large_total_created
ON orders(created_at)
INCLUDE (id, user_id, total)
WHERE total > 100000;
```

Объяснение:

- `total > 100000` — примерно 0.5% строк (250 тыс. из 50 млн). Частичный индекс
  содержит только их.
- `created_at DESC` — ключ индекса, поэтому `ORDER BY created_at DESC LIMIT 50`
  не требует Sort.
- INCLUDE (id, user_id, total) — все колонки, которые нужны в SELECT, есть в
  индексе. PostgreSQL может сделать Index Only Scan, не обращаясь к heap.
- Условие WHERE total > 100000 в индексе — иммутабельное (не зависит от
  времени), поэтому допустимо.

#### Аналитика: сумма по статусам за последний месяц

```sql
SELECT status, count(*), sum(total)
FROM orders
WHERE created_at >= date_trunc('month', now())
GROUP BY status;
```

Решение:

индекс не нужен.

Объяснение:

- Выбирается ~1.4 млн строк (месяц из 3 лет, ~2.8% таблицы).
- Нужны колонки `status, total, created_at` — все три. Индекс по `created_at`
  потребует `Heap Fetch` для 1.4 млн строк, что дороже `Seq Scan`.
- `GROUP BY status` требует агрегации — индекс не поможет.
- Даже покрывающий индекс `(created_at) INCLUDE (status, total)` был бы огромным
  (50 млн строк) ради одного отчёта в месяц — неоправданно.

Что делать вместо индекса: если отчёт критичен, рассмотреть материализованное
представление (обновляется раз в час) или партиционирование по `created_at`
(тогда сканируется только партиция текущего месяца).

### Users

```sql
CREATE TABLE users (
    id          bigserial PRIMARY KEY,
    email       text NOT NULL,
    phone       text,
    status      text NOT NULL,          -- 'active', 'blocked', 'deleted'
    created_at  timestamptz NOT NULL DEFAULT now()
);
```

users: 500 тыс. строк. status = 'active' — 95%, blocked — 4%, deleted — 1%.
Email уникален, но регистр может быть разным (Ivan@Example.com и
ivan@example.com — один и тот же пользователь).

#### Поиск пользователя по email без учёта регистра

```sql
SELECT id, email, status
FROM users
WHERE lower(email) = lower($1);
```

Решение:

```sql
CREATE UNIQUE INDEX idx_users_email_lower
ON users (lower(email));
```

Объяснение: PostgreSQL видит, что выражение в запросе совпадает с выражением
индекса, и использует его. Это классический паттерн для регистронезависимого
поиска.

#### Список активных пользователей с пагинацией

```sql
SELECT id, email, created_at
FROM users
WHERE status = 'active'
ORDER BY created_at DESC
LIMIT 50 OFFSET 10000;
```

status = 'active' (95%) индекс по status бесполезен — PostgreSQL выберет Seq
Scan. Нужна курсорная (keyset) пагинация

Первая страница

```sql
SELECT id, email, created_at
FROM users
WHERE status = 'active'
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

Следующие страницы

```sql
SELECT id, email, created_at
FROM users
WHERE status = 'active'
      AND (created_at, id) < ($1, $2)
      -- курсор: (created_at, id) последней строки
ORDER BY created_at DESC, id DESC
LIMIT 50;
```

```sql
CREATE INDEX idx_users_status_created_id
ON users (status, created_at DESC, id DESC);
```

Почему нужен id в ключе - `created_at` не уникален — у нескольких пользователей
может быть одинаковое время. Без tie-breaker'а возможны дубли на границе страниц
и пропуски строк. Пара `(created_at, id)` уникальна. Сравнение кортежей
`(a, b) < (x, y)` — стандартный SQL-синтаксис, Postgres его поддерживает и умеет
по нему идти по индексу.

#### Поиск заказов по пользователю и статусу

```sql
SELECT id, total, created_at
FROM orders
WHERE user_id = $1
      AND status IN ('paid', 'shipped')
ORDER BY created_at DESC
LIMIT 20;
```

#### Поиск «проблемных» заказов для мониторинга

```sql
SELECT id, user_id, status, total, created_at
FROM orders
WHERE status IN ('pending', 'cancelled')
  AND created_at < now() - interval '7 days'
ORDER BY created_at
LIMIT 100;
```

```sql
CREATE INDEX idx_users_status_created_id
ON users (user_id, status, created_at DESC);
```

Составной индекс лучший вариант

Порядок:

- равенство (user_id),
- затем IN (status, который работает как несколько равенств),
- затем сортировка (created_at).

PostgreSQL сможет найти ветку `(user_id, status='paid')` и
`(user_id, status='shipped')`, прочитать их в порядке `created_at DESC` и
вернуть 20 строк без сортировки.

Идея с частичным индексом рабочая, но хрупкая (зависит от точного списка в
`IN`). Составной `(user_id, status, created_at DESC)` надёжнее и эффективнее для
`ORDER BY ... LIMIT`.

#### Поиск по телефону с неполным совпадением

##### pg_trgm + GIN

```sql
SELECT id, email
FROM users
WHERE phone LIKE '%7916%';
```

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX idx_users_phone_trgm
ON users USING gin (phone gin_trgm_ops);
```

Нюансы:

- Индекс большой и обновляется тяжелее, чем B-tree.
- Для очень коротких шаблонов (меньше ~3 символов, напр. '%79%') триграммы
  неэффективны — planner может уйти в Seq Scan.
- pg_trgm по умолчанию требует standard_conforming_strings и работает с текстом;
  для телефонов — ок.

##### pg_trgm + GiST (альтернатива)

```sql
CREATE INDEX idx_users_phone_trgm_gist
ON users USING gist (phone gist_trgm_ops);
```

##### Полнотекстовый поиск (если нужен поиск по словам/цифрам)

Если телефон — это последовательность цифр и вы ищете цифровую подстроку, можно
сделать tsvector с simple-конфигом и to_tsquery. Но для подстроки внутри числа
это обычно неудобно — триграммы проще.

##### Нормализация + поиск по префиксу (если природа запроса позволяет)

Телефон `+7 (916) 123-45-67` -> хранить нормализованно `79161234567` и искать
`LIKE '7916%'` (якорь слева). Тога обычный B-tree:

```sql
CREATE INDEX ON users (phone_normalized);
```

Но это меняет семантику запроса — подходит, только если бизнес-логика допускает
поиск по префиксу.

##### btree_gin / составной индекс

```sql
CREATE INDEX idx_users_status_phone_trgm
ON users USING gin (status, phone gin_trgm_ops);
```
