# E-commerce Dashboard (Laravel)

The admin panel for an online store: products, brands, categories, orders, comments and messages behind an admin login.

## Features

- Admin authentication with a dedicated guard and middleware
- Products CRUD with images, price and stock
- Brands and categories CRUD
- Orders: list, view and update status
- Comments moderation
- Customer messages inbox
- An admin privileges table (`Priv` model) alongside the admin accounts

## Stack

- PHP 7.3+, Laravel 8
- MySQL
- Blade with Bootstrap (laravel/ui)
- Laravel Sanctum

## Run it locally

```bash
git clone https://github.com/mahmoudabdallatief/E-commerce-Project-Dashboard.git
cd E-commerce-Project-Dashboard
composer install
cp .env.example .env
php artisan key:generate
# set DB_* in .env
php artisan migrate        # or import the SQL dump if the repo has one
php artisan serve
```

## Notes

The customer-facing storefront is [E-commerce-Project-Interface](https://github.com/mahmoudabdallatief/E-commerce-Project-Interface). Both share the same data model.
