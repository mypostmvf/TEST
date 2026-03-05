---
name: WhatsApp Bot Plan
overview: Создание WhatsApp-бота для массажного кабинета на базе официального WhatsApp Cloud API (бесплатно до 1000 диалогов/мес), с Node.js сервером на бесплатном хостинге Render.com, интерактивным меню услуг и интеграцией с Dikidi для записи.
todos:
  - id: init-project
    content: Инициализация Node.js проекта (package.json, структура папок, конфигурация)
    status: pending
  - id: webhook-server
    content: Создание Express-сервера с webhook endpoints (GET для верификации, POST для приёма сообщений)
    status: pending
  - id: whatsapp-api-service
    content: Сервис для отправки сообщений через WhatsApp Cloud API (текст, кнопки, списки)
    status: pending
  - id: message-handler
    content: Обработчик входящих сообщений с роутингом по типу
    status: pending
  - id: interactive-menu
    content: Интерактивное меню с кнопками (услуги, запись, адрес, FAQ)
    status: pending
  - id: business-config
    content: JSON-конфигурация с данными бизнеса (услуги, цены, адрес, FAQ)
    status: pending
  - id: dikidi-booking
    content: Обработчик записи с ссылкой на Dikidi
    status: pending
  - id: ai-handler
    content: AI-ассистент на базе OpenAI для свободных вопросов (опционально)
    status: pending
  - id: reminders
    content: Сервис напоминаний о записи
    status: pending
  - id: deploy-config
    content: Конфигурация деплоя для Render.com + README с инструкциями
    status: pending
isProject: false
---

# WhatsApp-бот для массажного кабинета

## Архитектура

```mermaid
flowchart LR
    Client["Клиент в WhatsApp"] -->|сообщение| Meta["Meta Cloud API"]
    Meta -->|webhook| Server["Node.js сервер на Render.com"]
    Server -->|ответ| Meta
    Server -->|данные| DB["Supabase (БД)"]
    Server -->|"AI ответы (опц.)"| AI["OpenAI API"]
    Server -->|"ссылка на запись"| Dikidi["Dikidi"]
```



## Что будет делать бот

1. **Приветствие и меню** -- при первом сообщении бот отправляет интерактивное меню с кнопками
2. **Услуги и цены** -- отправляет прайс-лист с описанием каждой услуги
3. **Запись на приём** -- отправляет ссылку на онлайн-запись в Dikidi (`dikidi.net/ваш_профиль`)
4. **Адрес и график** -- отправляет адрес, время работы, ссылку на карту
5. **FAQ** -- отвечает на частые вопросы (подготовка к процедуре, противопоказания и т.д.)
6. **AI-ассистент** (опционально) -- если клиент пишет свободным текстом, AI отвечает в контексте вашего бизнеса
7. **Напоминания** -- отправка напоминаний о записи за день до визита

## Технологический стек

- **WhatsApp Cloud API** -- официальный API от Meta, бесплатно до 1000 сервисных диалогов/мес
- **Node.js + Express** -- сервер для обработки webhook-запросов
- **Supabase** -- бесплатная PostgreSQL база данных (хранение FAQ, логов, напоминаний)
- **Render.com** -- бесплатный хостинг для Node.js сервера
- **OpenAI API** (опционально) -- для AI-ответов на свободные вопросы

## ВАШИ шаги (что нужно сделать вам)

### Шаг 1: Создать Meta Business аккаунт

