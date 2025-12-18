
## CI Pipeline reference
**.github/workflows/docker-ci.yaml**
```yaml
# docs: https://github.com/unikort/public-workflows/wiki/Docker-CI
name: "docker CI"

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'tag (оставь vX.Y.Z, чтобы автоматически увеличить номер патча (Z) )'
        required: true
        default: 'vX.Y.Z'
      environment:
        description: 'environment (ignore if CI_ variables are not used)'
        type: environment

jobs:
  call-reusable-workflow:
    uses: unikort/public-workflows/.github/workflows/docker-ci.yaml@master
    secrets: inherit
```