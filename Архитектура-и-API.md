> **Раздел:** [Главная](Home) / Архитектура и API · **Сверено с:** `main` (`f2ee3e7`, `docker-compose.yaml`) · **Стенд:** http://176.109.103.130/

# Архитектура и API (C4 Containers)

## Схема контейнеров (один экран)

```mermaid
flowchart LR
    User["Пользователь / Администратор<br/>(Браузер)"]

    subgraph DockerHost["Стенд MaterialShare (docker-compose.yaml)"]
        FE["Frontend + Reverse Proxy<br/>React 19, TypeScript, Vite, Nginx<br/>Порт 80 -> / , /api/v1 , /docs , /realms"]
        BE["Backend API (Монолит)<br/>Java 21, Spring Boot 4.1.1, Liquibase<br/>Порт 8080 (внутр. + 8080)"]
        KC["Keycloak 26.0 (OIDC / Auth)<br/>Realm: material-share<br/>Порт 8081"]
        DB[("PostgreSQL 17 + PostGIS 3.5<br/>Бизнес-БД и геоданные (UTC)<br/>127.0.0.1:5432")]
        MINIO[("MinIO (S3-хранилище)<br/>Фотографии позиций склада<br/>Порты 9000 / 9001")]
    end

    User -->|"HTTP :80 (SPA + Cookie-сессия)"| FE
    FE -->|"Proxy /api/v1, /docs -> :8080"| BE
    FE -->|"Proxy /realms, /resources -> :8081"| KC
    BE -->|"JDBC :5432 (JPA / JdbcTemplate)"| DB
    BE -->|"OIDC Token Exchange / JWKS :8081"| KC
    BE -->|"S3 API :9000 (product-images)"| MINIO
```

## Состав системы и технологии

| Контейнер | Технологии | Назначение | Порты (compose) |
| --- | --- | --- | --- |
| **frontend** | React 19, TypeScript, Tailwind CSS 4, Leaflet, Nginx | SPA-интерфейс и единая точка входа (проксирует `/api/v1`, `/docs`, `/realms`) | `80` (публичный) |
| **backend** | Java 21, Spring Boot 4.1.1, Spring Security, JPA, Liquibase | REST API (`/api/v1`), бизнес-инварианты, фоновая задача `expired` (1 экземпляр, UTC) | `8080` |
| **keycloak** | Keycloak 26.0 | Аутентификация OIDC, выдача JWT; токены на клиенте хранятся в `HttpOnly` cookie | `8081` |
| **postgres** | PostgreSQL 17 + PostGIS 3.5 | Хранение пользователей, организаций, площадок (`geography(Point,4326)`), склада, заявок, сделок | `127.0.0.1:5432` |
| **minio** | MinIO (S3-compatible) | Хранение фотографий позиций склада (бакет `product-images`) | `9000`, `9001` |

## Контракт API и документация

- **Интерактивный Swagger UI на стенде:** http://176.109.103.130/docs
- **Спецификация OpenAPI JSON:** http://176.109.103.130/v3/api-docs
- [База данных и API](%D0%91%D0%B0%D0%B7%D0%B0-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%B8-API)
- [Схема БД v2 и границы MVP](%D0%90%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%9D%D0%BE%D0%B2%D0%B0%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0)
- [Площадки (sites) — API, CRUD](%D0%9F%D0%BB%D0%BE%D1%89%D0%B0%D0%B4%D0%BA%D0%B8-(sites)-%E2%80%94-API-CRUD)
- [«Склад» [BE], [DevOps]](%D0%A1%D0%BA%D0%BB%D0%B0%D0%B4-BE-DevOps)
- [«Продажи» [BE], [DevOps]](%D0%9F%D1%80%D0%BE%D0%B4%D0%B0%D0%B6%D0%B8-BE-DevOps)
- [Заявка на вывоз [BE], [DevOps]](%D0%97%D0%B0%D1%8F%D0%B2%D0%BA%D0%B0-%D0%BD%D0%B0-%D0%B2%D1%8B%D0%B2%D0%BE%D0%B7-BE-DevOps)
