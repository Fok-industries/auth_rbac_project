# Custom Auth + RBAC (Django + DRF + Postgres)

Это готовый проект под тестовое задание: собственная аутентификация + авторизация (RBAC), без использования готовых JWT/Session решений DRF "из коробки".

## Что реализовано
- Регистрация / Логин / Логаут (bcrypt + PyJWT)
- Идентификация пользователя по `Authorization: Bearer <token>`
- Реальный logout через таблицу `sessions` (jti в БД → revoked_at)
- Профиль пользователя (`/api/users/me`): просмотр/обновление/soft-delete (`is_active=false`)
- RBAC:
  - roles
  - business_elements
  - access_role_rules
  - user_roles
- Админское API для управления ролями/элементами/правилами (только роль `admin`)
- Mock бизнес-ресурсы: `/api/products`, `/api/orders`

## Быстрый старт (Windows/macOS/Linux)
1) Установи Python 3.11+ и Docker Desktop.
2) Скопируй `.env.example` в `.env` и оставь значения как есть (для демо).
3) Подними Postgres:
   ```bash
   docker compose up -d db
   ```
4) Виртуальное окружение + зависимости:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # macOS/Linux:
   # source .venv/bin/activate

   pip install -r requirements.txt
   ```
5) Миграции + тестовые данные:
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   python manage.py seed_demo
   ```
6) Запуск:
   ```bash
   python manage.py runserver
   ```

Сервер: http://127.0.0.1:8000

## Проверка (кратко)
- POST `/api/auth/login`  body: `{"email":"user@example.com","password":"password123"}`
- В ответе `access_token`.
- GET `/api/orders` с заголовком:
  `Authorization: Bearer <access_token>`
  - 200 OK (для user есть доступ к orders)
- GET `/api/products` с токеном user:
  - 403 Forbidden (прав нет)
- GET `/api/orders` без токена:
  - 401 Unauthorized
- POST `/api/auth/logout` с токеном:
  - 200 OK, после этого токен перестанет работать (session revoked)

Админ:
- логин `admin@example.com / password123`
- GET `/api/admin/access-rules` → список правил
