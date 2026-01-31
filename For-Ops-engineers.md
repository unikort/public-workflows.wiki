Основная логика CI/CD вынесена в Reusable Workflows этого репозитория.
Однако в каждом вызывающем репозитории всё равно необходим минимальный workflow, который принимает входные параметры и вызывает соответствующий Reusable Workflow.

Чтобы не дублировать такие workflow вручную в каждом репозитории, используются workflow templates на уровне GitHub Organization.

Официальная документация:
https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates

В GitHub организации необходимо создать репозиторий `.github` и директорию `workflow-templates` внутри него. Все описанные ниже файлы должны быть размещены в этой директории.

# Docker CI (/CD)
docker-ci-cd.yaml
```yaml
# docs: https://github.com/unikort/public-workflows/wiki/Docker-CI
# docs: https://github.com/unikort/public-workflows/wiki/Docker-Compose-CD
name: "docker CI (/CD)"

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'tag (keep vX.Y.Z to auto-increase Z number)'
        required: true
        default: 'vX.Y.Z'
      confirm_deploy:
        description: 'Deploy after build'
        type: boolean
      environment:
        type: environment

jobs:
  call-ci:
    uses: unikort/public-workflows/.github/workflows/docker-ci.yaml@master

  call-cd:
    if: inputs.confirm_deploy
    needs: call-ci
    uses: unikort/public-workflows/.github/workflows/docker-compose-cd.yaml@master
    secrets:
      CD_SSH_KEY: ${{ secrets.CD_SSH_KEY }}
    with:
      image_tag: ${{ needs.call-ci.outputs.version }}
```

docker-ci-cd.properties.json
```json
{
    "name": "Docker CI (/CD)",
    "description": "Сборка, публикация и опциональный деплой docker образа",
    "categories": [ "Dockerfile" ]
}
```

# Docker Сompose CD
docker-compose-cd.yaml
```yaml
# docs: https://github.com/unikort/public-workflows/wiki/Docker-Compose-CD
name: "docker compose CD"

on:
  workflow_dispatch:
    inputs:
      environment:
        type: environment
        required: true
      image_tag:
        description: "IMAGE_TAG (ignore if version hardcoded)"
        default: "vX.Y.Z-master"

jobs:
  call-cd:
    uses: unikort/public-workflows/.github/workflows/docker-compose-cd.yaml@master
    secrets:
      CD_SSH_KEY: ${{ secrets.CD_SSH_KEY }}
    with:
      image_tag: ${{ inputs.image_tag }}
```

docker-compose-cd.properties.json
```json
{
    "name": "Docker Compose CD",
    "description": "Деплой docker compose сервиса с возможностью выбора конкретного тега",
    "categories": [ "deployment" ]
}
```

# NodeJS Yandex S3
nodejs-yandex-s3.yaml
```yaml
# docs: https://github.com/unikort/public-workflows/wiki/NodeJS-Yandex-S3
name: "NodeJS Yandex S3"

on:
  workflow_dispatch:
    inputs:
      environment:
        type: environment
        required: true

jobs:
  call:
    uses: unikort/public-workflows/.github/workflows/nodejs-yandex-s3.yaml@master
    secrets:
      S3_SECRET_ACCESS_KEY: ${{ secrets.S3_SECRET_ACCESS_KEY }}
```

nodejs-yandex-s3.properties.json
```json
{
    "name": "NodeJS Yandex S3",
    "description": "NodeJS Yandex S3 workflow template.",
    "categories": [ "JavaScript" ]
}
```