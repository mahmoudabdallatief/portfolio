# E-commerce in plain PHP

An e-commerce site written in plain PHP with no framework, split into a storefront and a separate admin area. Built to understand what Laravel does for you.

## Features

**Storefront (`project/`)**
- Products by category and brand, product page with comments
- Cart (`chart.php`), add and remove items, checkout with orders
- Customer accounts: login, logout
- Contact form and messages

**Admin (`adminstrator/`)**
- Separate admin login and dashboard
- Products, brands and categories: list, add, edit, delete
- Orders and customer messages
- Comments moderation
- Admin users management
- Image uploads for products and brands

## Stack

- PHP (procedural) with mysqli
- MySQL (dump: `product.sql`)
- Bootstrap, jQuery
- No framework, no Composer dependencies

## Run it locally

1. Copy the folder into your web root (`htdocs` / `www`).
2. Import `product.sql` into MySQL.
3. Set the connection details in `project/include files/connect.php` and `adminstrator/sql/connect.php`.
4. Open `project/` for the storefront and `adminstrator/` for the admin area.

## Notes

This is the 2023 pre-framework version of the store. The Laravel version of the same idea is [E-commerce-Project-Interface](https://github.com/mahmoudabdallatief/E-commerce-Project-Interface).
