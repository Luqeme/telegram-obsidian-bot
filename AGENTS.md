# AGENTS.md

Проект **«Обсидиан»** (`telegram-obsidian-bot`): Telegram-бот, который превращает голос/текст в заметки Obsidian и ведёт задачи и деньги.

Трекер уколов (`shot-bot`) — отдельный проект в `C:\Users\kozhi\Projects\shot-bot`; его файлы и сервер сюда не относятся.

## Сервер

- Хост: `150.237.71.156` (Ubuntu 24.04, Нидерланды), пользователь `root`, вход по паролю (SSH-ключ пока не настроен).
- Путь: `/opt/telegram-obsidian-bot`, пользователь сервиса `obsidianbot`, сервис `telegram-obsidian-bot`.
- Старый сервер `lq.fin` (`193.124.183.149`) удалён — не использовать.
- Дашборд Mini App (`dashboard/`) на сервере не развёрнут, `DASHBOARD_URL` не задан.

## Деплой

```bash
ssh root@150.237.71.156 "cd /opt/telegram-obsidian-bot && sudo -u obsidianbot git pull && sudo systemctl restart telegram-obsidian-bot"
```

Логи:

```bash
ssh root@150.237.71.156 "journalctl -u telegram-obsidian-bot -n 50 --no-pager"
```
