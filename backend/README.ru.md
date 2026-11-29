<div align="center">

# Garden Shop · Backend

**REST API для Garden Shop: каталог, заказы и заявки на купон. Express 5 на встроенном `node:sqlite`, проверка входа через zod, 35 тестов.**

[![Node.js](https://img.shields.io/badge/Node.js-22.13+-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5-404D59?logo=express&logoColor=white)](https://expressjs.com)
[![SQLite](https://img.shields.io/badge/SQLite-node%3Asqlite-003B57?logo=sqlite&logoColor=white)](https://nodejs.org/api/sqlite.html)
[![zod](https://img.shields.io/badge/zod-4-3E67B1?logo=zod&logoColor=white)](https://zod.dev)
[![Tests](https://img.shields.io/badge/tests-35%20passing-success)](#тесты)

<a href="README.md"><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-en-off.svg" alt="English"></a><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-ru-on.svg" alt="Русский">

</div>

Эта папка — одна из двух частей монорепозитория, витрина лежит в [`frontend/`](../frontend/README.ru.md). Весь проект и ключевые решения описаны в [основном README](../README.ru.md).

## Запуск

Нужен Node.js **22.13+** (встроенный модуль `node:sqlite`). Отдельный сервер базы данных не нужен.

```bash
npm install
npm run dev           # http://localhost:3333, перезапуск при изменении файлов
```

При первом запуске файл базы создаётся и заполняется из `data/catalog.json`.

| Команда | Что делает |
|---|---|
| `npm start` | Запускает API |
| `npm run dev` | Запускает API с `node --watch` |
| `npm run seed` | Удаляет таблицы, создаёт их заново и заполняет из `data/catalog.json` |
| `npm test` | Прогоняет тесты на `node:test` |

## Настройки

Значения по умолчанию лежат в [`.env.example`](.env.example). Если в этой папке есть `.env`, сервер его читает; настоящие переменные окружения важнее.

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `PORT` | `3333` | Порт API |
| `DB_PATH` | `data/garden-shop.sqlite` | Файл SQLite относительно `backend/`; `:memory:` держит базу в памяти |
| `CORS_ORIGIN` | `*` | Разрешённые источники через запятую |

## API

Тела запросов в JSON, не больше 10 КБ.

| Метод | Путь | Ответ |
|---|---|---|
| GET | `/categories/all` | Все категории |
| GET | `/categories/:id` | `{ category, data }`: категория и её товары |
| GET | `/products/all` | Все товары |
| GET | `/products/:id` | Один товар в массиве (как в исходном API) |
| POST | `/order/send` | Заказ, ответ `{ "status": "OK", "message": "request processed" }` |
| POST | `/sale/send` | Заявка на купон, тот же ответ |
| GET | `/category_img/*`, `/product_img/*` | Картинки из `public/` |

Тело заказа:

```json
{
  "name": "Anna",
  "phone": "+1 555 123-45-67",
  "email": "anna@example.com",
  "products": [{ "id": 3, "quantity": 2 }]
}
```

Заявка на купон такая же, только без `products`. Правила: `name` от 1 до 100 символов; `phone` от 5 до 30 символов из цифр, пробелов и `+ ( ) - .`; в `email` есть `@`; `products` необязателен, от 1 до 100 позиций, `quantity` от 1 до 999.

`:id` — положительное целое без знака и ведущих нулей (`1`, `35`); на `abc`, `0`, `-1`, `1.5`, `01` приходит `400`.

### Ошибки

Любая ошибка выглядит одинаково:

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Invalid request body: email must be an e-mail address", "details": [] } }
```

| Код | Статус | Когда |
|---|---|---|
| `VALIDATION_ERROR` | 400 | Параметр пути или тело не прошли zod-схему; в `details` перечислены все проблемы |
| `INVALID_JSON` | 400 | Тело — не валидный JSON |
| `PAYLOAD_TOO_LARGE` | 413 | Тело больше 10 КБ |
| `NOT_FOUND` | 404 | Неизвестный маршрут, категория, товар или картинка |
| `INTERNAL_ERROR` | 500 | Всё непредвиденное; подробности пишутся только в лог сервера |

## Как устроено

```mermaid
flowchart LR
    R["Маршруты<br/>+ validate(zod)"] --> C["Контроллеры"]
    C --> S["Сервисы"]
    S --> RP["Репозитории<br/>подготовленные запросы"]
    RP --> DB[("SQLite<br/>node:sqlite")]
    R -. "ошибки" .-> E["errorHandler"]
```

**Модули.** У `categories`, `products` и `orders` есть маршруты, контроллер и сервис, у модулей каталога ещё и репозиторий. Каждый слой создаётся фабрикой, которая получает зависимости параметрами, поэтому `createApp({ db, publicDir, corsOrigin })` собирает всё приложение без глобального состояния и не открывая порт. Тесты и сборка демо фронтенда используют его напрямую.

**Валидация.** Middleware `validate()` проверяет `req.params` и `req.body` через zod и кладёт разобранные значения в `req.valid`. Контроллеры читают только из `req.valid`.

**База.** `schema.sql` создаёт две таблицы. Схема сама проверяет, что цена не отрицательная, а цена со скидкой не выше обычной; `products.category_id` — внешний ключ с индексом. Запросы готовятся один раз при создании репозитория и принимают именованные параметры.

**Заполнение.** `data/catalog.json` — единственный источник каталога (5 категорий, 35 товаров). При старте `prepareDatabase()` создаёт схему и заполняет таблицы, если они пустые; `npm run seed` пересоздаёт их с нуля в одной транзакции. `scripts/export-legacy-db.js` — одноразовый скрипт, который перенёс каталог из исходной учебной базы в этот JSON.

**Заказы не сохраняются.** Проверка идёт в маршруте, а `orders.service.js` только возвращает подтверждение, которого ждёт витрина. Сохранение заказов или уведомления подключаются там же, маршруты и витрина при этом не меняются.

**Остановка.** По `SIGINT` или `SIGTERM` сервер перестаёт принимать соединения, закрывает базу и завершается.

## Тесты

```bash
npm test
```

35 тестов на `node:test` и supertest. Приложение собирается через `createTestApp()` на свежей базе в памяти, заполненной из `data/catalog.json`.

- `catalog.test.js`: эндпоинты каталога отдают ровно то же, что исходный API (сохранённые ответы в `test/fixtures/legacy/`); дробные цены и пустые скидки не искажаются при записи и чтении; неверные и несуществующие ID; картинки, отсутствующая картинка, заголовки CORS и неизвестные маршруты.
- `orders.test.js`: оба POST-эндпоинта с корректным телом, без тела, с пустым именем, неверным телефоном или e-mail и сломанным JSON, и ни один не отвечает на `GET`; для заказа ещё список позиций, неположительное количество и слишком большое тело.

## Структура

```
backend/
├── data/catalog.json        # каталог, из которого заполняется база
├── public/                  # category_img/, product_img/
├── scripts/
│   └── export-legacy-db.js  # одноразовый перенос из старой базы
├── src/
│   ├── server.js            # точка входа: настройки, база, порт, остановка
│   ├── app.js               # createApp(): middleware, модули, обработчики ошибок
│   ├── config/              # чтение .env и проверка PORT, DB_PATH, CORS_ORIGIN
│   ├── db/                  # schema.sql, подключение и заполнение, seed.js
│   ├── middleware/          # validate (zod), errors (HttpError, обработчик ошибок)
│   └── modules/
│       ├── categories/      # маршруты, контроллер, сервис, репозиторий
│       ├── products/        # маршруты, контроллер, сервис, репозиторий
│       └── orders/          # маршруты, контроллер, сервис, zod-схемы
└── test/
    ├── catalog.test.js
    ├── orders.test.js
    ├── helpers.js           # createTestApp(), сохранённые ответы
    └── fixtures/legacy/     # сохранённые ответы исходного API
```
