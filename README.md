# Stellar Burgers — SPA для заказа бургеров

SPA-приложение «космической бургерной»: пользователь собирает бургер из ингредиентов, оформляет заказ, видит ленту заказов и историю своих заказов. Доступ к профилю, истории заказов и оформлению заказа — только для авторизованных пользователей.

Проект выполнен в рамках курса «Frontend-разработчик» Яндекс Практикума

## Стек технологий

- **Frontend:** React, TypeScript, React Router v6
- **Состояние:** Redux Toolkit, redux-thunk
- **Сборка:** Webpack 5
- **Качество кода:** ESLint, Prettier
- **Тестирование:** Jest, React Testing Library, Playwright
- **UI:** библиотека компонентов `@zlden/react-developer-burger-ui-components`
- **Документация компонентов:** Storybook

## Функциональность

- Роутинг на `react-router-dom`: 9 маршрутов, включая 3 защищённых, 3 модальных маршрута и страницу 404
- Авторизация и защищённые маршруты: редирект на `/login` и возврат на исходный URL
- Конструктор бургера: добавление и удаление ингредиентов, подсчёт стоимости
- Лента заказов (`/feed`) и история заказов (`/profile/orders`) с обновлением в реальном времени
- Редактирование профиля: подстановка данных, кнопки «Отмена» / «Сохранить», отправка изменений в API
- Модальные окна с прямым переходом по URL (`/ingredients/:id`, `/feed/:number`, `/profile/orders/:number`)

## Быстрый старт

### Системные требования

- Node.js 20
- npm

### Переменные окружения

Создай `.env` в корне проекта:

    BURGER_API_URL=https://norma.education-services.ru/api

### Установка и запуск

    npm install
    npm start

После запуска открой адрес, который выведет dev-сервер в терминале (обычно http://localhost:3000).

## Тесты

- **Юнит-тесты (Jest + React Testing Library):** редьюсеры слайсов `ingredients` и `burgerConstructor` — обработка экшенов, включая `pending` / `rejected` / `fulfilled` и неизвестный экшен.
- **Интеграционные тесты (Playwright):** страница конструктора бургера — перехват запроса ингредиентов (HAR-мок), добавление ингредиентов, работа модальных окон, создание заказа.

### Запуск тестов

    npm run test
    npm run test:watch
    npm run test:coverage
    npm run test:playwright
    npm run test:playwright-headed
    npm run test:playwright-ui

## Скрипты

| Скрипт | Что делает |
|---|---|
| `npm start` | Запуск dev-сервера Webpack |
| `npm run test` | Запуск юнит-тестов Jest |
| `npm run test:watch` | Jest в watch-режиме |
| `npm run test:coverage` | Покрытие тестами |
| `npm run test:playwright` | Запуск интеграционных тестов Playwright |
| `npm run test:playwright-ui` | Playwright в UI-режиме |
| `npm run lint` | Проверка ESLint |
| `npm run lint:fix` | Автоисправление lint-ошибок |
| `npm run format` | Форматирование через Prettier |
| `npm run storybook` | Запуск Storybook |
| `npm run build-storybook` | Сборка Storybook |

## Выводы

- Больше всего в проекте понравилось настраивать роутинг: реализовала 9 маршрутов, включая защищённые и модальные, прямой заход по URL и страницу 404.
- Получила опыт работы с Redux Toolkit и Thunk: глобальное состояние, запросы к API, лоадеры.
- Познакомилась с тестированием (Jest, Playwright); в планах — глубже разобраться в этой теме.

## Ссылки

- Репозиторий: https://github.com/KsuyVas/stellar-burgers
- Профиль: https://github.com/KsuyVas
