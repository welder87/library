# Тяжёлые запросы в PostgreSQL, которые тормозят базу.

Если база под нагрузкой, и “что-то всё стало медленно”, первым делом проверить:

```sql
SELECT pid, now() - query_start AS duration, query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC
LIMIT 5;
```

Этот запрос показывает топ-5 самых долгих активных запросов.Особое внимание на
`query_start` - именно он поможет понять, что зависло и тормозит остальных.

А если нужно посмотреть историю медленных запросов за последние часы/дни - стоит
подключить `pg_stat_statements`:

```sql
SELECT calls, total_time, mean_time, query
FROM pg_stat_statements
ORDER BY total_time DESC
LIMIT 10;
```

Тут видно, какие запросы в сумме "съели" больше всего времени. И это гораздо
честнее, чем смотреть только на mean_time или calls по отдельности.

Стоит подключить `pg_stat_statements` на проде и делать такой анализ хотя бы раз
в неделю. Это поможет находить проблемные места в приложении до того, как
начнётся "пожар".

Если без всяких внешних тулов и дополнительных логов и только pg_stat_activity:
открыть сессию в psql от суперпользователя и запустить:

```sql
SELECT pid,
       state,
       wait_event_type,
       wait_event,
       query,
       now() - query_start AS duration
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY duration DESC;
```

Что это даёт:

- все активные (и зависшие) запросы.
- сколько времени они уже выполняются (duration).
- на чём конкретно «висят»: CPU, IO, Lock, Client и т.д. (wait_event_type +
  `wait_event).

Этот запрос покажет, кто кого блокирует, и с каким запросом.

```sql
SELECT blocked_locks.pid AS blocked_pid,
       blocking_locks.pid AS blocking_pid,
       blocked_activity.query AS blocked_query,
       blocking_activity.query AS blocking_query
FROM pg_locks blocked_locks
    JOIN pg_locks blocking_locks
        ON blocked_locks.locktype = blocking_locks.locktype
           AND blocked_locks.database IS NOT DISTINCT FROM blocking_locks.database
           AND blocked_locks.relation IS NOT DISTINCT FROM blocking_locks.relation
           AND blocked_locks.page IS NOT DISTINCT FROM blocking_locks.page
           AND blocked_locks.tuple IS NOT DISTINCT FROM blocking_locks.tuple
           AND blocked_locks.transactionid IS NOT DISTINCT FROM blocking_locks.transactionid
           AND blocked_locks.classid IS NOT DISTINCT FROM blocking_locks.classid
           AND blocked_locks.objid IS NOT DISTINCT FROM blocking_locks.objid
           AND blocked_locks.objsubid IS NOT DISTINCT FROM blocking_locks.objsubid
           AND blocked_locks.pid != blocking_locks.pid
    JOIN pg_stat_activity blocked_activity
        ON blocked_activity.pid = blocked_locks.pid
    JOIN pg_stat_activity blocking_activity
        ON blocking_activity.pid = blocking_locks.pid WHERE NOT blocked_locks.granted;
```
