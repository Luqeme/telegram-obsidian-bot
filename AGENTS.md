# AGENTS.md

Проект **«Обсидиан»** (`telegram-obsidian-bot`): Telegram-бот, который превращает голос/текст в заметки Obsidian и ведёт задачи и деньги.

Трекер уколов (`shot-bot`) — отдельный проект в `C:\Users\kozhi\Projects\shot-bot`; его файлы и сервер сюда не относятся.

## Сервер

- SSH-алиас: `lq.fin` (`193.124.183.149`, пользователь `root`, ключ `~/.ssh/lq.fin`).
- Прямой `ssh lq.fin` может не проходить из-за fail2ban — рабочий вариант: `ssh -J peptracker lq.fin`.
- Путь: `/opt/telegram-obsidian-bot`, пользователь сервиса `obsidianbot`, сервис `telegram-obsidian-bot`.

## Деплой

```bash
ssh -J peptracker lq.fin "cd /opt/telegram-obsidian-bot && sudo -u obsidianbot git pull && sudo systemctl restart telegram-obsidian-bot"
```

Логи:

```bash
ssh -J peptracker lq.fin "journalctl -u telegram-obsidian-bot -n 50 --no-pager"
```
