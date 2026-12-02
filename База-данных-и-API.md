> **Сфера.Знания:** [#720](https://ssau.saas.sferaplatform.ru/knowledge/pages?id=720) (v3, 2026-10-22) · **Автор:** Рябец Олеся Валерьевна · **Раздел:** [tp_ivt_team2_2026](tp_ivt_team2_2026) / [Проекты](%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B) / [Material Share](Material-Share) / [Архитектура](%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0)

**Дата:** 22.10.2026

**Версия:** 3 (схема БД v2, модель с Складом, заявками и организациями)

## Контекст

Проектная документация по базе данных и API для MaterialShare MVP.

Авторизация выполняется на стороне Keycloak. В нашей БД хранится только профиль пользователя и связь . Пароли и токены платформа не хранит.

## Границы MVP

Склад: учёт остатков материалов (позиции с типом, объёмом, весом, габаритами, фото и гео-точкой)

Публикация лота из позиции Склада

Заявки двух видов: на вывоз (от продавца) и на закупку (от покупателя), в заявке на закупку можно запросить несколько видов продукции

Гео-поиск

Матчинг и логистика: подбор предложений, рекомендация транспорта, маршрут

Сделка и сборный заказ: подбор → согласие покупателя → подтверждение продавца → завершение

B2B/B2C: пользователь работает лично или от имени организации

Отзывы по сделкам и жалобы для модерации

## 1. ER-диаграмма

База данных спроектирована на PostgreSQL с использованием расширения **PostGIS** (для гео-поиска) и интегрирована с **Keycloak** (для авторизации). В БД хранится только бизнес-логика и связь с Keycloak по keycloak_id.

Ниже приведено описание всех таблиц и справочников (ENUM).

### 1. Справочники (ENUM)

**unit** — единицы измерения (кг, т, м², м³, шт, мешок, паллета, литр).

**item_condition** — состояние материала на складе: new (новый), used (б/у), remains (остатки).

**pickup_method** — способ получения: self_pickup (самовывоз), seller_delivery (доставка продавцом), platform_logistics (логистика платформы).

**vehicle_type** — тип транспорта (легковой, фургон, от 1.5т до 20т, спецтехника).

**request_kind** — тип заявки: sell (на вывоз/продажу) и buy (на закупку).

**request_status** — статус заявки: active (активна), fulfilled (выполнена), expired (истекла), cancelled (отменена), blocked (заблокирована админом).

**order_status** — статус заказа: active (в работе), completed (завершен), cancelled (отменен).

**deal_status** — статус сделки: proposed (предложена системой), requested (ждет ответа продавца), confirmed (подтверждена, товар в резерве), rejected (отклонена), cancelled (отменена), completed (завершена).

**review_side** — сторона, оставившая отзыв: buyer (покупатель о продавце) или seller (продавец о покупателе).

**complaint_status** — статус жалобы: new, resolved (решена), rejected (отклонена).

---

### 2. Пользователи и Организации

**Таблица ****users**** (Пользователи)**
Хранит профили пользователей, синхронизированные с Keycloak.

id — UUID первичный ключ.

keycloak_id — ID пользователя в системе Keycloak (для связи сессий).

email, phone — контактные данные (копируются из Keycloak).

full_name — ФИО пользователя.

is_admin — флаг администратора (Superuser).

blocked_at, blocked_by, blocked_reason — информация о блокировке пользователя (если blocked_at заполнено, доступ запрещен), дата, кем и причина.

created_at — дата создания пользователя.

updated_at — дата последнего изменения профиля.

**Таблица ****organizations**** (Организации)**
Юридические лица (B2B).

id — UUID первичный ключ.

name — название компании.

inn — ИНН (10 цифр для юрлиц, 12 для ИП).

legal_address, phone — контакты организации.

blocked_at, blocked_by, blocked_reason — блокировка организации администратором.

created_at — дата создания пользователя.

updated_at — дата последнего изменения профиля.

**Таблица ****organization_members**** (Участники организаций)**
Связь «многие-ко-многим» между пользователями и организациями.

organization_id — ссылка на организацию.

user_id — ссылка на пользователя.

is_creator — флаг создателя (владельца) организации.

joined_at — дата вступления.

---

### 3. Склад (Личный или Организации)

**Таблица ****warehouse_items**** (Позиции склада)**
Главная таблица учета материалов. Позиция создается в контексте конкретного владельца (физлица или компании).

id — UUID первичный ключ.

owner_user_id / owner_org_id — владелец (заполняется *либо* один, *либо* другой, но не оба).

created_by — пользователь, который физически создал запись.

category_id, title, description — категория, название, описание материала.

condition — состояние (новый, б/у, остатки).

quantity, unit — общее количество на складе и единица измерения.

length_cm, width_cm, height_cm — габариты *одной единицы* (в см).

weight_per_unit_kg, volume_per_unit_m3 — вес и объем *одной единицы*.

location, address_text — гео-координаты (PostGIS) и адрес хранения.

storage_conditions — условия хранения (под навесом, сухо и т.д.).

loading_required, unloading_required — нужны ли погрузка/разгрузка.

deleted_at — мягкое удаление (если заполнено, позиция скрыта).

**Таблица ****warehouse_item_photos**** (Фото позиций)**

id — UUID первичный ключ.

item_id — ссылка на позицию.

url — ссылка на файл в S3/CDN.

sort_order — порядок (0 = главная обложка, максимум 5 фото).

---

### 4. Заявки и Лоты

**Таблица ****requests**** (Шапка заявки)**
В зависимости от kind, это либо публикация на карте (Лот), либо Заявка на закупку/вывоз.

id — UUID первичный ключ.

kind — sell (продажа) или buy (закупка).

owner_user_id / owner_org_id — владелец (физлицо или организация).

created_by — кто создал.

status — статус заявки.

deadline_at — срок актуальности (если NULL у sell, то это просто Лот без дедлайна; для buy — обязателен).

desired_date, desired_time — желаемое время забора (мягкое условие для логистики).

location, radius_km — только для buy: откуда искать и в каком радиусе.

pickup_available, delivery_available — только для sell: разрешен ли самовывоз/доставка.

**Таблица ****request_items**** (Строки заявки)**
Детализация заявки.

request_id — ссылка на шапку заявки.

kind, request_status — копируются из requests для быстрых запросов.

warehouse_item_id — *только для sell*: ссылка на позицию склада, которую продают.

category_id, quantity, unit — *только для buy*: что именно и сколько нужно купить.

price_per_unit — *только для sell*: цена за единицу.

min_quantity — *только для sell*: минимальная партия для частичной покупки.

---

### 5. Заказы, Сделки и Логистика

**Таблица ****orders**** (Заказы)**
Объединяет сделки покупателя с разными продавцами в одну поездку (Сборный заказ).

id — UUID первичный ключ.

buyer_user_id / buyer_org_id — покупатель.

buy_request_id — ссылка на заявку на закупку (если заказ создан через нее, иначе NULL).

created_by — UUID создателя заказа.

status — статус заказа (active, completed, cancelled).

pickup_method — выбранный способ получения.

vehicle_type — тип транспорта(самовывоз или внешняя доставка).

destination_location, destination_address — куда везти материал.

comment — комментарий к заказу.

created_at — дата создания заказа.

updated_at — дата последнего изменения заказа.

**Таблица ****deals**** (Сделки)**
Конкретная договоренность с одним продавцом по одной позиции.

id — UUID первичный ключ.

order_id — ссылка на общий заказ.

sell_item_id — какую позицию (лот) покупаем.

buy_item_id — какую потребность из заявки на закупку закрываем (если есть).

status — жизненный цикл сделки (от proposed до completed).

quantity, price_per_unit, total_price — финансовые условия(количество, цена за единицу, стоимость).

vehicle_type — транспорт (если доставка продавцом).

scheduled_at — согласованное время забора.

comment — комментарий к сделке.

confirmed_at, completed_at — временные метки этапов.

created_at — дата создания сделки.

updated_at — дата последнего изменения сделки.

---

### 6. Обратная связь и Модерация

**Таблица ****reviews**** (Отзывы)**

deal_id — ссылка на завершенную сделку.

author_side — кто пишет (покупатель или продавец).

author_user_id — кто конкретно написал.

target_user_id / target_org_id — на кого оставлен отзыв.

rating — оценка от 1 до 5.

comment — текст отзыва.

**Таблица ****complaints**** (Жалобы)**

author_user_id — кто пожаловался.

target_request_id, target_user_id, target_org_id, target_deal_id — на что/кого жалоба (заполняется только ОДНО из этих полей).

reason — причина жалобы.

status — статус обработки (new, resolved, rejected).

handled_by, handled_at, resolution — кто и как решил вопрос.

### 7. Категории

**Таблица ****categories**

id — целочисленный первичный ключ.

parent_id — ссылка на родительскую категорию (NULL = корневая).

name — название категории.

slug — уникальный URL-идентификатор на латинице.

created_at — дата создания записи.

---

### Ключевые связи (Core Flow)

**Пользователи и организации**

Роли в БД две: пользователь и администратор (). Гость в БД не хранится. «Продавец» и «Покупатель» это роли в сценарии (кто создал заявку на вывоз, тот продавец в сделке; кто создал заявку на закупку, тот покупатель).

Пользователь может состоять в нескольких организациях, в организации может быть несколько пользователей. Внутренних ролей в организации нет.

В организации ровно один создатель. Создателя удалить из организации нельзя (правило бэкенда).

Блокировка пользователей и организаций хранит время, администратора и причину.

Телефон и почта  копируются из Keycloak при первом входе и обязательны. Для телефона нужно, чтобы он был обязательным в форме регистрации Keycloak.

**Владелец**

- Склад, заявки и заказы принадлежат либо пользователю, либо организации: две колонки (`owner_user_id` / `owner_org_id`, у заказа `buyer_user_id` / `buyer_org_id`), заполнено ровно одно (CHECK).

- Поле `created_by` фиксирует, кто из участников организации создал запись.

**Склад**

Отдельной таблицы «Склад» нет: склад это все позиции владельца.

Одна позиция равна одному виду материала.

Вес и объём хранятся для **одной единицы**. Вес сделки = вес единицы * количество, поэтому частичная покупка не требует пересчёта. В форме можно спрашивать общий вес и делить на количество.

Габариты, вес и объём обязательны и строго больше 0.

Тип материала задаёт только категория (`category_id`).

Состояние материала: `new`, `used`, `remains`.

Мягкое удаление через `deleted_at` (у удалённой позиции могут быть сделки в истории).

Фото: от 1 до 5 на позицию. `sort_order` от 0 до 4, уникален в рамках позиции, `0` = обложка. Минимум одно фото проверяет бэкенд.

**Заявки и лоты**

Одна модель на всё:  `requests` (шапка) + `request_items` (строки).

**Лот** = заявка вида `sell` без дедлайна. **Заявка на вывоз** =  `sell` с дедлайном. **Заявка на закупку** =`buy` , дедлайн обязателен.

Заявка на вывоз может содержать одну, несколько или все позиции Склада. Продавец выставляет позицию целиком (весь остаток), покупатели покупают части.

Заявка на закупку может содержать несколько строк, то есть несколько видов продукции (категория, количество, единица).

Одну позицию можно выставить только в одну **активную** заявку (уникальный индекс ).

Даты: у лота дат нет вообще. У заявки обязательны срок актуальности и желаемая дата забора или получения, время необязательно. Желаемая дата это мягкое условие, оно влияет на подбор, но не отсекает совпадения.

Просроченные заявки переводит в  фоновая задача, скрывая с карты. Позиция при этом остаётся на Складе.

Для закупки хранятся точка получения и радиус поиска (1–100 км). Для вывоза хранятся флаги самовывоза и доставки. Гео-точка лота берётся из позиции Склада.

**Заказы, сделки, сборный заказ**

**Сделка** - одна позиция у одного продавца. **Заказ** объединяет сделки покупателя, это и есть сборный заказ. Покупка с карты это заказ из одной сделки.

Каждый продавец подтверждает или отклоняет свою сделку отдельно.

Если продавец отказал, система ищет замену. Если замена не найдена, покупателю предлагается принять частичное выполнение или отменить заказ (логика бэкенда).

Таблицы подобранных предложений нет: подбор считает программа и сразу создаёт сделки со статусом . Покупатель соглашается, и сделка уходит продавцу.

Частичная покупка допустима. Количество в сделке не больше свободного остатка и не меньше минимальной партии лота.

Резервирование: количество резервируется, когда продавец подтвердил сделку. Свободный остаток позиции = остаток на складе минус количество в сделках со статусом . Остаток на складе уменьшается при завершении сделки.

Цена фиксируется в сделке на момент сделки.

Способ получения выбирает покупатель в заказе. Доставка возможна только по лотам, где продавец её предлагает.

**Транспорт и маршрут**

Рекомендуемый тип транспорта считается по весу, объёму и габаритам, маршрут строится через карту. Маршрут в БД не хранится.

Выбранный тип транспорта хранится в заказе или в сделке.

**Отзывы и жалобы**

Отзыв необязателен, пишется по завершённой сделке каждой стороной не более одного раза: оценка 1–5 и текст. Рейтинг профиля считается из отзывов и отдельно не хранится.

Жалоба направлена ровно на один объект: заявку или лот, пользователя, организацию или сделку. У обработанной жалобы всегда указан администратор и время.

Журнала действий администратора в БД нет.

**Технические решения**

PostGIS:  для гео-поиска по радиусу, пространственные индексы GiST.

Идентификаторы  создаются самой БД.

Время хранится в timestamptz.

---

### Правила целостности

**Обеспечивает БД** (CHECK, уникальные индексы, триггеры):

| Правило | Как |
| --- | --- |
| У записи ровно один владелец (пользователь или организация) | CHECK |
| ИНН организации: 10 или 12 цифр, уникален | CHECK, UNIQUE |
| Не больше одного создателя в организации | уникальный индекс |
| Вес, объём, габариты, количество больше 0 | CHECK |
| Радиус поиска 1–100 км | CHECK |
| Заявка на закупку всегда с дедлайном и точкой; у лота нет дат | CHECK |
| Одна позиция в одной активной заявке | уникальный индекс по статусу заявки |
| Строка заявки соответствует виду заявки | составной внешний ключ |
| Не больше 5 фото, одна обложка | CHECK, UNIQUE |
| Сделка не с самим собой | триггер |
| Адрес получения не совпадает с адресом продавца (допуск 100 м) | триггер |
| Способ получения поддерживается продавцом | триггер |
| Отзыв только по завершённой сделке, автор и адресат соответствуют сторонам | триггер |
| У жалобы одна цель; обработанная жалоба содержит администратора | CHECK |

**Обеспечивает бэкенд:**

Количество в сделке: не больше свободного остатка и не меньше минимальной партии. Проверять в транзакции. Уменьшать остаток позиции при завершении сделки.

Создателя организации нельзя удалить из неё.

В позиции Склада от 1 до 5 фото.

Желаемая дата не позже дедлайна.

Фоновая задача переводит просроченные заявки в expired.

Замена продавца в сборном заказе и предложение частичного выполнения.

Заблокированный пользователь или организация не может создавать заявки и сделки.

Допустимые переходы статусов сделки и заказа.

Автор записи для организации должен быть её участником.

## 2. SQL-миграции

**MaterialShare.sql** — схема: типы, таблицы, индексы, FK:

```
CREATE EXTENSION IF NOT EXISTS postgis;

-- Справочные enum-ы
CREATE TYPE unit AS ENUM ('kg', 't', 'm2', 'm3', 'pcs', 'bag', 'pallet', 'l');
CREATE TYPE pickup_method AS ENUM ('self_pickup', 'seller_delivery', 'platform_logistics');
CREATE TYPE vehicle_type AS ENUM ('car', 'van', 'truck_1_5t', 'truck_5t', 'truck_10t', 'truck_20t', 'special');

CREATE TABLE users (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  keycloak_id    uuid        NOT NULL UNIQUE,
  email          varchar     NOT NULL UNIQUE,
  phone          varchar     NOT NULL UNIQUE,
  full_name      varchar     NOT NULL,
  is_admin       boolean     NOT NULL DEFAULT false,
  blocked_at     timestamptz,
  blocked_by     uuid        REFERENCES users(id),
  blocked_reason text,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT chk_users_block_fields CHECK (
    blocked_at IS NOT NULL OR (blocked_by IS NULL AND blocked_reason IS NULL)
  )
);

CREATE TABLE organizations (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name           varchar     NOT NULL,
  inn            varchar(12) NOT NULL UNIQUE,
  legal_address  text        NOT NULL,
  phone          varchar     NOT NULL,
  blocked_at     timestamptz,
  blocked_by     uuid        REFERENCES users(id),
  blocked_reason text,
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT chk_org_inn_format CHECK (inn ~ '^[0-9]{10}([0-9]{2})?$'),
  CONSTRAINT chk_org_block_fields CHECK (
    blocked_at IS NOT NULL OR (blocked_by IS NULL AND blocked_reason IS NULL)
  )
);

CREATE TABLE organization_members (
  organization_id uuid        NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
  user_id         uuid        NOT NULL REFERENCES users(id),
  is_creator      boolean     NOT NULL DEFAULT false,
  joined_at       timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (organization_id, user_id)
);

CREATE INDEX idx_org_members_user ON organization_members (user_id);

CREATE UNIQUE INDEX uq_org_single_creator
  ON organization_members (organization_id)
  WHERE is_creator;

CREATE TABLE categories (
  id         integer GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  parent_id  integer REFERENCES categories(id),
  name       varchar     NOT NULL,
  slug       varchar     NOT NULL UNIQUE,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TYPE item_condition AS ENUM ('new', 'used', 'remains');

CREATE TABLE warehouse_items (
  id                 uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_user_id      uuid REFERENCES users(id),
  owner_org_id       uuid REFERENCES organizations(id),
  created_by         uuid          NOT NULL REFERENCES users(id),
  category_id        integer       NOT NULL REFERENCES categories(id),
  title              varchar       NOT NULL,
  description        text,
  condition          item_condition NOT NULL,
  quantity           numeric(10,2) NOT NULL,
  unit               unit          NOT NULL,
  length_cm          integer       NOT NULL,
  width_cm           integer       NOT NULL,
  height_cm          integer       NOT NULL,
  weight_per_unit_kg numeric(10,3) NOT NULL,
  volume_per_unit_m3 numeric(12,4) NOT NULL,
  location           geography(Point, 4326) NOT NULL,
  address_text       text,
  storage_conditions text,
  loading_required   boolean       NOT NULL DEFAULT false,
  unloading_required boolean       NOT NULL DEFAULT false,
  deleted_at         timestamptz,
  created_at         timestamptz   NOT NULL DEFAULT now(),
  updated_at         timestamptz   NOT NULL DEFAULT now(),

  CONSTRAINT chk_items_one_owner   CHECK (num_nonnulls(owner_user_id, owner_org_id) = 1),
  CONSTRAINT chk_items_quantity    CHECK (quantity > 0),
  CONSTRAINT chk_items_dims        CHECK (length_cm > 0 AND width_cm > 0 AND height_cm > 0),
  CONSTRAINT chk_items_weight      CHECK (weight_per_unit_kg > 0),
  CONSTRAINT chk_items_volume      CHECK (volume_per_unit_m3 > 0)
);

CREATE INDEX idx_items_location_gist ON warehouse_items USING GIST (location);
CREATE INDEX idx_items_owner_user    ON warehouse_items (owner_user_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_items_owner_org     ON warehouse_items (owner_org_id)  WHERE deleted_at IS NULL;
CREATE INDEX idx_items_category      ON warehouse_items (category_id);

CREATE TABLE warehouse_item_photos (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  item_id    uuid        NOT NULL REFERENCES warehouse_items(id) ON DELETE CASCADE,
  url        text        NOT NULL,
  sort_order smallint    NOT NULL DEFAULT 0,
  created_at timestamptz NOT NULL DEFAULT now(),
  -- 0 = обложка; значения 0..4 дают максимум 5 фото
  CONSTRAINT chk_item_photos_order CHECK (sort_order BETWEEN 0 AND 4),
  CONSTRAINT uq_item_photos_order  UNIQUE (item_id, sort_order)
);

CREATE TYPE request_kind   AS ENUM ('sell', 'buy');
CREATE TYPE request_status AS ENUM ('active', 'fulfilled', 'expired', 'cancelled', 'blocked');

CREATE TABLE requests (
  id                 uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  kind               request_kind   NOT NULL,
  owner_user_id      uuid REFERENCES users(id),
  owner_org_id       uuid REFERENCES organizations(id),
  created_by         uuid           NOT NULL REFERENCES users(id),
  status             request_status NOT NULL DEFAULT 'active',
  deadline_at        timestamptz,
  desired_date       date,
  desired_time       time,
  comment            text,
  location           geography(Point, 4326),
  radius_km          integer,
  pickup_available   boolean,
  delivery_available boolean,
  created_at         timestamptz    NOT NULL DEFAULT now(),
  updated_at         timestamptz    NOT NULL DEFAULT now(),

  CONSTRAINT uq_requests_id_kind_status UNIQUE (id, kind, status),

  CONSTRAINT chk_req_one_owner CHECK (num_nonnulls(owner_user_id, owner_org_id) = 1),
  CONSTRAINT chk_req_radius    CHECK (radius_km IS NULL OR radius_km BETWEEN 1 AND 100),
  -- sell без дедлайна = лот; у заявки на закупку дедлайн обязателен всегда
  CONSTRAINT chk_req_buy_deadline CHECK (kind <> 'buy' OR deadline_at IS NOT NULL),
  -- лот (нет дедлайна): никаких дат. Заявка (есть дедлайн): желаемая дата обязательна, время нет
  CONSTRAINT chk_req_dates CHECK (
    (deadline_at IS NULL AND desired_date IS NULL AND desired_time IS NULL)
    OR (deadline_at IS NOT NULL AND desired_date IS NOT NULL)
  ),
  CONSTRAINT chk_req_expired   CHECK (status <> 'expired' OR deadline_at IS NOT NULL),
  CONSTRAINT chk_req_kind_fields CHECK (
    (kind = 'buy'  AND location IS NOT NULL AND radius_km IS NOT NULL
                   AND pickup_available IS NULL AND delivery_available IS NULL)
    OR
    (kind = 'sell' AND location IS NULL AND radius_km IS NULL
                   AND pickup_available IS NOT NULL AND delivery_available IS NOT NULL)
  )
);

CREATE INDEX idx_requests_kind_status ON requests (kind, status);
CREATE INDEX idx_requests_owner_user  ON requests (owner_user_id);
CREATE INDEX idx_requests_owner_org   ON requests (owner_org_id);
CREATE INDEX idx_requests_buy_geo     ON requests USING GIST (location) WHERE kind = 'buy';

CREATE INDEX idx_requests_deadline    ON requests (deadline_at)
  WHERE status = 'active' AND deadline_at IS NOT NULL;

CREATE TABLE request_items (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  request_id        uuid           NOT NULL,
  kind              request_kind   NOT NULL,
  request_status    request_status NOT NULL DEFAULT 'active',
  warehouse_item_id uuid REFERENCES warehouse_items(id),
  category_id       integer REFERENCES categories(id),
  quantity          numeric(10,2),
  unit              unit,
  price_per_unit    numeric(12,2),
  min_quantity      numeric(10,2),

  -- строка принадлежит заявке того же вида; статус заявки копируется в строку автоматически
  CONSTRAINT fk_req_items_request
    FOREIGN KEY (request_id, kind, request_status)
    REFERENCES requests (id, kind, status)
    ON UPDATE CASCADE ON DELETE CASCADE,

  CONSTRAINT chk_req_items_kind_fields CHECK (
    (kind = 'sell' AND warehouse_item_id IS NOT NULL AND category_id IS NULL
                   AND quantity IS NULL AND unit IS NULL
                   AND price_per_unit IS NOT NULL AND price_per_unit >= 0
                   AND min_quantity IS NOT NULL AND min_quantity > 0)
    OR
    (kind = 'buy'  AND category_id IS NOT NULL AND quantity IS NOT NULL AND quantity > 0
                   AND unit IS NOT NULL
                   AND warehouse_item_id IS NULL AND price_per_unit IS NULL AND min_quantity IS NULL)
  ),
  CONSTRAINT uq_req_items_item     UNIQUE (request_id, warehouse_item_id),
  CONSTRAINT uq_req_items_category UNIQUE (request_id, category_id)
);

CREATE INDEX idx_req_items_request  ON request_items (request_id);
CREATE INDEX idx_req_items_item     ON request_items (warehouse_item_id);
CREATE INDEX idx_req_items_category ON request_items (category_id);

-- Одна позиция склада может быть только в одной АКТИВНОЙ заявке
CREATE UNIQUE INDEX uq_item_one_active_request
  ON request_items (warehouse_item_id)
  WHERE request_status = 'active';

CREATE TYPE deal_status AS ENUM (
  'proposed', 'requested', 'confirmed', 'rejected', 'cancelled', 'completed'
);
CREATE TYPE order_status AS ENUM ('active', 'completed', 'cancelled');

CREATE TABLE orders (
  id                   uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  buyer_user_id        uuid REFERENCES users(id),
  buyer_org_id         uuid REFERENCES organizations(id),
  created_by           uuid          NOT NULL REFERENCES users(id),
  buy_request_id       uuid REFERENCES requests(id),
  status               order_status  NOT NULL DEFAULT 'active',
  pickup_method        pickup_method NOT NULL,
  vehicle_type         vehicle_type,
  destination_location geography(Point, 4326) NOT NULL,
  destination_address  text,
  comment              text,
  created_at           timestamptz   NOT NULL DEFAULT now(),
  updated_at           timestamptz   NOT NULL DEFAULT now(),

  CONSTRAINT chk_orders_one_buyer CHECK (num_nonnulls(buyer_user_id, buyer_org_id) = 1),
  -- в MVP покупатель выбирает: заберу сам или доставка продавцами
  CONSTRAINT chk_orders_pickup    CHECK (pickup_method IN ('self_pickup', 'seller_delivery')),
  -- транспорт заказа выбирает покупатель, только при самовывозе
  CONSTRAINT chk_orders_vehicle   CHECK (pickup_method = 'self_pickup' OR vehicle_type IS NULL)
);

CREATE INDEX idx_orders_buyer_user ON orders (buyer_user_id);
CREATE INDEX idx_orders_buyer_org  ON orders (buyer_org_id);
CREATE INDEX idx_orders_buy_req    ON orders (buy_request_id);
CREATE INDEX idx_orders_status     ON orders (status);

CREATE TABLE deals (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id       uuid          NOT NULL REFERENCES orders(id),
  sell_item_id   uuid          NOT NULL REFERENCES request_items(id),
  buy_item_id    uuid          REFERENCES request_items(id),
  status         deal_status   NOT NULL DEFAULT 'requested',
  quantity       numeric(10,2) NOT NULL,
  price_per_unit numeric(12,2) NOT NULL,
  total_price    numeric(12,2) NOT NULL,
  vehicle_type   vehicle_type,
  scheduled_at   timestamptz,
  comment        text,
  confirmed_at   timestamptz,
  completed_at   timestamptz,
  created_at     timestamptz   NOT NULL DEFAULT now(),
  updated_at     timestamptz   NOT NULL DEFAULT now(),

  CONSTRAINT chk_deals_quantity  CHECK (quantity > 0),
  CONSTRAINT chk_deals_price     CHECK (price_per_unit >= 0),
  CONSTRAINT chk_deals_total     CHECK (total_price = round(quantity * price_per_unit, 2)),
  CONSTRAINT chk_deals_confirmed CHECK (status NOT IN ('confirmed', 'completed') OR confirmed_at IS NOT NULL),
  CONSTRAINT chk_deals_completed CHECK (
    (status = 'completed' AND completed_at IS NOT NULL) OR
    (status <> 'completed' AND completed_at IS NULL)
  )
);

CREATE INDEX idx_deals_order        ON deals (order_id);
CREATE INDEX idx_deals_sell_status  ON deals (sell_item_id, status);
CREATE INDEX idx_deals_buy_item     ON deals (buy_item_id);

CREATE FUNCTION check_deal_integrity() RETURNS trigger AS $$
DECLARE
  v_sell request_items%ROWTYPE;
  v_req  requests%ROWTYPE;
  v_ord  orders%ROWTYPE;
  v_loc  geography;
BEGIN
  SELECT * INTO v_sell FROM request_items WHERE id = NEW.sell_item_id;
  IF v_sell.kind <> 'sell' THEN
    RAISE EXCEPTION 'sell_item_id должен указывать на строку заявки на вывоз / лота';
  END IF;

  IF NEW.buy_item_id IS NOT NULL
     AND (SELECT kind FROM request_items WHERE id = NEW.buy_item_id) <> 'buy' THEN
    RAISE EXCEPTION 'buy_item_id должен указывать на строку заявки на закупку';
  END IF;

  SELECT * INTO v_req FROM requests WHERE id = v_sell.request_id;
  SELECT * INTO v_ord FROM orders   WHERE id = NEW.order_id;

  -- нельзя купить у самого себя (тот же пользователь или та же организация)
  IF (v_ord.buyer_user_id IS NOT NULL AND v_ord.buyer_user_id = v_req.owner_user_id)
     OR (v_ord.buyer_org_id IS NOT NULL AND v_ord.buyer_org_id = v_req.owner_org_id) THEN
    RAISE EXCEPTION 'Нельзя оформить сделку с самим собой';
  END IF;

  -- адрес получения не должен совпадать с адресом продавца
  -- (допуск 100 м)
  SELECT location INTO v_loc FROM warehouse_items WHERE id = v_sell.warehouse_item_id;
  IF ST_DWithin(v_ord.destination_location, v_loc, 100) THEN
    RAISE EXCEPTION 'Адрес получения совпадает с адресом продавца';
  END IF;

  -- транспорт сделки задаёт продавец, только при доставке продавцом
  IF v_ord.pickup_method = 'self_pickup' AND NEW.vehicle_type IS NOT NULL THEN
    RAISE EXCEPTION 'При самовывозе транспорт указывается в заказе, а не в сделке';
  END IF;

  -- способ получения должен поддерживаться продавцом
  IF v_ord.pickup_method = 'seller_delivery' AND NOT v_req.delivery_available THEN
    RAISE EXCEPTION 'Продавец не предлагает доставку по этому лоту';
  END IF;
  IF v_ord.pickup_method = 'self_pickup' AND NOT v_req.pickup_available THEN
    RAISE EXCEPTION 'Продавец не предлагает самовывоз по этому лоту';
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_deals_integrity
  BEFORE INSERT OR UPDATE OF order_id, sell_item_id, buy_item_id, vehicle_type ON deals
  FOR EACH ROW EXECUTE FUNCTION check_deal_integrity();

CREATE TYPE review_side      AS ENUM ('buyer', 'seller');
CREATE TYPE complaint_status AS ENUM ('new', 'resolved', 'rejected');

CREATE TABLE reviews (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  deal_id        uuid        NOT NULL REFERENCES deals(id),
  author_side    review_side NOT NULL,
  author_user_id uuid        NOT NULL REFERENCES users(id),
  target_user_id uuid        REFERENCES users(id),
  target_org_id  uuid        REFERENCES organizations(id),
  rating         smallint    NOT NULL,
  comment        text,
  created_at     timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT chk_reviews_rating     CHECK (rating BETWEEN 1 AND 5),
  CONSTRAINT chk_reviews_one_target CHECK (num_nonnulls(target_user_id, target_org_id) = 1),
  -- одна сторона оставляет не больше одного отзыва на сделку
  CONSTRAINT uq_reviews_deal_side   UNIQUE (deal_id, author_side)
);

CREATE INDEX idx_reviews_target_user ON reviews (target_user_id);
CREATE INDEX idx_reviews_target_org  ON reviews (target_org_id);

CREATE FUNCTION check_review_integrity() RETURNS trigger AS $$
DECLARE
  v_deal deals%ROWTYPE;
  v_ord  orders%ROWTYPE;
  v_req  requests%ROWTYPE;
BEGIN
  SELECT * INTO v_deal FROM deals WHERE id = NEW.deal_id;
  IF v_deal.status <> 'completed' THEN
    RAISE EXCEPTION 'Отзыв можно оставить только по завершённой сделке';
  END IF;

  SELECT * INTO v_ord FROM orders WHERE id = v_deal.order_id;
  SELECT r.* INTO v_req
    FROM request_items ri JOIN requests r ON r.id = ri.request_id
   WHERE ri.id = v_deal.sell_item_id;

  IF NEW.author_side = 'buyer' THEN
    -- автор: покупатель или участник организации-покупателя; адресат: продавец
    IF NOT (NEW.author_user_id IS NOT DISTINCT FROM v_ord.buyer_user_id
            OR EXISTS (SELECT 1 FROM organization_members m
                        WHERE m.organization_id = v_ord.buyer_org_id
                          AND m.user_id = NEW.author_user_id)) THEN
      RAISE EXCEPTION 'Автор отзыва не относится к покупателю по этой сделке';
    END IF;
    IF NEW.target_user_id IS DISTINCT FROM v_req.owner_user_id
       OR NEW.target_org_id IS DISTINCT FROM v_req.owner_org_id THEN
      RAISE EXCEPTION 'Адресат отзыва должен быть продавцом по этой сделке';
    END IF;
  ELSE
    -- автор: продавец или участник организации-продавца; адресат: покупатель
    IF NOT (NEW.author_user_id IS NOT DISTINCT FROM v_req.owner_user_id
            OR EXISTS (SELECT 1 FROM organization_members m
                        WHERE m.organization_id = v_req.owner_org_id
                          AND m.user_id = NEW.author_user_id)) THEN
      RAISE EXCEPTION 'Автор отзыва не относится к продавцу по этой сделке';
    END IF;
    IF NEW.target_user_id IS DISTINCT FROM v_ord.buyer_user_id
       OR NEW.target_org_id IS DISTINCT FROM v_ord.buyer_org_id THEN
      RAISE EXCEPTION 'Адресат отзыва должен быть покупателем по этой сделке';
    END IF;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_reviews_integrity
  BEFORE INSERT ON reviews
  FOR EACH ROW EXECUTE FUNCTION check_review_integrity();

CREATE TABLE complaints (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  author_user_id    uuid             NOT NULL REFERENCES users(id),
  target_request_id uuid REFERENCES requests(id),
  target_user_id    uuid REFERENCES users(id),
  target_org_id     uuid REFERENCES organizations(id),
  target_deal_id    uuid REFERENCES deals(id),
  reason            text             NOT NULL,
  status            complaint_status NOT NULL DEFAULT 'new',
  handled_by        uuid REFERENCES users(id),
  handled_at        timestamptz,
  resolution        text,
  created_at        timestamptz      NOT NULL DEFAULT now(),

  -- ровно одна цель жалобы
  CONSTRAINT chk_complaints_one_target CHECK (
    num_nonnulls(target_request_id, target_user_id, target_org_id, target_deal_id) = 1
  ),
  -- новая жалоба не обработана; обработанная содержит админа и время
  CONSTRAINT chk_complaints_handled CHECK (
    (status = 'new' AND handled_by IS NULL AND handled_at IS NULL)
    OR (status <> 'new' AND handled_by IS NOT NULL AND handled_at IS NOT NULL)
  )
);

CREATE INDEX idx_complaints_status  ON complaints (status);
CREATE INDEX idx_complaints_request ON complaints (target_request_id);
CREATE INDEX idx_complaints_user    ON complaints (target_user_id);
CREATE INDEX idx_complaints_org     ON complaints (target_org_id);
CREATE INDEX idx_complaints_deal    ON complaints (target_deal_id);
```

## 3. API-контракты

**Файл:**  (во вложениях)
