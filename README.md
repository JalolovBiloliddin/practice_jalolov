# practice_jalolov

## О проекте

Инфраструктура для будущего веб-приложения: frontoffice (Astro), backoffice (Strapi), база данных Postgres, балансировка HAproxy. Все сервисы управляются через Docker Compose.

## Стек технологий

- Astro
- Strapi
- PostgreSQL
- HAproxy
- Docker Compose
- GIT

## Структура репозитория

astro/ # фронтенд (Astro)
strapi/ # бэкенд (Strapi)
haproxy/ # конфиги HAproxy
scripts/ # скрипты управления
.env # переменные окружения
docker-compose.yml # запуск стека

## Быстрый старт

1. Склонируйте репозиторий:
   git clone https://github.com/practice_jalolov.git

2. Перейдите в папку:

cd practice_jalolov

3. Ведите разработку в ветке develop:
   git checkout -b develop

4. Заполните или проверьте .env.

## Запуск инфраструктуры

1. Запустите все сервисы:
   docker compose up -d

2. Проверьте статус:
   docker compose ps

3. Откройте:

- http://localhost/stats — страница HAproxy
- http://localhost:3000 — Astro
- http://localhost:1337 — Strapi

## Работа с репозиторием

- Разработка — только в ветке develop.
- Вливание результата — через Pull Request в main.

## Docker Compose команды

- Старт: `docker compose up -d`
- Стоп: `docker compose down`
- Логи: `docker compose logs <service>`
- Консоль: `docker compose exec <service> sh`

---
