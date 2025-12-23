[**GitHub Actions Environments**](https://docs.github.com/en/actions/concepts/workflows-and-actions/deployment-environments) - способ переопределять переменные для CI/CD пайплайнов в разных средах.

## Нейминг и концепции
Название среды должно быть ёмким им понятным. Оно может содержать окружение (`production`/`development`), название ветки (`master`/`dev`), эндпоинт (`app.example.org`/`app-dev.example.org`) или сервер (`docker.prod.example.org`/`docker.dev.example.org`).

Примеры:

<img width="407" alt="image" src="https://github.com/user-attachments/assets/ab200668-ebdd-4aa8-92b7-f3cfd129fb52" />
<img width="407" alt="image" src="https://github.com/user-attachments/assets/33f5f89a-a169-45a0-9753-2462f2aea43a" />
<img width="407" alt="image" src="https://github.com/user-attachments/assets/70cacece-6cb8-43b6-8302-36efe3e52fe6" />

Если в репозитории есть несколько пайплайнов, использующих окружения, то нормальной практикой будет делать окружения, включающие в себя переменные для разных пайплайнов.

## Создание окружения
**Repository** -> **Setting** -> **Environments** -> **New environment**


## Security Policy
На странице environment'а в самом верху есть настройка Security Policy:

<img width="789" height="285" alt="image" src="https://github.com/user-attachments/assets/1582aa46-6828-4754-ad1e-4d56b5a87177" />

Выбираем *Selected branches and tags*, потом *Add deployment branch or tag rule*

Тут нужно указать, из каких веток можно запускать пайплайн для этой среды. Можно указывать паттерн, например, `ref*` для всех веток, начинающихся на `ref`.

# Repository-wide переменные
Переменные из environments имеют более высокий приоритет, чем Repository-wide переменные, но в некоторых случаях нужно определять переменные на уровне репозитория (например, `CD_RUNNER` в **Docker Compose CD**). Делается это в **Repository** -> **Settings** -> **Secrets and variables** -> **Actions**.