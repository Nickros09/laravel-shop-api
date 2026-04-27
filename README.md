# Laravel Shop API

## Технологии
- PHP 8.4 / Laravel 12
- PostgreSQL 16
- Docker / Docker Compose
- RabbitMQ (очереди)
- PHPUnit (тесты)

## Запуск проекта
```bash
git clone ...
cd laravel-shop-api
docker-compose up -d --build
docker-compose exec php composer install
docker-compose exec php php artisan migrate
