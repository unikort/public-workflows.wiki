**NodeJS Yandex S3** - reusable workflow, включающий следующие шаги:

1. Сборка NodeJS фронтенда.
2. Запуск линтера и тестов (опционально).
3. Деплой статики в [Yandex Cloud Object Storage](https://yandex.cloud/ru/docs/storage/operations/hosting/setup).

# Как настроить
Добавить пайплайн в репозиторий в соответствии с [инструкцией](Import-workflow).

## Переменные и секреты
### Секреты (repository-wide)

`S3_SECRET_ACCESS_KEY`: секретный ключ

### Переменные (repository-wide)

`S3_ACCESS_KEY_ID`: идентификатор ключа

### Переменные ([deployment environments](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments))
Создать окружение в соответствии с [инструкцией](Environments).

`NODE_VERSION`: версия NodeJS (e.g. 25)\
`INSTALL_COMMAND`: команда для установки зависимостей (e.g. yarn install)\
`BUILD_COMMAND`: команда для сборки статики (e.g. yarn run build:dev)\
`DIST_PATH`: путь до директории с артефактами сборки (e.g. ./dist)\
`S3_BUCKET`: имя S3 бакета\
_(optional)_ `LINT_COMMAND`: команда для запуска линтера (e.g. npm run lint)

> [!CAUTION]
> Обязательно используйте **Security Policy** для окружений, связанных с этим пайплайном, иначе когда-то на прод выкатится фронтенд из dev ветки.

# Как использовать
Repository -> Actions -> Pipeline -> Run workflow

<img width="329" height="244" alt="image" src="https://github.com/user-attachments/assets/eb13aad4-7cb0-4ff4-9cc9-4f395839d365" />
