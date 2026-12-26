# Laravel API (JWT)

A REST API with token authentication, built with Laravel.

## Features

- Login and logout for two separate guards, admin and user, using JWT (`tymon/jwt-auth`)
- Category endpoints: list main categories, get a category by id, change its status
- Profile endpoint returning the authenticated user
- Custom middleware: `checkPassword` (a shared client password on every request), `changeLanguage` (sets the response language) and `auth.guard`
- Shared JSON response helpers in `app/Http/Traits/GeneralTrait.php`
- SQL dump included (`api.sql`)

## Stack

- PHP 7.3+, Laravel 8
- MySQL
- tymon/jwt-auth
- Laravel Sanctum

## Run it locally

```bash
git clone https://github.com/mahmoudabdallatief/Laravel-api.git
cd Laravel-api
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
# set DB_* in .env, import api.sql
php artisan serve
```

## Endpoints

Routes are defined in `routes/api.php`; all of them are POST. Protected routes expect `Authorization: Bearer <token>`.
