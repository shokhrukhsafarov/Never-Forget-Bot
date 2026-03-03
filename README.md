# NeverForget Bot

A Telegram reminder bot built in C++ as part of the Yandex Backend School (ШБР) program.

## What it does

Send a message like "remind me to call mom tomorrow at 6pm" and the bot will parse it and send you a notification at the right time. Supports both absolute and relative time expressions in Russian.

## Stack

- C++ with [tgbot-cpp](https://github.com/reo7sp/tgbot-cpp)
- PostgreSQL
- Docker / docker-compose

## Running

1. Copy `.env.example` to `.env` and fill in the values:
   ```
   TOKEN=<telegram bot token>
   POSTGRES_HOST=postgres
   POSTGRES_PORT=5432
   POSTGRES_DB=neverforget
   POSTGRES_USER=...
   POSTGRES_PASSWORD=...
   ```

2. Start:
   ```
   docker-compose up --build
   ```

## Commands

| Command | Description |
|---|---|
| `/start` | Register and get a welcome message |
| `/help` | Show usage instructions |
| `/upcoming_events` | List your upcoming reminders |
| `/change_timezone` | Update your timezone |
