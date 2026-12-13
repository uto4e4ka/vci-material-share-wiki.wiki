# «Заявка на вывоз» [BE], [DevOps]

Правила продукта — «Заявка на вывоз» (Аналитика). Общие методы продаж, объект и список — «Лоты [BE]» §2. Здесь только отличия заявки на вывоз и логика фоновой задачи истечения.

## Общие сведения
*   База: `/requests`. JSON. UUID.
*   Авторизация: JWT Keycloak. Без токена — 401.
*   Контекст: личный или `X-Organization-Id`.
*   Клиент не передаёт: `owner_*`, `created_by`, `status`, `request_status`, `id`, даты создания, `comment`, `sale_type`, `has_deals`, `has_active_deals`, `free_quantity`, `site_name`.
*   SQL только с параметрами / ORM. Секреты в env. JWT и ПДн в логах не писать.

## Объект заявки на вывоз (ответы)
Как у лота, но с отличиями:

| Поле | Тип | Описание |
| :--- | :--- | :--- |
| `deadline_at` | ISO 8601 UTC | Срок актуальности. Всегда задан |
| `desired_date` | YYYY-MM-DD | Желаемая дата. Всегда задана |
| `desired_time` | HH:MM \| null | Желаемое время |
| `sale_type` | enum | Всегда для заявки на вывоз `removal`. Поле отдается только в том случае, если оно заведено в общем контракте „Лоты [BE]“ §2 |
| `has_deals` | boolean | Есть сделка любого статуса по строкам |
| `has_active_deals` | boolean | Есть сделка `proposed/requested/confirmed` |
| `status` | enum | `active`, `fulfilled`, `expired`, `cancelled`, `blocked` |

*Клиент флаги не считает.*

## Какие сделки что блокируют

| Операция | Что блокирует | Флаг |
| :--- | :--- | :--- |
| Правка цены и мин. партии (`PATCH`) | Сделка **любого** статуса | `has_deals` |
| Снятие с публикации (`cancel`) | Только **активная** сделка | `has_active_deals` |

## Методы раздела

| Метод | Отличие для заявки на вывоз | Где контракт |
| :--- | :--- | :--- |
| `POST /requests` | Сроки и даты. `kind=sell` | Раздел 1 |
| `GET /requests?kind=sell` | Поля дат и флаги, `expired` в выдаче | «Лоты [BE]» §2 |
| `GET /requests/{id}` | Поля дат и флаги | «Лоты [BE]» §2 |
| `PATCH /requests/{id}` | Даты запрещены, **409 при `has_deals`** | Раздел 3 |
| `POST /requests/{id}/cancel` | **409 только при `has_active_deals`** | Раздел 4 |
| `POST /requests/{id}/block, /unblock` | Разблокировка зависит от срока и занятости позиции (409) | Раздел 5 |
| Фоновая задача | Истечение по сроку | Раздел 7 |

## 1. Публикация: `POST /requests`

| Поле | Тип | Обяз. | Правила |
| :--- | :--- | :--- | :--- |
| `kind` | enum | да | `sell` |
| `deadline_at` | ISO 8601 | да | Строго позже текущего момента |
| `desired_date` | YYYY-MM-DD | да | Не позже срока, не раньше сегодня |
| `desired_time` | HH:MM | нет | Только вместе с `desired_date` |
| `pickup_available` / `delivery_available` | boolean | да | Хотя бы один `true` |
| `items[]` | массив | да | Мин. 1 элемент |
| `items[].warehouse_item_id`| UUID | да | Позиция контекста, не в другой продаже |
| `items[].price_per_unit` | число | да | > 0 |
| `items[].min_quantity` | число | нет | > 0, ≤ остатка (по умолч. 1) |

*Запрещены в теле:* `owner_*`, `created_by`, `status`, `location`, `radius_km`, `comment` (400).

**Пример тела:**
```json
{
  "kind": "sell",
  "deadline_at": "2026-12-05T18:00:00+03:00",
  "desired_date": "2026-12-01",
  "desired_time": "10:00",
  "pickup_available": true,
  "delivery_available": false,
  "items": [
    {
      "warehouse_item_id": "3f2a9c10-5b7e-4c1d-9a2e-0d6b8f1a7c34",
      "price_per_unit": 350.00,
      "min_quantity": 5
    }
  ]
}