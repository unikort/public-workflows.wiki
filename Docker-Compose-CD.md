**Docker Compose CD reusable workflow** - переиспользуемый пайплайн, включающий следующие шаги:
1. Отправка на сервер манифеста для Docker Compose
2. При необходимости отправка на сервер директории с дополнительными файлами
3. При необходимости динамическая подстановка версии docker образа
4. Запуск или перезапуск Docker Compose сервисов

# Как настроить
Добавить пайплайн в репозиторий в соответствии с [инструкцией](Import-workflow).

## Переменные
Создать окружение в соответствии с [инструкцией](Environments).

`CD_SERVER`: адрес сервера (DNS/IP). Сервер должен быть доступен для ранера (стоит учитывать при выборе ранера).\
`CD_COMPOSE_FILE`: путь до `.yaml` файла для docker compose.\
_(optional)_ `CD_VOLUMES_DIR`: путь к директории, которая будет скопирована на сервер рядом с compose файлом.\
_(optional)_ `CD_SSH_USER`: user to connect under.  Default: `worker`\
_(optional)_ `CD_SSH_OPTS`: additional SSH options. Default: `-o StrictHostKeyChecking=no`
<!-- _(optional)_ `CD_RUNNER`:      Actions runner to use.  Default: "self-hosted" -->

## Секреты
> [!IMPORTANT]
> Секреты должны храниться на уровне репозитория, **не** в environent.

`CD_SSH_KEY`: приватный SSH ключ.