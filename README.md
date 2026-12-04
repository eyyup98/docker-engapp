# Локальное окружение EngApp

Запустите Docker Desktop на Mac с Apple Silicon. Разместите рабочие копии рядом в `~/Projects/engapp`.

| Репозиторий | Папка |
| --- | --- |
| `back-engapp` | `back` |
| `front-engapp` | `front` |
| `docker-engapp` | `docker` |

## Первый запуск

```sh
cd ~/Projects/engapp/docker
test -f .env || cp .env.example .env
test -f ../back/.env || cp ../back/.env.example ../back/.env

docker compose build backend
docker compose run --rm --no-deps backend composer install --no-interaction
docker compose run --rm --no-deps frontend npm ci

if grep -qx 'APP_KEY=' ../back/.env; then
  docker compose run --rm --no-deps backend php artisan key:generate
fi

docker compose up -d --wait
docker compose exec -T backend php artisan migrate
```

Compose передаёт `MYSQL_DATABASE`, `MYSQL_USER` и `MYSQL_PASSWORD` из `docker/.env` и в MySQL, и в Laravel. MySQL создаёт базу и пользователя при первом запуске с пустым томом. Laravel хранит сгенерированный `APP_KEY` в `back/.env`.

## Проверка

```sh
docker compose ps
curl -fsS -o /dev/null -w 'React HTTP %{http_code}\n' http://127.0.0.1:8088/
curl -fsSi http://127.0.0.1:8088/api/health
docker compose exec -T backend php artisan migrate:status
```

Главная страница и `GET /api/health` возвращают HTTP 200. Ответ API содержит `{"status":"ok"}`. Если порт 8088 занят, перед запуском задайте свободный порт в `APP_PORT` в `docker/.env` и подставьте его в адреса проверки.

Порт публикует только Nginx. Он направляет `/api/*` в Laravel и обслуживает React через Vite. Чтобы проверить обновление React, нажмите кнопку счётчика в открытой вкладке, измените заголовок `Get started` в `front/src/App.tsx` и сохраните файл. Заголовок обновится через WebSocket без перезагрузки страницы, а значение счётчика сохранится. После проверки верните исходный заголовок.

## Остановка и повторный запуск

```sh
docker compose down
docker compose up -d --wait
```

Данные MySQL хранятся в именованном томе `engapp_mysql_data` и сохраняются между этими командами.
