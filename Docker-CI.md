**Docker CI reusable workflow** - переиспользуемый пайплайн, включающий следующие шаги:
1. Сборка Docker image
2. *Умное* тегирование образа ([SemVer](https://semver.org/))
3. Публикация Docker image в GitHub Container Registry

# Как использовать
## Референс пайплайна
Поместить этот файл в ***каждую ветку*** репозитория, откуда будет планироваться сборка.

**.github/workflows/docker-ci.yaml**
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
    secrets: inherit
```

## Переменные
[test](./Environments.md)

По стандарту, контекст сборки - `.` и докерфайл - `Dockerfile` в корне репозитория. Если необходимо переопределить эти значения, а также если требуется передать переменные окружения для сборки (`--build-arg`) - необходимо определить соответствующие переменные в GitHub Actions environments.

В репозитории идём в **Settings -> Environments -> New environment**. Создаём окружение (например, `production` или `development`) -> **Add environment variable**. (Окружения могут быть общими с Docker CD пайплайном)

_(optional)_ `CI_DOCKER_CONTEXT`: контекст сборки (e.g. src/). Default: `.`\
_(optional)_ `CI_DOCKERFILE`: путь до докерфайла (e.g. build/Dockerfile). Default: `Dockerfile`\
_(optional)_ `CI_BUILD_ARGS`: переменные окружения для сборки (значения, передаваемые с помощью `--build-arg`)

_Пример заполнения `CI_BUILD_ARGS`:_\
<img width="393" height="235" alt="image" src="https://github.com/user-attachments/assets/590ec8e4-557b-41da-8ee7-33fb4ecaadc4" />


# Пример запуска

## Версии
Для контроля версий релизов используется стандарт [*SemVer*](https://semver.org/). Тег версии выглядит как `vX.Y.Z-branch`, где X - мажорная версия, Y - минорная и Z - патч.

При этом разработчик выбирает только X, Y, Z. branch подставляется автоматически в пайплайне, чтобы не перепутать версии.

> Допустим, с `dev` был собран образ `:v1.2.3-dev`, тогда при следующей сборке в `master` тег будет уже `v1.2.4-master`

## Определение версии
Идём в раздел **Package**s на главной странице репозитория и смотрим последний выпущенный тег. Если это первый релиз и ещё не было выпущенных тегов - при автоматической подстановке `vX.Y.Z` выпустится тег `v0.0.1`

## Запуск пайплайна
Выбираем ветку и новый тег и запускаем пайплайн.

> Допустим, выбрана ветка `master` и тег `v1.2.3`.  Тогда итоговый образ будет иметь тег `:v1.2.3-master`.

Если в поле tag оставлен плейсхолдер `vX.Y.Z` - в новом теге будет увеличено число Z автоматически относительно старого.

> Допустим, последний тег - `v1.2.3-master`, в пайплайне выбрана ветка `dev` и тег `vX.Y.Z`. Тогда итоговый образ будет иметь тег `:v1.2.4-dev`

## GitGlow
flow релизов из разных веток может выглядеть примерно так:
```mermaid
---
config:
  gitGraph:
    mainBranchName: 'master'
    mainBranchOrder: 2
    showCommitLabel: false
---
gitGraph
  commit
  branch dev order: 3
  commit
  branch feature/1 order: 4
  commit
  commit
  checkout dev
  merge feature/1 tag: "CI: v1.0.0-dev"
  checkout master
  merge dev tag: "CI: v1.0.1-master"
  checkout dev
  branch feature/2 order: 5
  commit
  commit
  checkout dev
  merge feature/2 tag: "CI: v1.0.2-dev"
  commit type: REVERSE
  commit tag: "CI: v1.0.3-dev"
  checkout master
  merge dev tag: "CI: v1.1.0-master"
  branch hotfix order: 1
  commit
  checkout master
  merge hotfix tag: "CI: v1.1.1-master"
  checkout dev
  commit
```
Как видно, каждый следующий релиз имеет версию выше, чем предыдущий, таким образом сохраняется идентичная схема версионирования при релизах из разных веток.

При merge из dev в master, даже если образ, который будет выпускаться из master, идентичен предыдущему образу из dev, всё равно нужно собрать новый образ, т.к. мы не застрахованы от hotfix веток прямо в master или каких-то подобных оказий (которых быть не должно, но они всё равно всегда есть, так что master - не всегда точная копия последнего коммита в dev перед merge).
