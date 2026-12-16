# ДЗ-2. Docker-образ приложения

Учебный сервис **catalog** сети сэндвич-кафе (ката BLT). Java 21, Spring Boot 3.5, порт **8000**.

## Шаг 1. Сервис

- `GET /health/` → `{"status":"OK"}`
- дополнительно (не требуется заданием): `GET /api/v1/sandwiches`

## Шаг 2. Образ linux/amd64

Сборка на Mac (arm64), платформа задана явно, чтобы на linux/amd64 не было `exec format error`:

```bash
docker build --platform linux/amd64 -t kineevdoker/blt-catalog:0.2.0 .
docker push kineevdoker/blt-catalog:0.2.0
```

## Сдача

1. Dockerhub: **`kineevdoker/blt-catalog:0.2.0`**  
   https://hub.docker.com/r/kineevdoker/blt-catalog  
   Репозиторий public.

2. Dockerfile — в этом репозитории: [Dockerfile](Dockerfile).  
   GitLab домашний, проверяющему может быть недоступен; тот же файл прилагается к ДЗ.

Проверка:

```bash
docker pull kineevdoker/blt-catalog:0.2.0
docker run --rm -p 8000:8000 kineevdoker/blt-catalog:0.2.0
curl -s http://127.0.0.1:8000/health/
```
