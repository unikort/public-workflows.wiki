**Docker Compose CD reusable workflow** - переиспользуемый пайплайн, включающий следующие шаги:
1. Отправка на сервер манифеста для Docker Compose
2. При необходимости отправка на сервер директории с дополнительными файлами
3. При необходимости динамическая подстановка версии docker образа
4. Запуск или перезапуск Docker Compose сервисов

# Как настроить
Добавить пайплайн в репозиторий в соответствии с [инструкцией](Import-workflow).

## Переменные и секреты
### Секреты (repository-wide)

`CD_SSH_KEY`: приватный SSH ключ.

### Переменные (repository-wide)
_(optional)_ `CD_RUNNER`: GitHub Actions runner to use (`self-hosed`/`ubuntu-latest`). Default: `self-hosted`

### Переменные ([deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments))
Создать окружение в соответствии с [инструкцией](Environments).

`CD_SERVER`: адрес сервера (DNS/IP). Сервер должен быть доступен для ранера (стоит учитывать при выборе ранера).\
`CD_COMPOSE_FILE`: путь до `.yaml` файла для docker compose.\
_(optional)_ `CD_VOLUMES_DIR`: путь к директории, которая будет скопирована на сервер рядом с compose файлом. При каждом деплое эта директория приводится к виду, в котором она находится в репозитории, так что она не предназначена для записи туда чего-то в рантайме. Она нужна для статичных конфигов и импортируемых файлов.\
_(optional)_ `CD_SSH_USER`: user to connect under.  Default: `worker`\
_(optional)_ `CD_SSH_OPTS`: additional SSH options. Default: `-o StrictHostKeyChecking=no`
<!-- _(optional)_ `CD_RUNNER`:      Actions runner to use.  Default: "self-hosted" -->

# Как использовать
<img width="323" height="324" alt="image" src="https://github.com/user-attachments/assets/3abb511a-0aff-47dd-a441-f959f5ab26ac" />

`Branch`: выбранная ветка должна содержать `.yaml` для docker compose в актуальном виде.

`IMAGE_TAG`: эта переменная будет подставлена в compose файл на место конструкции `${IMAGE_TAG}` *(например, `image: repo/backend:${IMAGE_TAG}`)*. Это позволяет динамически подставлять версию образа без необходимости хардкодить её в compose.yaml. Если такая конструкция не используется - можно проигнорировать эту переменную, она никуда не подставится.

Посмотреть существующие теги можно в разделе **Packages** на главной странице репозитория.