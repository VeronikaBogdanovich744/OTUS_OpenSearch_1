# Кластер OpenSearch (Docker Compose)

## Как развёрнуто

Стек поднимается командой `docker compose up -d` из [`docker-compose.yaml`](docker-compose.yaml). В одной Docker-сети работают:

- **OpenSearch** — шесть контейнеров: три роли `cluster_manager` (`opensearch-master1` … `master3`) и три ноды `data,ingest` (`opensearch-data1` … `data3`) с атрибутом `node.attr.storage_tier` (hot/warm).
- **OpenSearch Dashboards** — UI на порту `5601`
- **Vector** — читает файловые логи нод из каталога [`logs/opensearch/`](logs/opensearch/) и отправляет события в кластер (индекс настраивается в конфиге shipper).

---

## Файлы конфигурации

| Компонент | Назначение | Путь в репозитории |
|-----------|------------|-------------------|
| **OpenSearch** | Параметры кластера, роли нод, ресурсы, переменные окружения, тома с данными и логами | [`docker-compose.yaml`](docker-compose.yaml) (сервисы `opensearch-master*`, `opensearch-data*`) |
| **OpenSearch** | Настройка логирования процесса (log4j2 на нодах) | [`config/log4j2.properties`](config/log4j2.properties) |
| **OpenSearch Dashboards** | Хост UI, список хостов OpenSearch, учётные данные| [`config/opensearch-dashboards/opensearch_dashboards.yml`](config/opensearch-dashboards/opensearch_dashboards.yml) |
| **Log shipper (Vector)** | Источник логов (файлы под `./logs/opensearch`), приёмник — Elasticsearch/OpenSearch API, basic-auth `admin` | [`config/vector/vector.toml`](config/vector/vector.toml) |

---

## Выгрузка политики жизненного цикла (JSON)

Готовая выгрузка политики ISM в формате JSON лежит в корне репозитория:

- [`hot_worm_policy.json`](hot_worm_policy.json)

---

## Скриншоты логов:

![Скриншот 1](screenshots/self-monitoring-logs.png)

![Скриншот 2](screenshots/self-monitoring-logs-2.png)

---

