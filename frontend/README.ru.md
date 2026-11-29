<div align="center">

# Garden Shop · Frontend

**Витрина Garden Shop на React: каталог с фильтрами, страницы товаров, корзина и оформление заказа. Работает с [API на Express](../backend/README.ru.md), а в демо-режиме со статическими JSON-файлами.**

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white)](https://redux-toolkit.js.org)
[![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)](https://reactrouter.com)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev)

<a href="README.md"><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-en-off.svg" alt="English"></a><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-ru-on.svg" alt="Русский">

</div>

Эта папка — одна из двух частей монорепозитория. Возможности магазина, скриншоты и демо описаны в [основном README](../README.ru.md).

## Запуск

Нужен Node.js 22+. Витрине нужен API на `http://localhost:3333`, поэтому проще всего запускать обе части из корня репозитория:

```bash
npm run install:all
npm run dev           # API на :3333, витрина на http://localhost:5173
```

Чтобы запустить только витрину из этой папки:

```bash
npm install
npm run dev
```

| Команда | Что делает |
|---|---|
| `npm run dev` | Dev-сервер Vite на порту 5173 (`npm start` делает то же самое) |
| `npm run build` | Продакшен-сборка в `dist/` |
| `npm run preview` | Отдаёт продакшен-сборку на порту 5173 |
| `npm run build:demo` | Статическое демо для GitHub Pages, см. [Сборка демо](#сборка-демо) |
| `npm run lint` | ESLint 9 с плагинами React, Hooks и React Refresh |

## Настройки

Значения по умолчанию лежат в [`.env.example`](.env.example); чтобы их поменять, скопируйте файл в `.env`.

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `VITE_API_URL` | `http://localhost:3333` | Адрес API без слеша в конце |
| `VITE_BASE` | `/` | Путь, по которому открывается приложение; передаётся и в React Router как `basename` |
| `VITE_DEMO` | не задана | `true` включает демо-режим; `build:demo` ставит её сам |

## Страницы

| Маршрут | Страница |
|---|---|
| `/` | Главная: первый экран, категории, промо-полоса, форма купона, товары со скидкой |
| `/categories` | Все категории |
| `/categories/:id` | Товары одной категории |
| `/products` | Все товары |
| `/products/:id` | Страница товара с похожими товарами |
| `/discounted-items` | Товары со скидкой |
| `/cart` | Корзина и форма заказа |
| `*` | Страница 404 |

## Как устроено

**Каталог загружается один раз.** Хук `useCatalog` запрашивает `/products/all` и `/categories/all`, когда они впервые нужны странице, и хранит их в Redux. Страницы категорий, распродажа, страницы товаров и похожие товары строятся из этого списка без новых запросов. Если загрузка не удалась, страница показывает ошибку и кнопку повтора.

**Фильтры работают в браузере.** `useProductFilters` фильтрует по цене и скидке, сортирует по цене или дате и делит результат на страницы по 12 товаров. Один и тот же хук обслуживает страницы категории, всех товаров и распродажи.

**Состояние.** Четыре слайса Redux Toolkit: `products`, `categories`, `cart`, `notifications`. Корзина сохраняется в `localStorage` при каждом изменении; если хранилище переполнено или отключено, корзина работает до закрытия вкладки. Одного товара можно положить не больше 999 штук: столько принимает API.

**Формы.** Формы заказа и купона сделаны на React Hook Form. Правила в `utils/contactRules.js` повторяют zod-схему сервера, поэтому браузер отклоняет тот же ввод, что отклонил бы API. Если API всё же вернул ошибку, форма показывает её `message`.

**Клиент API.** В `config/api.js` две функции, `getJson` и `postJson`. Обрыв сети или ответ не 2xx они превращают в `Error` с понятным текстом, так что страницы сами ответы не разбирают.

**Стили.** CSS Modules, по файлу на компонент. Цвета, отступы, скругления, тени и брейкпоинты заданы только в `styles/tokens.css`, компоненты используют `var(--…)`. Шрифты (Fraunces, Inter) подключены пакетами Fontsource, с внешних CDN ничего не грузится.

**Базовая доступность.** Ссылка «Skip to content», прокрутка наверх при каждой смене маршрута и свой заголовок вкладки у каждой страницы (`usePageTitle`).

## Сборка демо

`npm run build:demo` собирает статический сайт для GitHub Pages:

1. собирает приложение с `VITE_DEMO=true` и `VITE_BASE=/react-express-garden-shop/` (можно переопределить через `VITE_BASE`);
2. запускает приложение бэкенда на базе в памяти и сохраняет ответ каждого `GET` в `dist/demo-api/`;
3. копирует картинки товаров и категорий из `backend/public/` в `dist/`;
4. копирует `index.html` в `404.html`, чтобы прямые ссылки вроде `/products/12` открывали нужную страницу.

В демо-режиме приложение читает эти JSON-файлы и имитирует отправку форм без запроса. Скрипту нужны зависимости бэкенда (`npm install --prefix ../backend`).

## Структура

```
frontend/
├── index.html
├── vite.config.js           # базовый путь из VITE_BASE, порт 5173
├── eslint.config.js
├── scripts/build-demo.mjs   # статическое демо для GitHub Pages
└── src/
    ├── main.jsx             # роутер, Redux store, шрифты, глобальные стили
    ├── App.jsx              # каркас страницы и маршруты
    ├── pages/               # по папке на страницу
    ├── components/          # карточки, фильтры, пагинация, модалка, шапка, подвал, ui/
    ├── hooks/               # useCatalog, useProductFilters, usePageTitle
    ├── store/slices/        # products, categories, cart, notifications
    ├── config/api.js        # адрес API, демо-режим, getJson / postJson
    ├── utils/               # работа с ценой, правила форм
    └── styles/              # tokens.css, global.css
```

## Тесты

Автотестов у витрины нет, её проверяли вручную на десктопе (1440 px) и телефоне (390 px). `npm run lint` запускается при каждом пуше в `main` вместе с тестами бэкенда.
