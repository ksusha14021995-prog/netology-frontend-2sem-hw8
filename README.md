---
title: HW8 — Тестирование. Jest + React Testing Library
course: Netology BHEMBD-25-OFRR-2 — Основы frontend-разработки
homework: 8
task_url: https://netology.ru/profile/program/bhembd-25-ofrr-2/lessons/569343/lesson_items/3269131
tech_stack: [Vite, React 18, JavaScript, Jest, React Testing Library, Context+useReducer, React Router 6]
---

# HW8 — Тестирование GigaChat-чата

Полное приложение HW6 + покрытие тестами: юнит-тесты на reducer, компонентные тесты через RTL, тесты персистентности с моком localStorage.

## Запуск

```bash
npm install
npm test                  # Jest
npm test -- --coverage    # с отчётом покрытия
npm run dev               # http://localhost:5173
npm run build
```

## Что покрыто тестами

### `src/store/__tests__/chatReducer.test.js` — юнит-тесты reducer
- `CREATE_CHAT` создаёт чат с уникальным id и делает его активным.
- `DELETE_CHAT` удаляет чат, сбрасывает `activeChatId` если активный.
- `RENAME_CHAT` меняет название.
- `ADD_MESSAGE` добавляет в конец массива (новое сообщение последнее).
- `ADD_MESSAGE` первого user-сообщения автогенерирует title.
- `ADD_MESSAGE` длинного сообщения обрезает title до 40 + `…`.
- `UPDATE_MESSAGE` меняет content по id.
- `HYDRATE` заменяет state целиком.

### `src/components/__tests__/InputArea.test.jsx`
- Кнопка `Отправить` `disabled` при пустом вводе.
- Кнопка `disabled` при вводе из одних пробелов.
- Клик на `Отправить` вызывает `onSend` с текстом.
- Enter с непустым вводом вызывает `onSend`.
- Shift+Enter НЕ отправляет.
- `isLoading=true` → отображается `Стоп` вместо `Отправить`, клик вызывает `onStop`.

### `src/components/__tests__/Message.test.jsx`
- `variant="user"` — нет кнопки «Копировать».
- `variant="assistant"` — есть кнопка «Копировать», клик вызывает `navigator.clipboard.writeText` с content.
- После клика на 2 сек. появляется «Скопировано».

### `src/components/__tests__/Sidebar.test.jsx`
- При пустом поиске показаны все чаты.
- При вводе фильтрует по названию.
- Клик на «Удалить» вызывает `window.confirm` и при `OK` — `onDeleteChat`.

### `src/store/__tests__/persistence.test.js` — localStorage
- Изменение state записывается в localStorage (мок через `jest.spyOn`).
- Восстановление из valid JSON.
- Битый JSON в localStorage → приложение не падает, использует initialState.

### Технические детали
- Тестовый фреймворк — Jest 29 + jsdom.
- React Testing Library + `@testing-library/jest-dom`.
- `react-markdown` мокируется через `jest.mock` (ESM-only пакет).
- `react-router-dom` `useNavigate`/`useParams` мокируются там, где нужны.
- GigaChat API НЕ вызывается в тестах (`jest.mock('../../api/gigachat.js')`).

## Чек-лист самопроверки

- [x] Тестовое окружение настроено, `npm test` запускается без ошибок.
- [x] Юнит-тесты на reducer.
- [x] Компонентные тесты на InputArea / Message / Sidebar.
- [x] localStorage замокирован, тесты на персистентность проходят.
- [x] Все тесты проходят.
- [x] README описывает, что покрыто.
