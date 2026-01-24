# Effective Mobile DevOps Test Task

## Описание

Проект разворачивает простое веб-приложение за nginx reverse-proxy с использованием Docker и Docker Compose.

Схема работы:

```
Client -> Nginx (port 80) -> Backend (port 8080)
```

Backend - простой HTTP-сервер на Python, который отвечает на `/` строкой:

```
Hello from Effective Mobile!
```

---

## Требования

* Docker
* Docker Compose
* nginx

---

## Запуск проекта

```bash
docker compose up --build
```

---

## Проверка работоспособности

```bash
curl http://localhost
```

Ожидаемый результат:

```text
Hello from Effective Mobile!
```

---

## Структура проекта

```
.
├── backend/
│   ├── Dockerfile
│   └── app.py
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

---

## Используемые технологии

* Docker
* Docker Compose
* Nginx
* Python (http.server)

---

## Примечания

* Backend-сервис доступен только внутри docker-сети.
* Наружу проброшен только порт 80 nginx.
* Контейнеры запускаются не от root-пользователя.

---