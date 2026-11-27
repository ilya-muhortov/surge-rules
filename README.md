# Правила Surge

Наборы правил из профиля Surge для политики `Belgium`. Домены распределены по файлам `ai.list`, `development.list`, `services.list` и `payments.list`. В `applications.list` лежат правила `PROCESS-NAME` для macOS. Некоторые пути в нём зависят от имени пользователя и версий приложений.

## Подключение на Mac

В секции `[Rule]` профиля замените перенесённые правила на строки ниже. Политика `Belgium` должна быть определена в профиле. Строку `FINAL,DIRECT` оставьте последней.

```ini
[Rule]
RULE-SET,/Users/ilya/Projects/surge-rules/rules/ai.list,Belgium
RULE-SET,/Users/ilya/Projects/surge-rules/rules/development.list,Belgium
RULE-SET,/Users/ilya/Projects/surge-rules/rules/services.list,Belgium
RULE-SET,/Users/ilya/Projects/surge-rules/rules/payments.list,Belgium
RULE-SET,/Users/ilya/Projects/surge-rules/rules/applications.list,Belgium
FINAL,DIRECT
```

После изменения файлов перезагрузите профиль Surge.

## Подключение через Forgejo

Для удалённого репозитория замените локальные пути на HTTPS-адреса исходных `.list`-файлов. Surge должен иметь доступ к этим адресам без входа через веб-интерфейс. Параметр `update-interval=300` задаёт интервал обновления в пять минут.

```ini
RULE-SET,https://git.example.org/ilya/surge-rules/raw/branch/main/rules/ai.list,Belgium,update-interval=300
```

[Документация Surge по RULE-SET](https://manual.nssurge.com/rules/ruleset.html)
