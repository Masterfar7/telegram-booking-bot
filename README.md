<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0F766E,100:22C55E&amp;height=180&amp;section=header&amp;text=Telegram%20Booking%20Bot&amp;fontSize=38&amp;fontColor=ffffff&amp;fontAlignY=38" alt="" width="100%" />

  <h1>Telegram Booking Bot</h1>
  <p>Онлайн-запись на услуги прямо в Telegram.</p>

  <p>
    <img src="https://img.shields.io/badge/Python-0F766E?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/aiogram-22C55E?style=for-the-badge&amp;logo=aiogram&amp;logoColor=white" alt="aiogram" />
    <img src="https://img.shields.io/badge/SQLite-0F766E?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite" />
    <img src="https://img.shields.io/badge/pytest-22C55E?style=for-the-badge&amp;logo=pytest&amp;logoColor=white" alt="pytest" />
  </p>
</div>

## 👀 Обзор

<div align="center">
  <img src="deploy/cover-booking-bot.png" alt="Telegram Booking Bot — превью проекта" width="960" />
</div>

## ✨ Возможности

| Для клиента | Для владельца |
| --- | --- |
| Выбор услуги, даты и свободного времени | Рабочие дни, часы, длительность и стоимость услуг в `config.json` |
| Просмотр и отмена своих записей | Уведомления о записях и просмотр расписания через `/today` и `/week` |
| Напоминания и интерфейс на украинском и английском | Настройки часового пояса, глубины записи и шага слотов |

## 🚀 Быстрый старт

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

В PowerShell активируйте окружение командой `.\.venv\Scripts\Activate.ps1` и скопируйте шаблон командой `Copy-Item .env.example .env`.

Укажите `BOT_TOKEN` и Telegram ID администраторов в `ADMIN_IDS`. Настройте услуги в `config.json`, затем запустите бота.

```bash
python -m bot
```

## 🗂️ Структура

| Путь | Что внутри |
| --- | --- |
| `bot/` | Диалог записи, расчёт слотов, SQLite и напоминания |
| `config.json` | Услуги, цены, рабочие часы и часовой пояс |
| `tests/` | Проверки слотов и сценария записи |
| `deploy/` | Пример службы systemd и обложка |
