# Типы JOIN в SQL и когда их применять

![join types](pictures/join_types1.webp)

- `INNER JOIN` - пересечение множеств (только совпавшие строки).
- `LEFT JOIN` - все слева + совпавшие справа (несовпавшие → NULL).
- `RIGHT JOIN` - симметричен LEFT, лучше переворачивать под LEFT.
- `FULL OUTER JOIN` - все слева и справа (где нет пары → NULL).
- `CROSS JOIN` — декартово произведение (каждая со всеми).
- `SELF JOIN` - таблица соединяется сама с собой.
- `SEMI / ANTI JOIN` - “есть/нет соответствия” (через EXISTS / NOT EXISTS).
- `LATERAL / APPLY` - зависимая подзапросная таблица на строку слева.

## INNER JOIN

Строго есть пара.

Оплаченные заказы с данными клиента.

```sql
SELECT o.id, c.name
FROM orders o
    JOIN customers c
        ON c.id = o.customer_id
WHERE o.status = 'paid';
```

Когда отсутствие пары - повод исключить строку.

## LEFT JOIN

Все слева, даже без пары.

Список клиентов и количество их заказов (включая с нулём).

```sql
SELECT c.id,
       c.name,
       COALESCE(COUNT(o.id), 0) AS orders_cnt
FROM customers c
    LEFT JOIN orders o
        ON o.customer_id = c.id
GROUP BY c.id, c.name;
```

По умолчанию для «обогащения» справочниками и опциональных связей.

`LEFT JOIN` + фильтр в `WHERE` в итоге превращается в `INNER`.

Если нужно оставить «без пары», перенести условие в ON:

- неверно:

````sql
SELECT ...
FROM c
    LEFT JOIN o
        ON o.customer_id = c.id
WHERE o.status = 'paid'
```;

- верно:

```sql

SELECT ...
FROM c
    LEFT JOIN o
        ON o.customer_id = c.id AND o.status = 'paid';
````

## RIGHT JOIN

Все справа, даже без пары.

Стоит заменять на LEFT, поменяв стороны.

Было: `SELECT ... FROM A RIGHT JOIN B ON ...`

Стало: `SELECT ... FROM B LEFT JOIN A ON ...`

## FULL OUTER JOIN

Объединить всё.

Свод по всем клиентам и всем заказам, даже если без пары.

```sql
SELECT COALESCE(c.id, o.customer_id) AS customer_key,
       c.name,
       o.id AS order_id
FROM customers c
    FULL JOIN orders o
        ON o.customer_id = c.id;
```

Редко нужен в отчётах/сверках. Поддержка зависит от СУБД.

## CROSS JOIN

Все возможные комбинации.

Собрать сетку метрик по всем регионам и кварталам.

```sql
SELECT r.region, q.quarter
FROM regions r
    CROSS JOIN quarters q;
```

## SELF JOIN

Сравнить строки внутри таблицы.

Найти менеджера и его подчинённого.

```sql
SELECT e.name AS employee,
       m.name AS manager
FROM employees e
    LEFT JOIN employees m
        ON m.id = e.manager_id;
```

## SEMI JOIN (EXISTS)

Фильтрация по факту наличия

Клиенты, у кого были заказы за 30 дней.

```sql
SELECT c.*
FROM customers c WHERE EXISTS (
    SELECT 1
    FROM orders o
    WHERE o.customer_id = c.id
          AND o.created_at >= CURRENT_DATE - INTERVAL '30 day'
);
```

Не размножает строки, часто быстрее, чем JOIN + DISTINCT.

## ANTI JOIN (NOT EXISTS)

Кто без соответствий.

Товары, которые ни разу не покупали в этом году.

```sql
SELECT p.* FROM products p
WHERE NOT EXISTS (
    SELECT 1
    FROM order_items oi
        JOIN orders o
            ON o.id = oi.order_id
    WHERE oi.product_id = p.id
          AND o.created_at >= date_trunc('year', CURRENT_DATE)
);
```

Избегать `NOT IN` с `NULL` - может дать пустой результат.

## LATERAL / APPLY

Топ-N на строку. Последний заказ на клиента.

- PostgreSQL: LATERAL;
- SQL Server: APPLY.

```sql
SELECT c.id, c.name, o_last.id AS last_order_id
FROM customers c
LEFT JOIN LATERAL (
    SELECT o.id
    FROM orders o
    WHERE o.customer_id = c.id
    ORDER BY o.created_at DESC
    LIMIT 1
) o_last ON true;
```

## Подводные камни

- Дубликаты из «один-ко-многим». Перед `JOIN` делать агрегацию в подзапросе/CTE.
- Индексы на ключах соединений (`FK` и соответствующие `PK`/`UK`) - обязательно.
- Сопоставимость типов/колляций (объект, который задаёт правила сортировки и
  сопоставления символов). Функции на ключе (`LOWER(col)`) ломают `sargability`
  (это способ доказать, что поисковые предикаты могут использоваться для поиска
  по ключам индекса) - лучше нормализовать данные заранее.
- `EXISTS` чаще лучше, чем `JOIN` + `DISTINCT` для фильтрации.
- Проверять план. `EXPLAIN (ANALYZE, BUFFERS)` и сравнение альтернатив.

## Ускорение JOIN в больших таблицах

1. Индексы по ключам соединения. Без индекса - каждый `JOIN` превращается в
   полный перебор.

```sql
CREATE INDEX idx_user_id ON orders(user_id);
```

2. Ограничение объём данных до `JOIN`.

```sql
SELECT *
FROM orders o
    JOIN users u
        ON o.user_id = u.id WHERE u.country = 'DE';
```

Но эффективнее

```sql
WITH german_users AS (
    SELECT id
    FROM users
    WHERE country = 'DE'
)
SELECT *
FROM orders o
    JOIN german_users g
        ON o.user_id = g.id;
```

3. Учитывай тип `JOIN`. `INNER JOIN` обычно быстрее `OUTER JOIN`, особенно при
   наличии `NOT NULL`. Иногда `EXISTS` работает быстрее, чем `LEFT JOIN`.

4. Стоит следить за типами данных JOIN по полям с разными типами - неэффективный
   cast + тормоза (например, int и varchar).

5. Проверять план. `EXPLAIN ANALYZE`.
