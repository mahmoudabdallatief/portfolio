# Invoices System (Laravel)

An invoicing system for a small business: invoices with line items and attachments, roles and permissions, reports and Excel export.

## Features

- Invoices with header data, line items (`InvoiceDetail`) and file attachments
- Products and sections catalog
- A customers report built from the users table
- Roles and permissions per user (spatie/laravel-permission)
- Reports: invoices report and customers report, with Chart.js charts
- Excel export of invoices (maatwebsite/excel)
- Email notification when an invoice is added
- Auth scaffolding with password reset and email verification

## Stack

- PHP 7.3+, Laravel 8
- MySQL
- spatie/laravel-permission, maatwebsite/excel, fx3costa/laravelchartjs, laravelcollective/html
- Blade with Bootstrap (laravel/ui)

## Run it locally

```bash
git clone https://github.com/mahmoudabdallatief/Invoices-Project.git
cd Invoices-Project
composer install
cp .env.example .env
php artisan key:generate
# set DB_* and MAIL_* in .env
php artisan migrate        # or import the SQL dump if the repo has one
php artisan db:seed        # roles and permissions
php artisan serve
```
