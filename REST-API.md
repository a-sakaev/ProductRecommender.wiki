# REST API

Полная спецификация — ../docs/openapi.yaml.

## Основные пути
- GET /recommendation/{user_id} — список рекомендаций.
- POST /rule — создать динамическое правило.
- GET /rule — получить список правил.
- DELETE /rule/{product_id} — удалить правило по product_id.
- GET /rule/stats — получить счётчики срабатываний по всем правилам.
- POST /management/clear-caches — очистить все кэши.
- GET /management/info — сведения о сервисе (name, version).

## Коды ответов
- 200 OK — успешный ответ.
- 204 No Content — удаление прошло успешно.
- 400/422 — ошибки валидации.
- 404 — объект не найден.
- 500 — внутренняя ошибка.
