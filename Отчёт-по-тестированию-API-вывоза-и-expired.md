# Отчёт по тестированию API «Заявка на вывоз»

**Дата:** 18.12.2026 г.  
**Окружение:** Postman  
**Роли:** U1 (продавец, личный контекст), U1-ORG (он же в контексте организации), U2 (другой продавец, проверки IDOR), ADM (администратор).  
**Приоритет:** К — критический, О — обычный.  
**Результат:** Пройден / Не пройден. В столбце «Комментарий» указан результат проверки.

## Результаты

### 1. Доступ и JWT

| ID | Название | Приоритет | Результат | Баг | Комментарий |
|---|---|---|---|---|---|
| REQ-ACC-01 | POST /requests без JWT | К | Пройден | — | 401 Unauthorized |
| REQ-ACC-02 | PATCH /requests/{id} без JWT | К | Пройден | — | 401 Unauthorized |
| REQ-ACC-03 | POST /requests/{id}/cancel без JWT | К | Пройден | — | 401 Unauthorized |
| REQ-ACC-04 | GET списка и карточки без JWT | О | Пройден | — | 401 Unauthorized |

### 2. Публикация (POST /requests)

| ID | Название | Приоритет | Результат | Баг | Комментарий |
|---|---|---|---|---|---|
| REQ-POST-01 | Вывоз с deadline_at и desired_date, личный контекст | К | Пройден | — | 201 Created; status = active, даты записаны |
| REQ-POST-02 | Склад после публикации | К | Пройден | — | ui_status = in_removal, подпись «в заявке на вывоз» |
| REQ-POST-03 | Повтор active той же позиции | К | Пройден | — | 409 Conflict: «Позиция уже выставлена в другой продаже» |
| REQ-POST-04 | Нет desired_date | К | Пройден | — | 400 Bad Request |
| REQ-POST-05 | desired_time без desired_date | О | Пройден | — | 400 Bad Request |
| REQ-POST-06 | desired_date без срока | К | Пройден | — | 400 Bad Request |
| REQ-POST-07 | desired_time без срока и даты | О | Пройден | — | 400 Bad Request |
| REQ-POST-08 | Желаемая дата позже срока | К | Пройден | — | 400 Bad Request |
| REQ-POST-09 | Срок в прошлом | К | Пройден | — | 400 Bad Request |
| REQ-POST-10 | Желаемая дата раньше сегодняшней | К | Пройден | — | 400 Bad Request |
| REQ-POST-11 | Недопустимый формат deadline_at, desired_date, desired_time | О | Пройден | — | 400 Bad Request |
| REQ-POST-12 | Оба способа получения false | К | Пройден | — | 400 Bad Request |
| REQ-POST-13 | Не передан pickup_available | О | Пройден | — | 400 Bad Request |
| REQ-POST-14 | price_per_unit = 0, min_quantity = 0 | К | Пройден | — | 400 Bad Request |
| REQ-POST-15 | Пустой items, kind = buy | О | Пройден | — | 400 Bad Request |
| REQ-POST-16 | Пустой warehouse_item_id | О | Пройден | — | 400 Bad Request: «Выберите хотя бы одну позицию» |
| REQ-POST-17 | Запрещённые поля в теле: status, owner_user_id, created_by, comment, radius_km, location, site_id | К | Пройден | — | 400 Bad Request |
| REQ-POST-18 | Позиция чужого владельца | К | Пройден | — | 404 Not Found |
| REQ-POST-19 | Вывоз в контексте организации | К | Пройден | — | 201 Created, владелец — организация |
| REQ-POST-20 | Повтор позиции в контексте организации | К | Пройден | — | 409 Conflict: «Позиция уже выставлена в другой продаже» |

### 3. Список и карточка (GET)

| ID | Название | Приоритет | Результат | Баг | Комментарий |
|---|---|---|---|---|---|
| REQ-GET-01 | Список вывозов, личный контекст | К | Пройден | — | 200 OK; заявка есть, заявок организации и лотов нет |
| REQ-GET-02 | Список лотов (sale_type = lot) | О | Пройден | — | 200 OK; лот есть, вывоза нет |
| REQ-GET-03 | Список, контекст организации | К | Пройден | — | 200 OK; заявка организации есть, личной нет |
| REQ-GET-04 | Карточка вывоза, свой контекст | К | Пройден | — | 200 OK; deadline_at и desired_date заданы, has_deals и has_active_deals = false |
| REQ-GET-06 | Смешение контекстов: личная заявка с X-Organization-Id | К | Пройден | — | 404 Not Found |
| REQ-GET-07 | Смешение контекстов: заявка организации без заголовка | К | Пройден | — | 404 Not Found |
| REQ-GET-08 | Несуществующий UUID | О | Пройден | — | 404 Not Found |
| REQ-GET-09 | Список другого пользователя не содержит чужое | К | Пройден | — | 200 OK; заявки нет |

### 4. Правка (PATCH /requests/{id})

| ID | Название | Приоритет | Результат | Баг | Комментарий |
|---|---|---|---|---|---|
| REQ-PAT-01 | PATCH с deadline_at | К | Пройден | — | 400 Bad Request |
| REQ-PAT-02 | Изменение цены | К | Пройден | — | 200 OK; цена изменилась |
| REQ-PAT-03 | IDOR: PATCH чужой заявки | К | Пройден | — | 404 Not Found |
| REQ-PAT-04 | Смешение контекстов в PATCH | К | Пройден | — | 404 Not Found |
| REQ-PAT-05 | price_per_unit = 0 | О | Пройден | — | 400 Bad Request |

### 5. Снятие (POST /requests/{id}/cancel)

| ID | Название | Приоритет | Результат | Баг | Комментарий |
|---|---|---|---|---|---|
| REQ-CAN-01 | Снятие без активных сделок | К | Пройден | — | 200 OK; status = cancelled |
| REQ-CAN-02 | Позиция снова свободна | К | Пройден | — | ui_status = free, ui_status_label = свободна |
| REQ-CAN-03 | Повторное снятие cancelled | О | Пройден | — | 409 Conflict: «Request unavailable» |
| REQ-CAN-04 | Снятие expired | К | Пройден | — | 409 Conflict |
| REQ-CAN-05 | Снятие при активной сделке | К | Пройден, нет фикстуры | — | 409 Conflict: «Unable to cancel: request has active deals» |
| REQ-CAN-06 | IDOR и смешение контекстов при снятии | К | Пройден | — | 404 Not Found |
| REQ-CAN-07 | Повторная публикация позиции после снятия | О | Пройден | — | 201 Created |