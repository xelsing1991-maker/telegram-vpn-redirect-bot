# Telegram VPN Redirect Bot

[multi_bot_redirect.py](multi_bot_redirect.py) запускает несколько Telegram-ботов из одного процесса. В ответ на `/start` бот отправляет приветствие и кнопки с одним адресом. Надпись основной кнопки выбирается случайно из `BUTTON_TEXT_VARIANTS`. Адрес задаётся в `REDIRECT_URL`.

## Установка в Windows

Понадобятся Python 3.10+ и [pyTelegramBotAPI 4.28.0](requirements.txt). В PowerShell для новой копии проекта выполните

```powershell
git clone https://github.com/xelsing1991-maker/telegram-vpn-redirect-bot.git
cd telegram-vpn-redirect-bot
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item bot_tokens.example.json bot_tokens.json
```

## Настройка

1. Получите токены у [BotFather](https://t.me/BotFather). В `bot_tokens.json` сохраните непустой JSON-массив строк по [примеру](bot_tokens.example.json). Для одного бота достаточно одного элемента.
2. В `multi_bot_redirect.py` задайте `REDIRECT_URL`, например `"https://example.com"`, и укажите числовые идентификаторы администраторов в `ADMIN_IDS`.
3. Проверьте тексты приветствия и кнопок. Запустите процесс из папки проекта.

```powershell
.\.venv\Scripts\python.exe multi_bot_redirect.py
```

Каждый токен обслуживается отдельным потоком с `infinity_polling`. Если список пуст, файл отсутствует или JSON не читается, скрипт запишет в файл встроенный список `BOT_TOKENS`. Перед редактированием сохраните резервную копию.

## Команды и статистика

| Команда | Действие |
| --- | --- |
| `/start` | Приветствие и URL-кнопки |
| `/stats` | Администратор видит данные текущего бота из `button_stats.json` |
| `/add <token>` | Проверка токена через `get_me`, сохранение и запрос на перезапуск службы `botvpnredirect` через systemd |

Кнопки ведут прямо на `REDIRECT_URL`. В обработчиках нет записи переходов в статистику. По выводу `/stats` нельзя определить, какая надпись получила больше кликов. Структуру данных показывает [button_stats.example.json](button_stats.example.json).

На Windows служба systemd отсутствует. Для добавления бота локально измените `bot_tokens.json` и заново запустите процесс. Не отправляйте токены в групповые чаты и не публикуйте файлы с токенами или идентификаторами пользователей.

## Лицензия

MIT License.
