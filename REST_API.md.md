# REST API — Product Recommender

Документация REST API сервиса рекомендаций для банка «Стар».  
API поддерживает работу со статическими и динамическими правилами, сбор статистики и служебные операции.

---

## Базовый URL
http://localhost:8080

---

## Основные эндпоинты

### Рекомендации

- **GET /recommendation/{user_id}** — получить рекомендации для пользователя.
  - Параметры:
    - `user_id` (UUID, обязательный) — идентификатор пользователя
  - Ответ: `RecommendationResponse` (список рекомендаций для пользователя)

### Динамические правила

- **POST /rule** — создать новое динамическое правило.
  - Тело запроса: `RuleCreateRequest`  
- **GET /rule** — получить список всех динамических правил.
  - Ответ: `RuleListResponse`
- **DELETE /rule/{product_id}** — удалить правило по `product_id`
- **GET /rule/stats** — получить статистику срабатываний правил (`RuleStatsResponse`)

### Служебные эндпоинты

- **POST /management/clear-caches** — очистить все кэши сервиса
- **GET /management/info** — информация о сервисе (наименование и версия)

---

## Схемы данных

- `RecommendationItem` — объект рекомендации (name, id, text)  
- `RecommendationResponse` — список рекомендаций для пользователя  
- `RuleCreateRequest` — создание правила  
- `RuleResponse` — ответ после создания правила  
- `RuleListResponse` — список правил  
- `RuleStatsResponse` — статистика срабатываний правил  

---

## Полная спецификация OpenAPI

Полная спецификация доступна в файле [openapi.yaml](https://github.com/user-attachments/files/22008364/openapi.yaml)
Её можно открыть в [Swagger Editor](https://editor.swagger.io/) или подключить через Swagger UI / Redoc для визуализации.