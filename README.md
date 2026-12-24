# SGATE Runtime

Контейнер SGATE для пайплайнов CI/CD. Один образ на все проверки: при старте
он берёт конфигурацию проекта из SaaS по `SGATE_TOKEN`, затем запускает
собранные внутри бинари (`sgate`, `guardrail`, `deps`, `sgatedast`) и
возвращает результат в SaaS.

Исходники, сборка образа и тесты живут в приватном репозитории
`sarnas-it/sgate`. Здесь — витрина: как подключить контейнер и что в нём есть.

## Образ

```
ghcr.io/sarnas-it/sgate:<version>
ghcr.io/sarnas-it/sgate:latest
ghcr.io/sarnas-it/sgate@sha256:<digest>
```

Пакет в GitHub Container Registry публичный — скачивать можно без
аутентификации. Для воспроизводимых пайплайнов указывайте версию или digest.

## Что делает контейнер

1. **Конфигурация из SaaS.** По `SGATE_TOKEN` (открытый идентификатор проекта)
   и подписи запроса (`SGATE_SECRET`) контейнер запрашивает
   `GET <SGATE_URL>/api/v1/config` и получает политику проекта: что блокировать
   и что предупреждать, включённые слои, наборы правил, анализаторы, исключения
   и baseline. Конфигурация управляется из SaaS, а не файлами в репозитории.
2. **Проверка кода** по этой конфигурации: SCA (уязвимые зависимости),
   секреты и ПДн, SAST (Go, PHP, Python, TS), DAST — в пассивном режиме.
3. **Результат.** SARIF/JSON в рабочем каталоге и загрузка в SaaS
   (`POST /api/v1/runs|sca|dast`). Код возврата: блокирующая находка — `1`,
   чисто — `0`.

## Переменные окружения

| Переменная | Обязательна | Назначение |
|---|---|---|
| `SGATE_TOKEN` | да | Открытый идентификатор проекта в SGATE (случайный набор букв и цифр). Однозначно определяет конфигурацию в SaaS. |
| `SGATE_SECRET` | да | Секрет только для подписи запросов. В запросы, тела и логи не передаётся. |
| `SGATE_URL` | да | Адрес инсталляции SGATE (например `https://<домен>/sgate`). Задаётся при развёртывании. |
| `BASE`, `HEAD` | нет | Ревизии для диффа; по умолчанию берутся из CI. |

Подпись каждого запроса:

```
X-SGATE-Token:     <SGATE_TOKEN>
X-SGATE-Timestamp: <unix-секунды, окно ±60 с>
X-SGATE-Nonce:     <одноразовая случайная строка>
X-SGATE-Signature: hex(HMAC-SHA256(SGATE_SECRET,
                     method + "\n" + path + "\n" + ts + "\n" + nonce + "\n" + sha256hex(body)))
```

Сервер проверяет подпись, окно времени и одноразовость nonce; повтор или
устаревший запрос отклоняется.

## Подключение

Готовые файлы для копирования:

- [`examples/github-actions/sgate.yml`](examples/github-actions/sgate.yml) → `.github/workflows/sgate.yml`
- [`examples/gitlab-ci/.gitlab-ci.yml`](examples/gitlab-ci/.gitlab-ci.yml) → `.gitlab-ci.yml`
- [`examples/jenkins/Jenkinsfile`](examples/jenkins/Jenkinsfile) → `Jenkinsfile`

### GitHub Actions

```yaml
jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: SGATE
        env:
          SGATE_URL: ${{ secrets.SGATE_URL }}
          SGATE_TOKEN: ${{ secrets.SGATE_TOKEN }}
          SGATE_SECRET: ${{ secrets.SGATE_SECRET }}
        run: |
          docker run --rm \
            -v "$PWD:/src" -w /src \
            -e SGATE_URL -e SGATE_TOKEN -e SGATE_SECRET \
            ghcr.io/sarnas-it/sgate:latest
```

### GitLab CI

```yaml
sgate:
  image: docker:27
  services: [docker:27-dind]
  script:
    - docker run --rm -v "$CI_PROJECT_DIR:/src" -w /src
        -e SGATE_TOKEN -e SGATE_SECRET
        ghcr.io/sarnas-it/sgate:latest
```

### Jenkins

```groovy
stage('SGATE') {
  steps {
    withCredentials([string(credentialsId: 'sgate-token', variable: 'SGATE_TOKEN'),
                     string(credentialsId: 'sgate-secret', variable: 'SGATE_SECRET')]) {
      sh 'docker run --rm -v "$WORKSPACE:/src" -w /src -e SGATE_TOKEN -e SGATE_SECRET ghcr.io/sarnas-it/sgate:latest'
    }
  }
}
```

## Версии

Текущая версия — [`v0.1.0`](https://github.com/sarnas-it/sgate-runtime/releases/tag/v0.1.0).

Каждый тег `vMAJOR.MINOR.PATCH` в приватном репозитории даёт образ с тем же
тегом и `latest`; описание версии публикуется в
[Releases](https://github.com/sarnas-it/sgate-runtime/releases).

```bash
docker pull ghcr.io/sarnas-it/sgate:v0.1.0   # закрепить версию
docker pull ghcr.io/sarnas-it/sgate:latest   # последняя
```
