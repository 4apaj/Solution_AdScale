# Стратегия работы с данными

> Проектирование данных в микросервисной архитектуре AdScale: выбор хранилищ по
> сервисам, масштабирование, кэширование, потоковая обработка и отказоустойчивость.
> Все решения обоснованы и привязаны к требованиям SLA и нагрузки.

## Контекст

После декомпозиции монолита (Strangler Fig) каждый сервис владеет своими данными. Это устраняет главные проблемы:  единый PostgreSQL сервер смешение OLTP/OLAP, конкуренцию записи статистики с транзакциями.

## Целевые показатели

| Горизонт | RPS | P95 latency | SLA |
|---|---|---|---|
| Промежуточное (3 мес.) | >= 18 000 | <= 100 ms | - |
| Целевое (год) | >= 50 000 | <= 80 ms | 99.9% |

## Что спроектировано

| Документ | Содержание |
|---|---|
| [`database-strategy.md`](./database-strategy.md) | Выбор типа БД для каждого сервиса с обоснованием (задача 1) |
| [`scaling.md`](./scaling.md) | Репликация Master-Slave, шардирование (ключи), read-replica, CQRS (задача 2) |
| [`caching.md`](./caching.md) | Что/где кэшировать, TTL, инвалидация, прогрев (задача 3) |
| [`event-streaming.md`](./event-streaming.md) | Топики Kafka, схема событий, consumer groups, retention (задача 4) |
| [`resilience.md`](./resilience.md) | RPO/RTO по сервисам, бэкапы, 12-factor (задача 5) |
| [`diagrams/`](./diagrams/) | Диаграммы данных (PlantUML) |

## Сводка решений (одним взглядом)

| Сервис | Хранилище | Масштабирование | Кэш |
|---|---|---|---|
| **Ставок (Bidding)** | Redis (горячие read-проекции) | Репликация + шардирование  | Сам является кэш-слоем  |
| **Кампаний (Campaign)** | PostgreSQL | Master-Slave (1 master + N replicas) | Проекции в Redis |
| **Статистики (Stats)** | ClickHouse  | Шардирование по времени | Агрегаты в Redis |
| **Аналитики (Analytics)** | ClickHouse + read-replica | Read-replicas, CQRS | Кэш дашбордов |
| **Финансов (Financial)** | PostgreSQL  | Master-Slave, без шардирования | Минимально (нельзя кэшировать балансы для записи) |

Шина событий — **Apache Kafka** (топики показов/кликов/аукционов/изменений кампаний).


Диаграммы: [`diagrams/data-architecture.puml`](./diagrams/data-architecture.puml),
[`diagrams/cqrs-flow.puml`](./diagrams/cqrs-flow.puml),
[`diagrams/event-streaming.puml`](./diagrams/event-streaming.puml).
