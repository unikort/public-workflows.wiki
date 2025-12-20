```yaml
name: "Docker Compose CD"

on:
  workflow_dispatch:
    inputs:
      environment:
        type: environment
        required: true
      image_tag:
        description: "${IMAGE_TAG}. ignore if version hardcoded"
        default: "vX.Y.Z-master"
      runner:
        description: "runner: self-hosted (with access to isolated network) or ubuntu-latest (external)"
        default: "self-hosted"

jobs:
  call-reusable-workflow:
    uses: unikort/public-workflows/.github/workflows/docker-cd.yaml@master
    secrets: inherit
```