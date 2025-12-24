Основная логика CI/CD вынесена в Reusable Workflows этого репозитория.
Однако в каждом вызывающем репозитории всё равно необходим минимальный workflow, который принимает входные параметры и вызывает соответствующий Reusable Workflow.

Чтобы не дублировать такие workflow вручную в каждом репозитории, используются workflow templates на уровне GitHub Organization.

Официальная документация:
https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates

В GitHub организации необходимо создать репозиторий `.github` и директорию `workflow-templates` внутри него. Все описанные ниже файлы должны быть размещены в этой директории.

# Docker CI
docker-ci.yaml
```yaml
# docs: https://github.com/unikort/public-workflows/wiki/Docker-CI
name: "Docker CI"

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'tag (keep vX.Y.Z to auto-increase Z number)'
        required: true
        default: 'vX.Y.Z'
      environment:
        description: 'environment (ignore if CI_ variables are not used)'
        type: environment

jobs:
  call:
    uses: unikort/public-workflows/.github/workflows/docker-ci.yaml@master
```

docker-ci.properties.json
```json
{
    "name": "Docker CI",
    "description": "Docker CI workflow template.",
    "categories": [ "Dockerfile" ]
}
```

# Docker Сompose CD
docker-compose-cd.yaml
```yaml
# docs: https://github.com/unikort/public-workflows/wiki/Docker-Compose-CD
name: "Docker Compose CD"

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
  call:
    uses: unikort/public-workflows/.github/workflows/docker-compose-cd.yaml@master
    secrets:
      CD_SSH_KEY: ${{ secrets.CD_SSH_KEY }}
```

docker-compose-cd.properties.json
```json
{
    "name": "Docker Compose CD",
    "description": "Docker Compose CD workflow template.",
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