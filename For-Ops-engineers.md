Основная логика CI/CD описана в Reusable Workflows в этом репозитории, но для вызова Reusable Workflows в вызывающих репозиториях всё равно нужно иметь небольшие пайплайны, которые принимают input и вызывают основные Reusable Workflows.

Чтобы не приходилось копипастить их руками в каждый репозиторий - нужно создать workflow templates на уровне GitHub Organization.

[Официальная документация](https://docs.github.com/en/actions/how-tos/reuse-automations/create-workflow-templates)

Всё сводится к тому, что нужно репозиторий .github и директорию workflow-templates в нём. Все файлы, описанные ниже, нужно скопировать туда.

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
  call-reusable-workflow:
    uses: unikort/public-workflows/.github/workflows/docker-ci.yaml@master
```

docker-ci.properties.json
```json
{
    "name": "Docker CI",
    "description": "Docker CI workflow template.",
    "categories": [
        "continuous-integration",
        "Dockerfile"
    ],
    "filePatterns": [
        "Dockerfile",
    ]
}
```