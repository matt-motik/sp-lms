# SkyPro Модуль DRF. Учебный проект: LMS-система на Django REST framework

[![Python](https://img.shields.io/badge/Python-3.14+-blue.svg)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.1+-green.svg)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.18+-red.svg)](https://www.django-rest-framework.org/)
[![Ruff](https://img.shields.io/badge/Ruff-0.17+-purple.svg)](https://docs.astral.sh/ruff/)

Бэкенд LMS-системы, в которой можно размещать курсы и уроки. Сервер возвращает клиенту JSON-структуры и рассчитан на работу с SPA-приложением.

## 🚀 Возможности программы

- **Кастомный пользователь** `CustomUser` с авторизацией по email, полями телефон, город, аватар
- **CRUD курсов** на основе `ModelViewSet` и `DefaultRouter`
- **CRUD уроков** на основе Generic-классов (`ListAPIView`, `RetrieveAPIView`, `CreateAPIView`, `UpdateAPIView`, `DestroyAPIView`)
- **Связь курс → уроки**: в одном курсе много уроков, при удалении курса удаляются его уроки
- **Редактирование профиля любого пользователя** через `RetrieveUpdateAPIView` (доп. задание)
- **Загрузка изображений**: превью курсов и уроков, аватары пользователей (`MEDIA_ROOT`)
- **Количество и список уроков в курсе**: `lessons_count` через `SerializerMethodField` и вложенный `LessonSerializer`
- **Платежи** `Payment`: пользователь, дата, оплаченный курс или урок, сумма, способ оплаты (наличные / перевод)
- **Фильтрация платежей** по курсу, уроку и способу оплаты, сортировка по дате (`django-filter`, `OrderingFilter`)
- **История платежей в профиле** пользователя с названиями курсов и уроков
- **Фикстуры** с курсами, уроками, пользователями и платежами
- **Коллекция Postman** для проверки всех эндпоинтов
- **JWT-авторизация** (`djangorestframework-simplejwt`): все эндпоинты закрыты, открыты только регистрация и получение токенов
- **Регистрация и CRUD пользователей** с проверкой занятого email и валидацией пароля
- **Группа модераторов**: просмотр и редактирование любых курсов и уроков без права создавать и удалять
- **Владельцы курсов и уроков**: владелец назначается автоматически, обычный пользователь видит и меняет только своё
- **Профили**: чужой профиль только с общей информацией, редактировать и удалять можно только свой
- **Валидация ссылок**: в материалах курсов и уроков допускаются только ссылки на youtube.com (`lms/validators.py`)
- **Подписка на обновления курса**: модель `Subscription`, эндпоинт подписки/отписки, признак `is_subscribed` в курсе
- **Пагинация** списков курсов и уроков (`lms/paginators.py`)
- **Тесты** на все эндпоинты проекта (`APITestCase`), отчёт покрытия в `coverage.txt`
- **Документация API** (`drf-spectacular`): Swagger и Redoc, все эндпоинты описаны вручную с параметрами, ответами и ошибками
- **Цена курса** и **оплата курса через Stripe**: продукт, цена и сессия оплаты, ссылка на оплату сохраняется в платеже (`users/services.py`)
- **Проверка статуса оплаты** в Stripe с сохранением статуса в платеже (доп. задание)
- **Celery и Redis**: отложенные задачи, настройки брокера вынесены в `.env`
- **Рассылка подписчикам** об обновлении курса отложенной задачей Celery (`lms/tasks.py`)
- **Не чаще раза в 4 часа**: письмо уходит, только если курс не обновлялся более 4 часов, обновление урока тоже обновляет курс (доп. задание)
- **Блокировка неактивных пользователей**: периодическая задача celery-beat блокирует тех, кто не заходил больше месяца (`users/tasks.py`)
- **Админ-панель** для курсов, уроков, подписок, пользователей и платежей
- **Docker Compose**: web, PostgreSQL, Redis, Celery worker и celery-beat запускаются одной командой
- **Деплой на сервер**: Nginx на хосте, Gunicorn и остальные сервисы в Docker, лимиты памяти, автоперезапуск
- **CI/CD на GitHub Actions**: линт → тесты → сборка образа → деплой по SSH, секреты в GitHub Secrets

## 📋 Содержание

- [Технологии](#технологии)
- [Установка](#установка)
- [Конфигурация](#конфигурация)
  - [Безопасность и секреты](#секреты)
- [Деплой на сервер](#деплой)
  - [Подготовка сервера](#подготовка-сервера)
  - [CI/CD на GitHub Actions](#ci-cd)
  - [Обслуживание сервера](#обслуживание)
- [Использование](#использование)
- [Разработка](#разработка)
  - [Структура проекта](#структура-проекта)
  - [Линтеры и форматирование](#линтеры)
- [To do](#to-do)
- [Команда проекта](#команда-проекта)

<div id="технологии"></div>

## Технологии

| Компонент | Технология |
|-----------|------------|
| **Язык** | Python 3.14 |
| **Фреймворк** | Django 6.1 |
| **API** | Django REST framework 3.18 |
| **Фильтрация** | django-filter |
| **Авторизация** | Simple JWT |
| **Документация API** | drf-spectacular (OpenAPI 3, Swagger, Redoc) |
| **Платежи** | Stripe |
| **Очередь задач** | Celery, django-celery-beat |
| **Брокер** | Redis |
| **База данных** | PostgreSQL |
| **Изображения** | Pillow |
| **Управление зависимостями** | uv |
| **Контейнеризация** | Docker, Docker Compose |
| **WSGI-сервер** | Gunicorn |
| **Веб-сервер** | Nginx |
| **CI/CD** | GitHub Actions, GitHub Container Registry |
| **Линтинг** | Ruff |
| **Типизация** | MyPy |
| **Pre-commit** | pre-commit |
| **Тестирование API** | Postman |

<div id="установка"></div>

## Установка

```bash
git clone https://github.com/matt-motik/sp-lms.git
cd sp-lms
cp .env.template .env
```

Заполните `.env` (см. [Конфигурация](#конфигурация)), затем выберите способ запуска.

### 🐳 Запуск через Docker Compose

Нужны Docker и Docker Compose v2 (команда `docker compose`).

```bash
docker compose up -d --build
```

Одна команда собирает образ и запускает все части проекта:

| Сервис | Образ | Что делает | Доступ |
|--------|-------|------------|--------|
| `db` | `postgres:18` | База данных, данные в томе `postgres_data` | только внутри сети Docker (`expose`) |
| `redis` | `redis:8` | Брокер Celery, данные в томе `redis_data` (AOF) | только внутри сети Docker (`expose`) |
| `migrate` | `sp-lms` | Применяет миграции и завершается | — |
| `web` | `sp-lms` | Django, `runserver` | http://127.0.0.1:8000/ |
| `celery` | `sp-lms` | Celery worker | — |
| `celery-beat` | `sp-lms` | Планировщик периодических задач | — |

Порядок запуска задан через `depends_on` и healthcheck: `migrate` ждёт, пока PostgreSQL примет подключения, а `web`, `celery` и `celery-beat` стартуют только после успешных миграций и готовности Redis. Аватары и превью хранятся в томе `media_data`.

В `.env` для Docker хосты указываются по именам сервисов: `DB_HOST=db`, `CELERY_BROKER_URL=redis://redis:6379/0`. Пользователь и база PostgreSQL создаются из `DB_NAME`, `DB_USER`, `DB_PASSWORD` при первом запуске, когда том ещё пустой. Если позже изменить их в `.env`, на уже созданную базу это не повлияет.

Команды:

```bash
docker compose ps -a                                   # состояние сервисов
docker compose logs -f web celery celery-beat          # логи
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py loaddata groups payments courses
docker compose exec web python manage.py test          # тесты внутри контейнера
docker compose down                                    # остановить, данные в томах сохраняются
docker compose down -v                                 # остановить и удалить тома вместе с данными
docker volume ls                                       # список томов
docker volume inspect sp-lms_postgres_data --format '{{ .Mountpoint }}'  # где том лежит на диске
docker system df                                       # сколько места занимают образы, контейнеры, тома и кэш
```

После изменения кода или зависимостей образ пересобирается: `docker compose up -d --build`.

На сервере `web` работает через Gunicorn за Nginx, см. [Деплой на сервер](#деплой).

### 💻 Локальный запуск без Docker

```bash
uv sync --all-groups
```

В `.env` замените `DB_HOST` и адреса Redis на `localhost`.

Установите и запустите Redis (брокер для Celery):

```bash
# Arch, Manjaro
sudo pacman -S redis && sudo systemctl start redis

# Ubuntu, Debian
sudo apt install redis-server
```

Создайте базу данных PostgreSQL:

```bash
psql -U postgres -h localhost -c "CREATE DATABASE sp_lms;"
```

Затем:

```bash
uv run python manage.py migrate
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

Загрузка тестовых данных (курсы, уроки, пользователи, платежи):

```bash
uv run python manage.py loaddata groups payments courses
```

| Пользователь | Пароль | Роль |
|--------------|--------|------|
| `ivan@example.com` | `test12345` | обычный пользователь, владелец курсов и уроков из фикстуры |
| `anna@example.com` | `test12345` | модератор (группа `moderators`) |

Группы назначаются пользователям в админ-панели.

<div id="конфигурация"></div>

## ⚙️ Конфигурация

### Переменные окружения

Скопируйте `.env.template` в `.env` и заполните:

```bash
cp .env.template .env
```

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| **SECRET_KEY** | Секретный ключ Django | - |
| **DEBUG** | Режим отладки | False |
| **ALLOWED_HOSTS** | Разрешённые хосты | localhost,127.0.0.1 |
| **CSRF_TRUSTED_ORIGINS** | Адреса со схемой, с которых разрешены POST-запросы (вход в админку): `http://<IP-сервера>` | - |
| **DB_NAME** | Имя базы данных PostgreSQL | - |
| **DB_USER** | Пользователь PostgreSQL | - |
| **DB_PASSWORD** | Пароль PostgreSQL | - |
| **DB_HOST** | Хост PostgreSQL | - |
| **DB_PORT** | Порт PostgreSQL | - |
| **STRIPE_API_KEY** | Секретный ключ Stripe (`sk_test_…` для тестового режима) | - |
| **STRIPE_CURRENCY** | Валюта оплаты | rub |
| **STRIPE_SUCCESS_URL** | Куда Stripe перенаправит после оплаты | http://127.0.0.1:8000/payments/success/ |
| **STRIPE_CANCEL_URL** | Куда Stripe перенаправит при отмене оплаты | http://127.0.0.1:8000/payments/cancel/ |
| **CELERY_BROKER_URL** | Адрес брокера Redis для Celery | - |
| **CELERY_RESULT_BACKEND** | Адрес Redis для хранения результатов задач | - |
| **EMAIL_USE_CONSOLE** | `True` — письма выводятся в консоль worker, `False` — отправка через SMTP Яндекса | True |
| **EMAIL_HOST_USER** | Логин почты Яндекса | - |
| **EMAIL_HOST_PASSWORD** | Пароль приложения почты Яндекса | - |
| **DEFAULT_FROM_EMAIL** | Адрес отправителя писем | noreply@example.com |

Если в значении есть `$` (часто бывает в `SECRET_KEY`), возьмите его в одинарные кавычки: `SECRET_KEY='...'`. Иначе Docker Compose подставит вместо `$...` пустую строку.

<div id="секреты"></div>

### 🔒 Безопасность и секреты

Переменные передаются через `.env`. Для учебного проекта этого достаточно, но у способа есть известные слабые места: переменные окружения видны в `docker inspect`, наследуются дочерними процессами и могут попасть в отладочную страницу Django и отчёты об ошибках.

Что бы было поближе к реальному проду сделано:

- `.env` в `.gitignore` и `.dockerignore`: не попадает ни в репозиторий, ни в образ
- PostgreSQL и Redis не публикуют порты на хост, `web` опубликован только на `127.0.0.1` (Docker открывает порты в обход фаервола)
- приложение в контейнере работает от непривилегированного пользователя `app`
- на сервере `.env` собирается при каждом деплое из секрета GitHub `ENV_FILE` с правами `600` и вручную не правится (см. [CI/CD](#ci-cd))

В продакшене секреты обычно хранят вне сервера (секреты CI, менеджер секретов) и передают в контейнер файлами, например через `secrets` в Docker Compose.

<div id="деплой"></div>

## 🚀 Деплой на сервер

Проект развёрнут на VPS (Ubuntu 26.04, 2 ядра, 2 ГБ памяти) и доступен по IP: Swagger — `http://<IP-сервера>/api/docs/`, админка — `http://<IP-сервера>/admin/`.

```text
Интернет ──► UFW (22, 80, 443) ──► Nginx на хосте :80
                                    ├── /static/ ──► /opt/sp-lms/staticfiles
                                    ├── /media/  ──► /opt/sp-lms/media
                                    └── /        ──► 127.0.0.1:8000 ──► web (Gunicorn, 3 воркера)
                                                                         ├── db (PostgreSQL)
                                                                         ├── redis
                                                                         ├── celery
                                                                         └── celery-beat
```

- Nginx стоит на хосте и раздаёт статику и медиа напрямую, остальное проксирует в Gunicorn. На одном сервере так можно держать несколько проектов, каждый со своим конфигом в `sites-available`.
- Приложение запускается тем же `docker-compose.yml`, что и локально, с дополнением `docker-compose.prod.yml`:

| Что меняет `docker-compose.prod.yml` | Зачем |
|--------------------------------------|-------|
| `image: ghcr.io/matt-motik/sp-lms:latest` | Образ собирает GitHub Actions, сервер его только скачивает |
| `web`: Gunicorn вместо `runserver`, 3 воркера | Формула `2 × CPU + 1` дала бы 5, но на 2 ГБ рядом работают PostgreSQL, Redis и Celery |
| `migrate`: после миграций `collectstatic` | Статика собирается при каждом деплое в `/opt/sp-lms/staticfiles` |
| `staticfiles` и `media` — папки на хосте | Nginx раздаёт их без участия Django |
| `celery`: `--concurrency 2` | По умолчанию Celery запускает по процессу на каждое ядро |
| Лимиты памяти: `db` 512m, `web` 512m, `celery` 384m, `celery-beat` 128m, `redis` 128m (`--maxmemory 64mb`) | Один сервис не может занять всю память сервера |

Автоперезапуск: Docker и Nginx включены в автозагрузку (`systemctl is-enabled`), у контейнеров `restart: unless-stopped`. После перезагрузки сервера или падения процесса всё поднимается само.

<div id="подготовка-сервера"></div>

### 🖥️ Подготовка сервера

Нужен сервер с Ubuntu, пользователь с `sudo` и вход по SSH-ключу. Ниже пользователь — `matt`, проект — `/opt/sp-lms`.

**1. SSH и фаервол.** Вход только по ключу, открыты только SSH, HTTP и HTTPS:

```bash
ssh-copy-id <пользователь>@<IP-сервера>               # локально: свой ключ на сервер
```

На сервере в `/etc/ssh/sshd_config` (или файле в `/etc/ssh/sshd_config.d/`) выставить `PasswordAuthentication no`, затем:

```bash
sudo systemctl reload ssh
sudo apt update && sudo apt upgrade -y
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose                                # deny (incoming), открыты 22, 80, 443
```

PostgreSQL, Redis и Gunicorn наружу не публикуются: `web` слушает только `127.0.0.1:8000`, это важно, потому что Docker открывает опубликованные порты в обход UFW.

**2. Docker, Compose и Nginx:**

```bash
sudo apt install -y docker.io docker-compose-v2 docker-buildx nginx
sudo usermod -aG docker matt                           # docker без sudo, нужен и для деплоя из CI
```

Перезайти по SSH, чтобы группа применилась, и проверить:

```bash
docker compose version && systemctl is-enabled docker nginx
```

**3. Каталог проекта:**

```bash
sudo mkdir /opt/sp-lms && sudo chown matt:matt /opt/sp-lms
git clone https://github.com/matt-motik/sp-lms.git /opt/sp-lms
mkdir /opt/sp-lms/staticfiles /opt/sp-lms/media
```

Папки `staticfiles` и `media` создаются заранее от `matt` (uid 1000, как у пользователя `app` в образе). Иначе Docker создаст их от root и контейнер не сможет в них писать. Каталог не в `/home/matt`, потому что Nginx (`www-data`) не может читать домашнюю папку.

**4. Nginx.** Конфиг лежит в репозитории: [`deploy/nginx/sp-lms.conf`](deploy/nginx/sp-lms.conf).

```bash
sudo cp /opt/sp-lms/deploy/nginx/sp-lms.conf /etc/nginx/sites-available/sp-lms
sudo ln -s /etc/nginx/sites-available/sp-lms /etc/nginx/sites-enabled/sp-lms
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

Конфиг копируется, а не ссылается на файл в репозитории: если деплой переключит каталог на коммит без этого файла, Nginx не перестанет запускаться. До первого деплоя `http://<IP-сервера>/` отвечает `502 Bad Gateway`: Nginx работает, а Gunicorn ещё не запущен.

**5. Ключ для CI.** Отдельная пара ключей только для GitHub Actions, создаётся локально:

```bash
ssh-keygen -t ed25519 -C "github-actions-sp-lms" -f ~/.ssh/sp_lms_deploy -N ""
ssh-copy-id -i ~/.ssh/sp_lms_deploy.pub matt@<IP-сервера>
ssh -i ~/.ssh/sp_lms_deploy -o IdentitiesOnly=yes matt@<IP-сервера> 'echo ok'
```

Приватная часть (`cat ~/.ssh/sp_lms_deploy`, целиком со строками `BEGIN` и `END`) кладётся в секрет `SSH_PRIVATE_KEY`.

**6. Секреты GitHub.** Settings → Secrets and variables → Actions → **New repository secret**:

| Секрет | Значение |
|--------|----------|
| `SSH_HOST` | IP сервера |
| `SSH_USER` | `matt` |
| `SSH_PRIVATE_KEY` | приватный ключ из пункта 5 |
| `ENV_FILE` | содержимое прод-`.env` целиком |

`ENV_FILE` заполняется по [`.env.template`](.env.template) с отличиями для сервера:

```text
SECRET_KEY=<новый ключ>
DEBUG=False
ALLOWED_HOSTS=<IP-сервера>
CSRF_TRUSTED_ORIGINS=http://<IP-сервера>
DB_PASSWORD=<новый пароль>
STRIPE_SUCCESS_URL=http://<IP-сервера>/payments/success/
STRIPE_CANCEL_URL=http://<IP-сервера>/payments/cancel/
```

Остальные переменные — как в шаблоне (`DB_HOST=db`, Redis по имени сервиса `redis`). Сгенерировать ключ и пароль:

```bash
uv run python -c "from django.core.management.utils import get_random_secret_key as g; print(g())"
openssl rand -hex 24
```

`DB_PASSWORD` задаётся один раз: PostgreSQL создаёт пользователя при первом запуске, пока том пустой. Если потом поменять пароль в секрете, приложение перестанет подключаться к базе.

**7. Первый деплой.** Actions → **CI/CD** → **Run workflow** → ветка → **Run workflow**. После успешного запуска проверить:

```bash
curl -I http://<IP-сервера>/api/docs/                          # 200
curl -I http://<IP-сервера>/static/admin/css/base.css         # 200, text/css
```

<div id="ci-cd"></div>

### 🔄 CI/CD на GitHub Actions

Workflow: [`.github/workflows/ci.yml`](.github/workflows/ci.yml). Каждый этап запускается, только если предыдущий прошёл:

| Этап | Что делает |
|------|------------|
| `lint` | `ruff check`, `ruff format --check`, `mypy`. Идёт первым: секунды и ничего не поднимает, ошибки оформления видны сразу |
| `test` | Поднимает PostgreSQL 18, проверяет, что миграции не забыты (`makemigrations --check`), запускает тесты. 85 из 87 тестов работают с базой, моками подменены только Stripe и задачи Celery, поэтому Redis не нужен |
| `build` | Собирает Docker-образ. При релизе публикует его в `ghcr.io/matt-motik/sp-lms` с тегами `latest` и SHA коммита |
| `deploy` | По SSH на сервере: переключает `/opt/sp-lms` на коммит, собирает `.env` из `ENV_FILE`, скачивает образ, перезапускает сервисы, удаляет старые образы |

| Событие | lint | test | build | публикация образа | deploy |
|---------|:----:|:----:|:-----:|:-----------------:|:------:|
| push в любую ветку, PR в `develop` и `main` | ✅ | ✅ | ✅ | — | — |
| push в `main` (мерж PR) | ✅ | ✅ | ✅ | ✅ | ✅ |
| ручной запуск (**Run workflow**) | ✅ | ✅ | ✅ | ✅ | ✅ |

- Автоматический деплой — только из `main`: сервер один, деплой из `develop` перезаписывал бы прод.
- Ручной запуск нужен, чтобы проверить деплой из своей ветки до PR. Кнопка **Run workflow** видна, только когда workflow есть в ветке по умолчанию.
- Деплои не идут параллельно (`concurrency`), следующий ждёт окончания предыдущего.
- Для входа в GHCR используется встроенный `GITHUB_TOKEN`, отдельный секрет не нужен. На сервере после `pull` выполняется `docker logout`.
- Миграции применяются сервисом `migrate` при каждом деплое. Фикстуры при деплое не загружаются, данные в базе не перезаписываются.

<div id="обслуживание"></div>

### 🛠️ Обслуживание сервера

На сервере в `/opt/sp-lms` удобно один раз указать оба compose-файла, тогда команды короче:

```bash
cd /opt/sp-lms
export COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml
```

```bash
docker compose ps -a                                   # состояние сервисов
docker compose logs -f web celery celery-beat          # логи
docker stats --no-stream                               # память по контейнерам
docker compose restart web                             # перезапуск одного сервиса
docker compose exec web python manage.py createsuperuser
docker compose exec db pg_dump -U sp_lms sp_lms > backup.sql  # бэкап базы
```

Если изменился `deploy/nginx/sp-lms.conf`, после деплоя конфиг копируется заново:

```bash
sudo cp /opt/sp-lms/deploy/nginx/sp-lms.conf /etc/nginx/sites-available/sp-lms
sudo nginx -t && sudo systemctl reload nginx
```

Полностью убрать проект с сервера (порты 80 и 443 освобождаются, Docker и Nginx остаются):

```bash
docker compose down -v --rmi all                       # контейнеры, тома с базой и образы
sudo rm /etc/nginx/sites-enabled/sp-lms /etc/nginx/sites-available/sp-lms
sudo systemctl reload nginx
```

<div id="использование"></div>

## 💻 Использование

### Запуск программы

```bash
uv run python manage.py runserver
```

API доступно по адресу http://127.0.0.1:8000/

Для отложенных и периодических задач в отдельных терминалах запустите worker и beat:

```bash
uv run celery -A config worker -l INFO
uv run celery -A config beat -l INFO
```

### 📘 Документация API

| URL | Описание |
|-----|----------|
| `/api/docs/` | Swagger UI: описание и проверка запросов |
| `/api/redoc/` | Redoc: описание API |
| `/api/schema/` | Схема OpenAPI 3 (`?format=json` — в JSON) |

Документация открыта без авторизации. Чтобы выполнять запросы из Swagger, получите токен в `POST /users/token/`, нажмите **Authorize** и вставьте `access`.

### 🔐 Авторизация

Все эндпоинты, кроме регистрации и получения токенов, требуют заголовок:

```
Authorization: Bearer <access>
```

| Метод | URL | Описание |
|-------|-----|----------|
| POST | `/users/register/` | Регистрация (без авторизации) |
| POST | `/users/token/` | Получение пары `access` / `refresh` по email и паролю (без авторизации) |
| POST | `/users/token/refresh/` | Обновление `access` по `refresh` (без авторизации) |

### 🌐 Эндпоинты API

| Метод | URL | Описание |
|-------|-----|----------|
| GET | `/courses/` | Список курсов с количеством и списком уроков |
| POST | `/courses/` | Создание курса |
| GET | `/courses/<id>/` | Просмотр курса |
| PUT / PATCH | `/courses/<id>/` | Изменение курса |
| DELETE | `/courses/<id>/` | Удаление курса |
| GET | `/lessons/` | Список уроков |
| POST | `/lessons/create/` | Создание урока |
| GET | `/lessons/<id>/` | Просмотр урока |
| PUT / PATCH | `/lessons/<id>/update/` | Изменение урока |
| DELETE | `/lessons/<id>/delete/` | Удаление урока |
| POST | `/subscriptions/` | Подписка на курс / отписка, если подписка уже есть. Тело: `{"course": <id>}` |
| GET | `/users/` | Список пользователей (общая информация) |
| GET | `/users/<id>/` | Профиль: свой — полностью с историей платежей, чужой — общая информация |
| PUT / PATCH | `/users/<id>/` | Редактирование своего профиля |
| DELETE | `/users/<id>/` | Удаление своего профиля |
| GET | `/users/payments/` | Список платежей с фильтрацией и сортировкой |
| POST | `/users/payments/create/` | Оплата курса через Stripe. Тело: `{"course": <id>}`, в ответе ссылка на оплату `payment_url` |
| GET | `/users/payments/<id>/status/` | Проверка статуса оплаты в Stripe, статус сохраняется в платеже (только свой платёж) |

Поля курса в ответе: `price` — цена, `lessons_count` — количество уроков, `lessons` — список уроков, `is_subscribed` — подписан ли текущий пользователь на обновления курса.

### 📄 Пагинация

Списки `/courses/` и `/lessons/` выводятся постранично, по 10 элементов. Параметры: `?page=2` — номер страницы, `?page_size=20` — размер страницы (не больше 50).

### 🔗 Валидация ссылок

В `video_url` и `description` урока и в `description` курса можно указывать только ссылки на youtube.com. Ссылка на сторонний ресурс вернёт `400` с описанием ошибки.

### 💳 Оплата через Stripe

1. `POST /users/payments/create/` с `{"course": <id>}`: создаётся платёж на сумму цены курса, в Stripe — продукт, цена (в копейках) и сессия оплаты. ID продукта, цены, сессии и ссылка на оплату сохраняются в платеже.
2. Откройте `payment_url` и оплатите тестовой картой `4242 4242 4242 4242`, срок — любая будущая дата, CVC — любые 3 цифры.
3. `GET /users/payments/<id>/status/` — статус сессии из Stripe сохраняется в платеже.

| Статус | Описание |
|--------|----------|
| `pending` | Ожидает оплаты |
| `paid` | Оплачен |
| `expired` | Сессия оплаты истекла |

Курс без цены оплатить нельзя (`400`). Если Stripe недоступен или отклонил запрос — `502` с текстом ошибки, платёж не сохраняется.

### ⏱️ Отложенные и периодические задачи

Celery настроен в `config/celery.py`, все настройки берутся из `settings.py` с префиксом `CELERY_`. Таймзона Celery совпадает с таймзоной проекта: `CELERY_TIMEZONE = TIME_ZONE = "Europe/Moscow"`.

| Задача | Запуск | Что делает |
|--------|--------|------------|
| `lms.tasks.send_course_update` | `delay()` после обновления курса или урока | Отправляет каждому подписчику курса письмо об обновлении |
| `users.tasks.block_inactive_users` | celery-beat, каждый день в 03:00 | Блокирует (`is_active=False`) пользователей, которые не заходили больше 30 дней |

- Письмо отправляется, только если курс не обновлялся более 4 часов (`lms/services.py`). Обновление урока отмечает его курс обновлённым.
- Дата последнего входа `last_login` обновляется при получении токена (`UPDATE_LAST_LOGIN`). Пользователи, которые ни разу не входили, суперпользователи и сотрудники не блокируются. Блокировка выполняется одним запросом `update()`.
- Расписание задаётся в `CELERY_BEAT_SCHEDULE`. Beat работает с `DatabaseScheduler`: при запуске расписание сохраняется в базу, задачи видны и редактируются в админке в разделе **Periodic tasks**.

### 👥 Права доступа

| Действие | Модератор | Владелец | Другой пользователь |
|----------|-----------|----------|--------------------|
| Создание курса / урока | ❌ | ✅ | ✅ |
| Список курсов / уроков | все | свои | свои |
| Просмотр, редактирование | ✅ любых | ✅ | ❌ |
| Удаление | ❌ | ✅ | ❌ |
| Просмотр чужого профиля | общая информация | — | общая информация |
| Редактирование / удаление профиля | только свой | — | только свой |

Права описаны в `users/permissions.py`: `IsModer`, `IsOwner`, `IsProfileOwner`, `IsPaymentOwner` (статус можно проверить только у своего платежа).

### 🔎 Фильтрация платежей

| Параметр | Пример | Описание |
|----------|--------|----------|
| `ordering` | `?ordering=payment_date` / `?ordering=-payment_date` | Сортировка по дате оплаты по возрастанию / убыванию |
| `paid_course` | `?paid_course=101` | Платежи за курс |
| `paid_lesson` | `?paid_lesson=104` | Платежи за урок |
| `payment_method` | `?payment_method=cash` / `?payment_method=transfer` / `?payment_method=stripe` | Наличные / перевод на счёт / онлайн-оплата Stripe |

Параметры можно комбинировать: `/users/payments/?paid_course=101&payment_method=cash`.

Поля с изображениями (`preview`, `avatar`) передаются через `multipart/form-data`.

### 🧪 Проверка в Postman

Коллекция запросов: [`docs/postman/sp-lms.postman_collection.json`](docs/postman/sp-lms.postman_collection.json)

Перед проверкой загрузите фикстуры: `loaddata groups payments courses`. В папке «ДЗ3: права доступа» сначала запустите «1. Регистрация и токены»: токены пользователей сохранятся в переменные коллекции, остальные папки запускаются через **Run folder** и проверяют статусы автотестами. Папка «ДЗ5» создаёт настоящий платёж в тестовом режиме Stripe: нужен `STRIPE_API_KEY` в `.env`.

1. Postman → **Import** → выберите файл коллекции.
2. Запускайте запросы по порядку: курсы → уроки → пользователи, удаление курса последним.
3. В запросах с картинками выберите файл в поле типа **File**.

Адрес сервера задаётся переменной коллекции `base_url`.

## 👤 Админ-панель

Админка доступна по адресу: /admin

Зарегистрированные модели: Course, Lesson, Subscription, CustomUser, Payment. Периодические задачи celery-beat — в разделе **Periodic tasks**.

<div id="разработка"></div>

## Разработка

<div id="структура-проекта"></div>

### Структура проекта
<!-- СЕКЦИЯ_AUTO_STRUCTURE: СТАРТ -->
<details>
<summary>📁 Структура проекта (развёрнуть)</summary>

*Этот раздел генерируется автоматически.*

```text
sp-lms/
├── config/
│   ├── __init__.py
│   ├── asgi.py
│   ├── celery.py
│   ├── schema.py
│   ├── settings.py
│   ├── tests.py
│   ├── urls.py
│   └── wsgi.py
├── deploy/
│   └── nginx/
│       └── sp-lms.conf
├── docs/
│   ├── api/
│   └── postman/
│       └── sp-lms.postman_collection.json
├── lms/
│   ├── fixtures/
│   │   └── courses.json
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   ├── 0002_course_owner_lesson_owner.py
│   │   ├── 0003_subscription.py
│   │   ├── 0004_ordering.py
│   │   ├── 0005_course_price.py
│   │   ├── 0006_course_updated_at_lesson_updated_at.py
│   │   └── __init__.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── paginators.py
│   ├── serializers.py
│   ├── services.py
│   ├── tasks.py
│   ├── tests.py
│   ├── urls.py
│   ├── validators.py
│   └── views.py
├── users/
│   ├── fixtures/
│   │   ├── groups.json
│   │   └── payments.json
│   ├── migrations/
│   │   ├── 0001_initial.py
│   │   ├── 0002_payment.py
│   │   ├── 0003_payment_stripe.py
│   │   └── __init__.py
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── managers.py
│   ├── models.py
│   ├── permissions.py
│   ├── serializers.py
│   ├── services.py
│   ├── tasks.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── coverage.txt
├── docker-compose.prod.yml
├── docker-compose.yml
├── Dockerfile
├── manage.py
├── pyproject.toml
├── README.md
├── readme_gen.py
└── uv.lock
```

</details>
<!-- СЕКЦИЯ_AUTO_STRUCTURE: КОНЕЦ -->

<div id="линтеры"></div>

### 🔍 Линтеры и форматирование

Проект использует `ruff` для линтинга и форматирования, `mypy` для проверки типов.

### Проверка кода

```bash
# Линтинг
uv run ruff check lms/ users/ config/

# Автоисправление ошибок
uv run ruff check --fix lms/ users/ config/

# Форматирование
uv run ruff format lms/ users/ config/

# Проверка типов
uv run mypy lms/ users/ config/
```

### 🧪 Тесты

Для тестовой базы пользователю PostgreSQL нужно право на создание БД: `ALTER USER "<DB_USER>" CREATEDB;`

```bash
# Запуск тестов
uv run python manage.py test

# Тесты с подсчётом покрытия
uv run coverage run manage.py test
uv run coverage report

# Тесты, отчёт покрытия в coverage.txt и обновление README
uv run python readme_gen.py
```

<!-- СЕКЦИЯ_AUTO_TEST: СТАРТ -->
<details>
<summary>📊 Результаты тестов и покрытие (развёрнуть)</summary>

### 📊 Результаты тестов

```
Ran 87 tests in 39.077s
OK
```

### 📈 Покрытие

```text
Name                   Stmts   Miss  Cover
------------------------------------------
config/__init__.py         2      0   100%
config/celery.py           6      0   100%
config/schema.py          15      0   100%
config/settings.py        43      1    98%
config/tests.py           15      0   100%
config/urls.py             8      1    88%
lms/__init__.py            0      0   100%
lms/admin.py              15      0   100%
lms/apps.py                5      0   100%
lms/models.py             41      3    93%
lms/paginators.py          7      0   100%
lms/serializers.py        30      1    97%
lms/services.py           10      0   100%
lms/tasks.py              11      0   100%
lms/tests.py             334      0   100%
lms/urls.py                7      0   100%
lms/validators.py         21      0   100%
lms/views.py              94      0   100%
users/__init__.py          0      0   100%
users/admin.py            11      0   100%
users/apps.py              5      0   100%
users/managers.py         21      9    57%
users/models.py           45      2    96%
users/permissions.py      25      0   100%
users/serializers.py      62      2    97%
users/services.py         49      0   100%
users/tasks.py             9      0   100%
users/tests.py           265      0   100%
users/urls.py              7      0   100%
users/views.py            81      0   100%
------------------------------------------
TOTAL                   1244     19    98%
```

> 📄 Отчёт покрытия также сохранён в [`coverage.txt`](coverage.txt)


</details>
<!-- СЕКЦИЯ_AUTO_TEST: КОНЕЦ -->

### Pre-commit hooks

```bash
# Установить hooks (выполняется автоматически перед каждым коммитом)
uv run pre-commit install

# Проверить все файлы вручную
uv run pre-commit run --all-files
```

<!-- СЕКЦИЯ_AUTO_API: СТАРТ -->
<details>
<summary>📚 Документация API (развёрнуть)</summary>

*Этот раздел генерируется автоматически из docstring.*

| Модуль | Функция/Класс | Краткое описание |
|--------|---------------|------------------|
| [**`config/schema.py`**](docs/api/config/schema.md) | | |
| | [🔧 id_parameter](docs/api/config/schema.md#id_parameter) | Описание ID объекта в пути запроса. |
| | [🔧 ordering_parameter](docs/api/config/schema.md#ordering_parameter) | Описание параметра сортировки; fields — допустимые значения, если их список ограничен. |
| [**`lms/admin.py`**](docs/api/lms/admin.md) | | |
| | [📦 CourseAdmin](docs/api/lms/admin.md#CourseAdmin) | Настройки админки для курсов. |
| | [📦 LessonAdmin](docs/api/lms/admin.md#LessonAdmin) | Настройки админки для уроков. |
| | [📦 SubscriptionAdmin](docs/api/lms/admin.md#SubscriptionAdmin) | Настройки админки для подписок. |
| [**`lms/apps.py`**](docs/api/lms/apps.md) | | |
| | [📦 LmsConfig](docs/api/lms/apps.md#LmsConfig) | Конфигурация приложения курсов и уроков. |
| [**`lms/models.py`**](docs/api/lms/models.md) | | |
| | [📦 Course](docs/api/lms/models.md#Course) | Модель курса. |
| | [📦 Course.Meta](docs/api/lms/models.md#Course-Meta) | Мета-параметры модели Course. |
| | [📦 Lesson](docs/api/lms/models.md#Lesson) | Модель урока. |
| | [📦 Lesson.Meta](docs/api/lms/models.md#Lesson-Meta) | Мета-параметры модели Lesson. |
| | [📦 Subscription](docs/api/lms/models.md#Subscription) | Модель подписки пользователя на обновления курса. |
| | [📦 Subscription.Meta](docs/api/lms/models.md#Subscription-Meta) | Мета-параметры модели Subscription. |
| [**`lms/paginators.py`**](docs/api/lms/paginators.md) | | |
| | [📦 MaterialsPaginator](docs/api/lms/paginators.md#MaterialsPaginator) | Постраничный вывод курсов и уроков. |
| [**`lms/serializers.py`**](docs/api/lms/serializers.md) | | |
| | [📦 LessonSerializer](docs/api/lms/serializers.md#LessonSerializer) | Сериализатор урока. |
| | [📦 LessonSerializer.Meta](docs/api/lms/serializers.md#LessonSerializer-Meta) | Мета-параметры сериализатора урока. |
| | [📦 CourseSerializer](docs/api/lms/serializers.md#CourseSerializer) | Сериализатор курса с количеством уроков, списком уроков и признаком подписки. |
| | [📦 CourseSerializer.Meta](docs/api/lms/serializers.md#CourseSerializer-Meta) | Мета-параметры сериализатора курса. |
| | [⚙️ CourseSerializer.get_lessons_count](docs/api/lms/serializers.md#CourseSerializer-get_lessons_count) | Возвращает количество уроков курса. |
| | [⚙️ CourseSerializer.get_is_subscribed](docs/api/lms/serializers.md#CourseSerializer-get_is_subscribed) | Возвращает True, если текущий пользователь подписан на обновления курса. |
| | [📦 SubscriptionSerializer](docs/api/lms/serializers.md#SubscriptionSerializer) | Сериализатор подписки: принимает ID курса. |
| | [📦 SubscriptionSerializer.Meta](docs/api/lms/serializers.md#SubscriptionSerializer-Meta) | Мета-параметры сериализатора подписки. |
| [**`lms/services.py`**](docs/api/lms/services.md) | | |
| | [🔧 is_notify_needed](docs/api/lms/services.md#is_notify_needed) | Возвращает True, если с прошлого обновления курса прошло больше UPDATE_NOTIFY_INTERVAL. |
| | [🔧 notify_subscribers](docs/api/lms/services.md#notify_subscribers) | Ставит в очередь рассылку подписчикам, если курс долго не обновлялся. |
| [**`lms/tasks.py`**](docs/api/lms/tasks.md) | | |
| | [🔧 send_course_update](docs/api/lms/tasks.md#send_course_update) | Отправляет подписчикам курса письмо об обновлении материалов. |
| [**`lms/validators.py`**](docs/api/lms/validators.md) | | |
| | [🔧 is_youtube_link](docs/api/lms/validators.md#is_youtube_link) | Проверяет, что ссылка ведёт на youtube.com или его поддомен. |
| | [📦 YoutubeLinkValidator](docs/api/lms/validators.md#YoutubeLinkValidator) | Запрещает ссылки на сторонние ресурсы в поле: допускаются только ссылки на youtube.com. |
| [**`lms/views.py`**](docs/api/lms/views.md) | | |
| | [📦 CourseViewSet](docs/api/lms/views.md#CourseViewSet) | CRUD курсов на основе ViewSet. |
| | [⚙️ CourseViewSet.get_queryset](docs/api/lms/views.md#CourseViewSet-get_queryset) | Модератор видит все курсы, остальные пользователи — только свои. |
| | [⚙️ CourseViewSet.get_permissions](docs/api/lms/views.md#CourseViewSet-get_permissions) | Возвращает права для текущего action. |
| | [⚙️ CourseViewSet.perform_create](docs/api/lms/views.md#CourseViewSet-perform_create) | Привязывает создаваемый курс к текущему пользователю. |
| | [⚙️ CourseViewSet.perform_update](docs/api/lms/views.md#CourseViewSet-perform_update) | Сохраняет курс и отправляет подписчикам письмо об обновлении. |
| | [📦 LessonCreateAPIView](docs/api/lms/views.md#LessonCreateAPIView) | Создание урока. Модератору недоступно. |
| | [⚙️ LessonCreateAPIView.perform_create](docs/api/lms/views.md#LessonCreateAPIView-perform_create) | Привязывает создаваемый урок к текущему пользователю. |
| | [📦 LessonListAPIView](docs/api/lms/views.md#LessonListAPIView) | Список уроков: модератору все, остальным только свои. |
| | [⚙️ LessonListAPIView.get_queryset](docs/api/lms/views.md#LessonListAPIView-get_queryset) | Модератор видит все уроки, остальные пользователи — только свои. |
| | [📦 LessonRetrieveAPIView](docs/api/lms/views.md#LessonRetrieveAPIView) | Просмотр урока: модератору или владельцу. |
| | [📦 LessonUpdateAPIView](docs/api/lms/views.md#LessonUpdateAPIView) | Редактирование урока: модератору или владельцу. |
| | [⚙️ LessonUpdateAPIView.perform_update](docs/api/lms/views.md#LessonUpdateAPIView-perform_update) | Сохраняет урок, отмечает курс обновлённым и отправляет подписчикам письмо об обновлении. |
| | [📦 LessonDestroyAPIView](docs/api/lms/views.md#LessonDestroyAPIView) | Удаление урока: только владельцу, модератору недоступно. |
| | [📦 SubscriptionAPIView](docs/api/lms/views.md#SubscriptionAPIView) | Подписка на обновления курса: повторный запрос по тому же курсу снимает подписку. |
| | [⚙️ SubscriptionAPIView.post](docs/api/lms/views.md#SubscriptionAPIView-post) | Создаёт подписку, если её нет, и удаляет, если она уже есть. |
| [**`manage.py`**](docs/api/manage.md) | | |
| | [🔧 main](docs/api/manage.md#main) | Run administrative tasks. |
| [**`users/admin.py`**](docs/api/users/admin.md) | | |
| | [📦 CustomUserAdmin](docs/api/users/admin.md#CustomUserAdmin) | Настройки админки для пользователей. |
| | [📦 PaymentAdmin](docs/api/users/admin.md#PaymentAdmin) | Настройки админки для платежей. |
| [**`users/apps.py`**](docs/api/users/apps.md) | | |
| | [📦 UsersConfig](docs/api/users/apps.md#UsersConfig) | Конфигурация приложения пользователей. |
| [**`users/managers.py`**](docs/api/users/managers.md) | | |
| | [📦 CustomUserManager](docs/api/users/managers.md#CustomUserManager) | Менеджер пользователей, использующий email вместо username. |
| | [⚙️ CustomUserManager.create_user](docs/api/users/managers.md#CustomUserManager-create_user) | Создаёт и сохраняет обычного пользователя. |
| | [⚙️ CustomUserManager.create_superuser](docs/api/users/managers.md#CustomUserManager-create_superuser) | Создаёт и сохраняет суперпользователя. |
| [**`users/models.py`**](docs/api/users/models.md) | | |
| | [📦 CustomUser](docs/api/users/models.md#CustomUser) | Кастомная модель пользователя с авторизацией по email. |
| | [📦 CustomUser.Meta](docs/api/users/models.md#CustomUser-Meta) | Мета-параметры модели CustomUser. |
| | [📦 Payment](docs/api/users/models.md#Payment) | Модель платежа за курс или отдельный урок. |
| | [📦 Payment.PaymentMethod](docs/api/users/models.md#Payment-PaymentMethod) | Способы оплаты. |
| | [📦 Payment.Status](docs/api/users/models.md#Payment-Status) | Статусы оплаты. |
| | [📦 Payment.Meta](docs/api/users/models.md#Payment-Meta) | Мета-параметры модели Payment. |
| [**`users/permissions.py`**](docs/api/users/permissions.md) | | |
| | [🔧 is_moderator](docs/api/users/permissions.md#is_moderator) | Возвращает True, если пользователь авторизован и входит в группу модераторов. |
| | [📦 IsModer](docs/api/users/permissions.md#IsModer) | Пользователь входит в группу модераторов. |
| | [⚙️ IsModer.has_permission](docs/api/users/permissions.md#IsModer-has_permission) | Проверяет, что пользователь состоит в группе модераторов. |
| | [⚙️ IsModer.has_object_permission](docs/api/users/permissions.md#IsModer-has_object_permission) | Проверяет членство в группе модераторов и на уровне объекта. |
| | [📦 IsOwner](docs/api/users/permissions.md#IsOwner) | Пользователь является владельцем объекта. |
| | [⚙️ IsOwner.has_object_permission](docs/api/users/permissions.md#IsOwner-has_object_permission) | Проверяет, что объект принадлежит текущему пользователю. |
| | [📦 IsProfileOwner](docs/api/users/permissions.md#IsProfileOwner) | Пользователь работает со своим профилем. |
| | [⚙️ IsProfileOwner.has_object_permission](docs/api/users/permissions.md#IsProfileOwner-has_object_permission) | Проверяет, что профиль принадлежит текущему пользователю. |
| | [📦 IsPaymentOwner](docs/api/users/permissions.md#IsPaymentOwner) | Пользователь работает со своим платежом. |
| | [⚙️ IsPaymentOwner.has_object_permission](docs/api/users/permissions.md#IsPaymentOwner-has_object_permission) | Проверяет, что платёж принадлежит текущему пользователю. |
| [**`users/serializers.py`**](docs/api/users/serializers.md) | | |
| | [📦 PaymentSerializer](docs/api/users/serializers.md#PaymentSerializer) | Сериализатор платежа. |
| | [📦 PaymentSerializer.Meta](docs/api/users/serializers.md#PaymentSerializer-Meta) | Мета-параметры сериализатора платежа. |
| | [📦 PaymentCreateSerializer](docs/api/users/serializers.md#PaymentCreateSerializer) | Сериализатор запроса на оплату курса: принимает ID курса. |
| | [⚙️ PaymentCreateSerializer.validate_course](docs/api/users/serializers.md#PaymentCreateSerializer-validate_course) | Проверяет, что у курса указана цена. |
| | [📦 PaymentStripeSerializer](docs/api/users/serializers.md#PaymentStripeSerializer) | Сериализатор платежа через Stripe: данные платежа и ссылка на оплату. |
| | [📦 PaymentStripeSerializer.Meta](docs/api/users/serializers.md#PaymentStripeSerializer-Meta) | Мета-параметры сериализатора платежа через Stripe. |
| | [📦 PaymentHistorySerializer](docs/api/users/serializers.md#PaymentHistorySerializer) | Сериализатор платежа для истории в профиле: с названиями курса, урока, способа и статуса оплаты. |
| | [📦 PaymentHistorySerializer.Meta](docs/api/users/serializers.md#PaymentHistorySerializer-Meta) | Мета-параметры сериализатора истории платежей. |
| | [📦 UserProfileSerializer](docs/api/users/serializers.md#UserProfileSerializer) | Сериализатор профиля пользователя с историей платежей. |
| | [📦 UserProfileSerializer.Meta](docs/api/users/serializers.md#UserProfileSerializer-Meta) | Мета-параметры сериализатора профиля. |
| | [📦 UserPublicSerializer](docs/api/users/serializers.md#UserPublicSerializer) | Сериализатор чужого профиля: только общая информация, без фамилии, пароля и платежей. |
| | [📦 UserPublicSerializer.Meta](docs/api/users/serializers.md#UserPublicSerializer-Meta) | Мета-параметры публичного сериализатора профиля. |
| | [📦 UserRegisterSerializer](docs/api/users/serializers.md#UserRegisterSerializer) | Сериализатор регистрации пользователя. |
| | [📦 UserRegisterSerializer.Meta](docs/api/users/serializers.md#UserRegisterSerializer-Meta) | Мета-параметры сериализатора регистрации. |
| | [⚙️ UserRegisterSerializer.validate_email](docs/api/users/serializers.md#UserRegisterSerializer-validate_email) | Проверяет, что пользователь с таким email ещё не зарегистрирован. |
| | [⚙️ UserRegisterSerializer.validate](docs/api/users/serializers.md#UserRegisterSerializer-validate) | Проверяет пароль стандартными валидаторами Django. |
| | [⚙️ UserRegisterSerializer.create](docs/api/users/serializers.md#UserRegisterSerializer-create) | Создаёт пользователя с хешированным паролем. |
| [**`users/services.py`**](docs/api/users/services.md) | | |
| | [📦 StripeServiceError](docs/api/users/services.md#StripeServiceError) | Ошибка платёжного сервиса: Stripe недоступен или отклонил запрос. |
| | [🔧 handle_stripe_errors](docs/api/users/services.md#handle_stripe_errors) | Подставляет ключ API и превращает ошибки Stripe в ответ API с понятным текстом. |
| | [🔧 convert_to_cents](docs/api/users/services.md#convert_to_cents) | Переводит сумму в копейки: Stripe принимает цену в минимальных единицах валюты. |
| | [🔧 create_stripe_product](docs/api/users/services.md#create_stripe_product) | Создаёт продукт в Stripe для курса и возвращает ответ Stripe. |
| | [🔧 create_stripe_price](docs/api/users/services.md#create_stripe_price) | Создаёт цену продукта в Stripe и возвращает ответ Stripe. Сумма передаётся в копейках. |
| | [🔧 create_stripe_session](docs/api/users/services.md#create_stripe_session) | Создаёт сессию оплаты в Stripe и возвращает ответ Stripe со ссылкой на оплату в поле url. |
| | [🔧 retrieve_stripe_session](docs/api/users/services.md#retrieve_stripe_session) | Получает сессию оплаты из Stripe и возвращает ответ Stripe. |
| | [🔧 get_payment_status](docs/api/users/services.md#get_payment_status) | Возвращает статус платежа по данным сессии оплаты из Stripe. |
| [**`users/tasks.py`**](docs/api/users/tasks.md) | | |
| | [🔧 block_inactive_users](docs/api/users/tasks.md#block_inactive_users) | Блокирует пользователей, которые не заходили дольше INACTIVE_PERIOD. Возвращает число заблокированных. |
| [**`users/views.py`**](docs/api/users/views.md) | | |
| | [📦 UserRegisterAPIView](docs/api/users/views.md#UserRegisterAPIView) | Регистрация нового пользователя. Доступна без авторизации. |
| | [📦 UserTokenObtainPairView](docs/api/users/views.md#UserTokenObtainPairView) | Получение пары JWT-токенов. Доступно без авторизации. |
| | [📦 UserTokenRefreshView](docs/api/users/views.md#UserTokenRefreshView) | Обновление access-токена по refresh. Доступно без авторизации. |
| | [📦 UserViewSet](docs/api/users/views.md#UserViewSet) | Профили пользователей: смотреть можно любой, редактировать и удалять только свой. |
| | [⚙️ UserViewSet.get_permissions](docs/api/users/views.md#UserViewSet-get_permissions) | Возвращает права для текущего action. |
| | [⚙️ UserViewSet.is_own_profile](docs/api/users/views.md#UserViewSet-is_own_profile) | Проверяет, что запрошен профиль текущего пользователя. |
| | [⚙️ UserViewSet.get_serializer_class](docs/api/users/views.md#UserViewSet-get_serializer_class) | Свой профиль отдаётся полностью, чужой и список — только общая информация. |
| | [📦 PaymentListAPIView](docs/api/users/views.md#PaymentListAPIView) | Список платежей с фильтрацией по курсу, уроку, способу оплаты и сортировкой по дате. |
| | [📦 PaymentCreateAPIView](docs/api/users/views.md#PaymentCreateAPIView) | Оплата курса через Stripe: создаёт платёж и возвращает ссылку на оплату. |
| | [⚙️ PaymentCreateAPIView.post](docs/api/users/views.md#PaymentCreateAPIView-post) | Создаёт платёж в системе и сессию оплаты в Stripe. |
| | [📦 PaymentStatusAPIView](docs/api/users/views.md#PaymentStatusAPIView) | Проверка статуса оплаты в Stripe с сохранением статуса в платеже. |
| | [⚙️ PaymentStatusAPIView.retrieve](docs/api/users/views.md#PaymentStatusAPIView-retrieve) | Получает статус сессии из Stripe и синхронизирует его с платежом. |

> 📘 **Полная документация** доступна в папке [`docs/api`](docs/api).

</details>
<!-- СЕКЦИЯ_AUTO_API: КОНЕЦ -->

<div id="to-do"></div>

## To do

- [x] Структура проекта, `pyproject.toml`, `.gitignore`, uv, линтеры
- [x] Инициализация Django-проекта, подключение DRF
- [x] Подключение PostgreSQL, настройка `.env`
- [x] Приложение users, модель `CustomUser` с email как `USERNAME_FIELD`
- [x] Поля пользователя: телефон, город, аватар
- [x] Кастомный менеджер `CustomUserManager`
- [x] Приложение lms, модели `Course` и `Lesson` со связью один-ко-многим
- [x] Миграции и регистрация в админке
- [x] Сериализаторы `CourseSerializer`, `LessonSerializer`, `UserProfileSerializer`
- [x] CRUD курсов на `ModelViewSet`
- [x] CRUD уроков на Generic-классах
- [x] Редактирование профиля пользователя на Generic (доп. задание)
- [x] Раздача медиафайлов в режиме DEBUG
- [x] Проверка эндпоинтов в Postman, экспорт коллекции
- [x] Проверить линтеры (`ruff`, `mypy`), pre-commit
- [x] Обновить README
- [x] Поле `lessons_count` в сериализаторе курса через `SerializerMethodField`
- [x] Вложенный вывод уроков в сериализаторе курса
- [x] Модель `Payment` в приложении users
- [x] Фикстуры курсов, уроков, пользователей и платежей
- [x] Эндпоинт списка платежей с фильтрацией (`django-filter`) и сортировкой по дате
- [x] История платежей в профиле пользователя (доп. задание)
- [x] JWT-авторизация, `IsAuthenticated` по умолчанию
- [x] Регистрация и CRUD пользователей
- [x] Группа модераторов, `IsModer`, фикстура групп
- [x] Права по action во ViewSet и `permission_classes` в Generic
- [x] Поле владельца в курсе и уроке, `perform_create`, `IsOwner`
- [x] Ограничение профилей: чужой — только общая информация, правка только своего (доп. задание)
- [x] Валидатор ссылок на youtube.com для курсов и уроков
- [x] Модель подписки на обновления курса, эндпоинт подписки, признак `is_subscribed`
- [x] Пагинация курсов и уроков
- [x] Тесты CRUD уроков и подписки, отчёт покрытия `coverage.txt`
- [x] Тесты на все эндпоинты проекта (доп. задание)
- [x] Документация API: drf-spectacular, Swagger и Redoc
- [x] Ручные описания эндпоинтов, параметров и ошибок
- [x] Цена курса
- [x] Модель платежа под Stripe: ID продукта, цены, сессии, ссылка на оплату, статус
- [x] Сервисные функции Stripe: продукт, цена, сессия оплаты
- [x] Эндпоинт оплаты курса через Stripe
- [x] Проверка статуса оплаты в Stripe (доп. задание)
- [x] Тесты оплаты с подменой Stripe
- [x] Настройка Celery и celery-beat, Redis и почта через `.env`
- [x] Рассылка подписчикам об обновлении курса через Celery
- [x] Рассылка не чаще раза в 4 часа, учёт обновления уроков (доп. задание)
- [x] Периодическая блокировка пользователей, не заходивших больше месяца
- [x] Тесты задач Celery и расписания
- [x] Dockerfile и `.dockerignore`
- [x] Docker Compose: web, PostgreSQL, Redis, Celery worker и celery-beat
- [x] Gunicorn, `STATIC_ROOT`, настройки для работы за Nginx
- [x] `.env.template` вместо `.env.example`
- [x] `docker-compose.prod.yml` с лимитами памяти и конфиг Nginx
- [x] Настройка сервера: SSH по ключу, UFW, Docker, Nginx
- [x] GitHub Actions: линт, тесты, сборка образа и деплой на сервер

<div id="команда-проекта"></div>

## Команда проекта

- Matvey Bakirov — [mabakirov@gmail.com](mailto:mabakirov@gmail.com) — Back-End Engineer