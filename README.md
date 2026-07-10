# brewline-infra

> **Инфраструктура Brewline** — общая инфраструктура и деплой системы виртуальной очереди: локальная разработка и кластер.

![status](https://img.shields.io/badge/status-work_in_progress-yellow)
![stack](https://img.shields.io/badge/Docker-Compose-2496ED)
![deploy](https://img.shields.io/badge/deploy-k3s%20%2F%20Helm-326CE5)

## Что такое Brewline

Виртуальная очередь для кофейни: заказы из кассы и веб-формы попадают в единую цифровую очередь.
Бариста меняют статусы напитков, а клиенты и экран в зале видят изменения **мгновенно, во всех местах сразу**.

> Учебный / портфолио-проект. Ценность — **инженерный процесс** (multi-repo, CI/CD, деплой в k3s), а не коробочный продукт.

## Роль этого репозитория

Всё **разделяемое между сервисами** и не принадлежащее ни одному из них по отдельности:

- **MongoDB** — база трактуется как инфраструктура кластера, а не часть backend-репо.
- **`docker-compose`** для локальной разработки (поднять зависимости одной командой).
- Позже — деплой: cluster-issuer (Let's Encrypt), общие манифесты **k3s / Helm**, ingress'ы дашбордов.

Паттерн деплоя проекта: `Docker → GHCR → k3s → Helm → Nginx Ingress → cert-manager`.
Dockerfile и Helm chart каждого сервиса живут **в его собственном репо**; здесь — только общекластерное.

## Инкремент 1

Пока один компонент — **`docker-compose` с MongoDB** для локального запуска backend + display.
Всё про k3s/Helm — следующий срез (деплой).

## Запуск локальной среды

Поднимает MongoDB + backend (в dev-режиме, с hot-reload) одной командой.

**Требования:**
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (запущен).
- Репозитории лежат рядом в одной папке:
  ```
  Brewline/
  ├── brewline-backend/
  └── brewline-infra/   ← вы здесь
  ```
  (`docker-compose.yml` ссылается на `../brewline-backend`.)

**Запуск** (из папки `brewline-infra`):
```bash
docker compose up --build      # первый раз — со сборкой образа
docker compose up              # последующие запуски
```

Что поднимется:

| Сервис  | Адрес                          | Назначение              |
|---------|--------------------------------|-------------------------|
| backend | http://localhost:3000          | API (`/health` — проверка) |
| mongo   | `mongodb://localhost:27017`    | БД (для Compass/mongosh) |

**Проверка:**
```bash
curl http://localhost:3000/health   # {"status":"ok"}
```

**Hot-reload:** правишь код в `brewline-backend/src` — backend перезапускается автоматически, пересобирать образ не нужно.

**⚠️ Если изменились зависимости backend** (`package.json`): пересоберите образ **и пересоздайте анонимные тома**.
`node_modules` живёт в анонимном томе, который переживает пересоздание контейнера и перекроет свежий слой образа — сервис упадёт с `ERR_MODULE_NOT_FOUND`.
```bash
docker compose build backend
docker compose up -d -V     # -V = --renew-anon-volumes
```

**Остановка:**
```bash
docker compose down       # остановить (данные Mongo сохранятся)
docker compose down -v    # + удалить данные Mongo (том mongo-data)
```

## 🔒 Безопасность

Секреты (пароли БД, `KUBECONFIG`, ключи) **никогда не коммитятся** — только `.env.example` и плейсхолдеры,
реальные значения через Kubernetes Secrets / GitHub Actions Secrets.

## Экосистема репозиториев

| Репо | Роль |
|------|------|
| [brewline-backend](https://github.com/Nikolskii/brewline-backend) | API + real-time |
| [brewline-display](https://github.com/Nikolskii/brewline-display) | Экран очереди в зале |
| **brewline-infra** ← вы здесь | Общая инфраструктура (MongoDB, деплой) |

## Статус

🚧 В активной разработке.