- Перейти на [business.facebook.com](https://business.facebook.com) и создать бизнес-аккаунт (если ещё нет)
- Это бесплатно, потребуется Facebook-аккаунт

### Шаг 2: Создать приложение в Meta Developer Portal

- Перейти на [developers.facebook.com](https://developers.facebook.com)
- Нажать "Create App" -> выбрать тип "Business" -> дать имя (например, "Массажный бот")
- В приложении добавить продукт "WhatsApp"

### Шаг 3: Получить API-ключи

- В разделе WhatsApp -> API Setup скопировать:
  - **Phone Number ID**
  - **WhatsApp Business Account ID**
  - **Temporary Access Token** (позже заменим на постоянный)

### Шаг 4: Создать аккаунт на Render.com

- Зарегистрироваться на [render.com](https://render.com) (бесплатно, можно через GitHub)

### Шаг 5: Создать аккаунт на Supabase

- Зарегистрироваться на [supabase.com](https://supabase.com) (бесплатно)
- Создать новый проект, скопировать URL и API-ключ

### Шаг 6: Предоставить информацию о бизнесе

- Список услуг с ценами и длительностью
- Адрес кабинета
- График работы
- Ссылку на Dikidi-профиль для записи
- Частые вопросы и ответы (FAQ)
- Имена мастеров (если хотите, чтобы бот упоминал)

### Шаг 7: Настроить webhook (с моей помощью)

- После деплоя сервера -- вставить URL webhook в настройках Meta Developer Portal

## МОИ шаги (что я напишу в коде)

### Шаг 1: Инициализация проекта

- Создать Node.js проект с Express
- Настроить `package.json`, `.env.example`, `.gitignore`
- Файлы: `src/index.js`, `src/config.js`

### Шаг 2: Webhook-сервер

- Endpoint `GET /webhook` -- верификация webhook (Meta отправляет challenge)
- Endpoint `POST /webhook` -- приём входящих сообщений
- Файл: `src/routes/webhook.js`

### Шаг 3: Обработка сообщений

- Парсинг входящих сообщений (текст, нажатие кнопок)
- Роутинг по типу сообщения
- Файл: `src/handlers/messageHandler.js`

### Шаг 4: Интерактивное меню

- Главное меню с кнопками: "Услуги и цены", "Записаться", "Адрес и график", "Частые вопросы"
- Подменю для каждого раздела
- Файл: `src/handlers/menuHandler.js`

### Шаг 5: Контент бизнеса

- Конфигурационный файл с услугами, ценами, адресом, FAQ
- Легко редактируемый формат (JSON)
- Файл: `src/data/businessConfig.json`

### Шаг 6: Интеграция с Dikidi

- Формирование ссылки на онлайн-запись
- Файл: `src/handlers/bookingHandler.js`

### Шаг 7: AI-ассистент (опционально)

- Интеграция с OpenAI для ответов на свободные вопросы
- Системный промпт с контекстом вашего бизнеса
- Файл: `src/handlers/aiHandler.js`

### Шаг 8: Напоминания

- Механизм отправки напоминаний (cron-задача)
- Файл: `src/services/reminderService.js`

### Шаг 9: Деплой

- Конфигурация для Render.com (`render.yaml`)
- Документация по настройке в `README.md`

## Структура проекта

```
whatsapp-bot/
  src/
    index.js                  -- точка входа
    config.js                 -- конфигурация (env-переменные)
    routes/
      webhook.js              -- webhook endpoints
    handlers/
      messageHandler.js       -- роутинг сообщений
      menuHandler.js          -- интерактивное меню
      bookingHandler.js       -- запись через Dikidi
      aiHandler.js            -- AI-ассистент
    services/
      whatsappApi.js          -- отправка сообщений через API
      reminderService.js      -- напоминания
    data/
      businessConfig.json     -- данные о бизнесе (услуги, цены, FAQ)
  .env.example
  .gitignore
  package.json
  render.yaml
  README.md
```

## Ограничения бесплатного тарифа

- **WhatsApp Cloud API**: бесплатно первые 1000 сервисных (user-initiated) диалогов/мес. Для вас с ~100 записями/мес этого более чем достаточно
- **Render.com Free**: сервер "засыпает" после 15 мин неактивности, первый запрос после сна занимает ~30 сек. Для малого бизнеса это приемлемо
- **Supabase Free**: 500 МБ БД, 50 000 запросов/мес -- более чем достаточно

