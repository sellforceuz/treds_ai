# 🚀 SellForce AI Backend — Инструкция по запуску

## Что это

Node.js сервер который работает 24/7 и:
- Автоматически публикует посты по расписанию (каждую минуту проверяет очередь)
- Публикует в Telegram каналы и Threads аккаунты
- Синхронизирует аналитику каждые 6 часов
- Генерирует контент через Claude AI
- Хранит всё в SQLite базе данных

---

## Шаг 1 — Подготовка Telegram бота (5 минут)

1. Открой Telegram → найди **@BotFather**
2. Отправь `/newbot`
3. Введи название: `SellForce AI`
4. Введи username: `sellforce_ai_bot` (или любой свободный)
5. **Скопируй токен** — выглядит так: `7123456789:AAFxxxxx`

**Добавь бота в каждый канал:**
1. Открой канал → Настройки → Администраторы → Добавить
2. Найди своего бота, дай права на **публикацию сообщений**
3. Повтори для всех 3 каналов

**Узнай Chat ID каналов:**
1. Перешли любое сообщение из канала боту **@userinfobot**
2. Он покажет `id: -1001234567890` — это и есть chat_id
3. Запиши для каждого из 3 каналов

---

## Шаг 2 — Деплой на Railway (10 минут, бесплатно первый месяц)

1. Зайди на **railway.app** → Sign in with GitHub
2. **New Project** → **Deploy from GitHub repo**
3. Загрузи папку `sellforce-backend` на GitHub (или используй Railway CLI)
4. Railway автоматически определит Node.js проект

**Альтернатива — Railway CLI:**
```bash
npm install -g @railway/cli
railway login
cd sellforce-backend
railway init
railway up
```

---

## Шаг 3 — Настройка переменных окружения

В Railway → твой проект → **Variables** → добавь:

```
ANTHROPIC_API_KEY=sk-ant-xxxxxxxx    ← с console.anthropic.com
TG_BOT_TOKEN=7123456789:AAFxxxxx     ← от @BotFather
TG_CHANNEL_PERSONAL=-1001234567890   ← chat_id канала @amir_muhtarov_
TG_CHANNEL_CRM=-1001234567891        ← chat_id канала @sellforce_uz_
TG_CHANNEL_ACADEMY=-1001234567892    ← chat_id канала @sellforce_uz
PORT=3001
```

После сохранения Railway автоматически перезапустит сервер.

---

## Шаг 4 — Проверка что всё работает

Открой URL твоего Railway проекта + `/health`:
```
https://your-project.railway.app/health
```

Должно вернуть:
```json
{"ok": true, "time": "2025-03-17T...", "uptime": 42}
```

Проверь статус подключений:
```
https://your-project.railway.app/api/status
```

---

## Шаг 5 — Подключить фронтенд к бэкенду

В файле фронтенда (React) замени:
```js
const API_URL = "https://your-project.railway.app";
```

Теперь все запросы на создание постов, генерацию и аналитику идут на реальный сервер.

---

## API Эндпоинты

| Метод | URL | Что делает |
|-------|-----|------------|
| GET | /api/posts | Список всех постов |
| POST | /api/posts | Создать запланированный пост |
| DELETE | /api/posts/:id | Удалить пост |
| POST | /api/posts/:id/publish | Опубликовать немедленно |
| POST | /api/generate | AI генерация поста |
| GET | /api/analytics | Аналитика по аккаунтам |
| GET | /api/status | Статус всех подключений |
| GET | /api/log | Лог публикаций |
| POST | /api/test/telegram | Тест Telegram |

---

## Пример создания поста через API

```bash
curl -X POST https://your-project.railway.app/api/posts \
  -H "Content-Type: application/json" \
  -d '{
    "account_id": "personal",
    "text": "Текст поста",
    "platforms": ["telegram", "threads"],
    "cross_accounts": [],
    "scheduled_at": "2025-03-17T10:00:00"
  }'
```

---

## Threads API (дополнительно, сложнее)

1. Зайди на **developers.facebook.com**
2. Создай приложение → тип "Бизнес"
3. Добавь продукт **Threads API**
4. Пройди OAuth для каждого аккаунта
5. Добавь токены в Railway Variables:
   ```
   THREADS_APP_ID=...
   THREADS_TOKEN_PERSONAL=EAAxxxxx
   THREADS_USER_ID_PERSONAL=123456789
   ```

---

## Стоимость

| Сервис | Цена |
|--------|------|
| Railway хостинг | ~$5/мес |
| Anthropic API (генерация) | ~$1-3/мес при 100 постах |
| Telegram Bot API | Бесплатно |
| Threads API | Бесплатно |
| **Итого** | **~$6-8/мес** |

---

## Поддержка

Если что-то не работает — проверь:
1. `GET /health` — сервер живой?
2. `GET /api/status` — токены настроены?
3. `GET /api/log` — что пишет в логах?
