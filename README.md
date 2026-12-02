# Мини-магазин — практикум «Высоконагруженное приложение»

Готовый проект по всем лабораторным 0–8. История git повторяет ход практикума:
после каждой лабораторной — коммит и тег `lab-N`.

```
git log --oneline          # история коммитов (нужна при сдаче)
git checkout lab-2         # посмотреть/запустить состояние после Лаб 2
git checkout main          # вернуться к итоговой версии (Лаб 8)
git diff lab-2 lab-3       # что изменилось в Лаб 3
```

## Где «Сделайте сами»

| Лаб | Что сделано | Файл |
|---|---|---|
| 1 | `GET /orders/{order_id}` с 404 «Заказ не найден» | `app/main.py` |
| 2 | воркеры `app2`, `app3` | `docker-compose.yml` |
| 3 | кэш в `list_products` и `top_products` | `app/main.py` |
| 4 | узлы `redis-2 … redis-6` (172.30.0.12–16) | `docker-compose.yml` |
| 5 | идемпотентный `UPDATE … WHERE id = $1 AND status = 'pending'` | `app/consumer.py` |
| 6 (1) | `pg-replica2` со своим томом `pg-replica2-data` | `docker-compose.yml` |
| 6 (2) | search / list / top читают с реплик (`db.read`) | `app/main.py` |
| 7 (1) | consumer через PgBouncer, `statement_cache_size=0` | `docker-compose.yml`, `app/consumer.py` |
| 7 (2) | индекс `products (category_id, price DESC)` | `db/sql/indexes.sql` |
| 8 (1) | витрина магазина | `edge/static/index.html`, `edge/static/style.css` |
| 8 (2) | дашборд Grafana из 6 панелей + 7-я «Ошибки 5xx» | `monitoring/grafana/provisioning/dashboards/shop.json` |

Дашборд подключается в Grafana автоматически («Мини-магазин»). Если преподаватель
хочет видеть, что вы собрали его руками, — соберите по таблице из Лаб 8, запросы те же.

## Запуск итоговой версии (Windows, PowerShell)

Папка проекта — без пробелов и кириллицы, например `C:\projects\shop`.

```
docker compose up -d --build                       # первый запуск 1–3 минуты
docker compose ps -a                               # redis-init: Exited (0) — это нормально
docker compose exec pg-primary psql -U shop -d shop -f /docker-entrypoint-initdb.d/03_extensions.sql
docker compose exec pg-primary psql -U shop -d shop -f /sql/indexes.sql
docker compose run --rm k6 run /scripts/load.js    # замер для журнала
docker compose --profile monitoring up -d          # Prometheus :9090, Grafana :3000 (admin/admin)
```

Витрина: http://localhost:8080 · Swagger: http://localhost:8080/docs ·
RabbitMQ: http://localhost:15672 (shop / shop).

Если переключаетесь на ранние теги (`lab-1` … `lab-3`), сначала
`docker compose down --remove-orphans`: начиная с Лаб 4 у проекта своя сеть,
с Лаб 6 — другие тома.

## Журнал замеров

Заполняется на своём компьютере: цифры зависят от железа.
RPS — `http_reqs` (второе число), p95 — `http_req_duration p(95)`,
ошибки — `http_req_failed`, узкое место — контейнер с наибольшим CPU % в `docker stats`.

| Лаб | RPS | p95, мс | Ошибки, % | p95 search, мс | p95 order, мс | Узкое место |
|---|---|---|---|---|---|---|
| 1 | 202 | 215 | 0 | 75 | 298 | postgres — 435% CPU (поиск и топ без индексов) |
| 2 | 201 | 224 | 0 | 35 | 239 | postgres — 515% CPU; воркеры ~15% из 50% |
| 3 | 252 | 206 | 0 | 45 | 273 | воркеры app — ~40% при лимите 50%; postgres 65% |
| 4 | 254 | 90 | 0 | 34 | 248 | воркеры app — 42–48% при лимите 50% |
| 5 | 270 | 57 | 0 | 82 | 118 | воркеры app — app1 50,5% (в лимите) |
| 6 | 269 | 34 | 0 | 41 | 63 | явного нет: воркеры ~33%, реплики ~20%, primary 13% |
| 7* | 293 | 6 | 0 | 5 | 16 | нет: все контейнеры < 11% CPU |
| 8* | 296 | 6 | 0 | 4 | 15 | нет: edge 7%, воркеры ~7% |

Замеры: `k6/load.js`, 50 VU, 70 с; RPS — среднее за весь прогон (`http_reqs`).
CPU — `docker stats --no-stream` на 40-й секунде теста.
\* Лабы 7–8 замерены на другом, более мощном компьютере, поэтому сравнивать их
с 1–6 напрямую нельзя. При p95 в единицы миллисекунд RPS упирается уже не
в сервер, а в сам сценарий k6 (`sleep(0.1)` у каждого из 50 пользователей).
