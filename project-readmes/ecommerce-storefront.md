# E-commerce Storefront (Laravel)

The customer-facing side of an online store: browse, search, cart, checkout with Paymob, and order history.

## Features

- Product listing by category and brand, single product page with gallery and comments
- Search
- Ratings per product
- Cart with quantity updates
- Checkout and orders, with order details stored per line item
- Paymob payment gateway integration
- Customer accounts: signup, login, contact form

## Stack

- PHP 7.3+, Laravel 8
- MySQL
- Blade with Bootstrap (laravel/ui)
- Paymob (`samir-hussein/paymob`) for card payments
- Laravel Sanctum

## Run it locally

```bash
git clone https://github.com/mahmoudabdallatief/E-commerce-Project-Interface.git
cd E-commerce-Project-Interface
composer install
cp .env.example .env
php artisan key:generate
# set DB_* and the PAYMOB_* keys in .env
php artisan migrate        # or import the SQL dump if the repo has one
php artisan serve
```

## Notes

The admin side of the same store lives in [E-commerce-Project-Dashboard](https://github.com/mahmoudabdallatief/E-commerce-Project-Dashboard).
