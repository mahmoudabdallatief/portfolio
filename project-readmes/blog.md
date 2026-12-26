# Blog Platform (Laravel + Livewire)

A blog with an admin panel: posts, categories, subcategories, comments and settings.

## Features

- Posts with categories, subcategories and types
- Comments, rendered and posted through Livewire components
- Admin panel for posts, categories and authors
- Site settings and social links stored in the database
- Email sending (`app/Mail/SendEmail.php`)
- Custom validation rule for email addresses with dots
- Public post listing with Livewire (`ShowPosts`)

## Stack

- PHP 7.3+, Laravel 8
- MySQL (SQL dump included: `blog .sql`)
- Livewire
- Blade with Bootstrap (laravel/ui)
- Symfony Mailgun mailer

## Run it locally

```bash
git clone https://github.com/mahmoudabdallatief/Blog-Project.git
cd Blog-Project
composer install
cp .env.example .env
php artisan key:generate
# set DB_* and MAIL_* in .env
# import "blog .sql" into the database, then:
php artisan serve
```
