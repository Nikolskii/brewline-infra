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

Всё **разделяемое между сервисами и кластером** и не принадлежащее ни одному сервису по отдельности:

- **Прод/кластерный MongoDB** — база как инфраструктура кластера (срез 2).
- Деплой: cluster-issuer (Let's Encrypt), общие манифесты **k3s / Helm**, ingress'ы дашбордов.

Паттерн деплоя проекта: `Docker → GHCR → k3s → Helm → Nginx Ingress → cert-manager`.
Dockerfile и Helm chart каждого сервиса живут **в его собственном репо**; здесь — только общекластерное.

> **Локальная разработка (dev-стек)** переехала в `brewline-backend` (`docker compose up` там):
> dev-Mongo + backend с hot-reload логично живут рядом с исходником, без связи по файловым путям между репо.
> `brewline-infra` — про **кластер/прод**, не про локалку.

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

Наполнится на **срезе 2** (деплой в k3s). Пока — плейсхолдер с планом; локальная разработка — в `brewline-backend`.
