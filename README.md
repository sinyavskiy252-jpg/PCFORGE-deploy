# PCFORGE — deploy

Отдельный репозиторий с конфигурацией сборки и локального развёртывания PCFORGE.

## Состав

- `Dockerfile` — сборка React-приложения и подготовка Nginx.
- `compose.yaml` — контейнер, порты `8080` и `8443`, Firebase build args, локальные TLS-файлы и healthcheck.
- `nginx.conf` — HTTPS, перенаправление HTTP, SPA fallback, заголовки безопасности и gzip.
- `.github/workflows/deploy-check.yml` — проверка конфигурации, сборка Docker-образа и публикация в GHCR при push в `main`.
- `certs/` — локальные TLS-файлы. Приватный ключ хранится только на локальной машине и не должен попадать в GitHub.

## Требования

- Docker Desktop с Docker Compose.
- Для запуска Vite локально без Docker: Node.js `24.12.0+` и npm `10.9.0+`.
- Репозитории `PCsait` и `PCFORGE-deploy` должны находиться рядом в общей папке `PCFORGE-project`.
- В `PCsait/.env` должны быть заполнены переменные Firebase из `.env.example`.
- В `PCFORGE-deploy/certs/` должны находиться `pcforge.localhost.pem` и `pcforge.localhost-key.pem`.
- В настройках GitHub Actions этого репозитория должны быть добавлены шесть значений Firebase для сборки Docker-образа.

## Создание локального сертификата

Если сертификаты отсутствуют, их можно пересоздать из PowerShell в общей папке проекта:

```powershell
New-Item -ItemType Directory -Force .\\PCFORGE-deploy\\certs
openssl req -x509 -nodes -newkey rsa:2048 -sha256 -days 365 `
  -keyout .\\PCFORGE-deploy\\certs\\pcforge.localhost-key.pem `
  -out .\\PCFORGE-deploy\\certs\\pcforge.localhost.pem `
  -subj "/CN=pcforge.localhost" `
  -addext "subjectAltName=DNS:pcforge.localhost,DNS:localhost,IP:127.0.0.1"
```

Для локального доверия Windows можно импортировать сертификат в корневые центры сертификации (PowerShell от имени администратора):

```powershell
certutil -addstore -f "Root" .\\PCFORGE-deploy\\certs\\pcforge.localhost.pem
```

Это доверие только для локальной учебной машины. Для публичного сайта нужен сертификат от доверенного центра сертификации.

## Запуск

Команды выполняются из общей папки, где рядом находятся `PCsait` и `PCFORGE-deploy`:

```powershell
docker compose --env-file PCsait/.env -f PCFORGE-deploy/compose.yaml up --build -d
docker compose -f PCFORGE-deploy/compose.yaml ps
docker compose -f PCFORGE-deploy/compose.yaml logs
```

Адреса:

- HTTPS: `https://pcforge.localhost:8443`
- HTTP: `http://pcforge.localhost:8080` (перенаправляется на HTTPS)

Остановка:

```powershell
docker compose -f PCFORGE-deploy/compose.yaml down
```

## GitHub Actions и GitHub Container Registry

В репозитории `PCFORGE-deploy` открой **Settings → Secrets and variables → Actions → New repository secret** и добавь:

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`

Значения возьми из локального `PCsait/.env` (только часть после `=`, без имени переменной и кавычек). Workflow создаёт временный `PCsait/.env` внутри GitHub Actions; этот файл не коммитится.

Переменные `VITE_*` — публичная конфигурация Firebase Web SDK, встраиваемая в браузерный JavaScript. Не добавляй сюда Firebase service-account JSON, приватные ключи или пароли.

Workflow собирает и публикует `ghcr.io/sinyavskiy252-jpg/pcforge-site:latest` при push в `main`. Для публикации используется встроенный `GITHUB_TOKEN` с разрешением `packages: write`.

## Связанный репозиторий

Исходный код сайта: https://github.com/sinyavskiy252-jpg/PCsait

## Обновление образа после изменений Frontend

Изменения Frontend в `PCsait` сами по себе не запускают workflow этого репозитория. После обновления `PCsait/main` запусти **PCFORGE deployment check** вручную во вкладке Actions. Workflow получает актуальный `PCsait/main`, проверяет Compose, собирает Docker-образ и публикует его в GHCR.
