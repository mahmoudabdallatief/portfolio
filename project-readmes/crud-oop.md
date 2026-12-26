# CRUD with object-oriented PHP

Create, read, update and delete products in MySQL, written with OOP PHP instead of a framework.

## What it shows

- A `DataBase` class holding the mysqli connection and the table name, with `selectAll`, `select`, `insert` and delete methods
- A Bootstrap page that lists the products and drives the operations
- One file, no dependencies - the point was the class design, not the framework

## Stack

- PHP (OOP, mysqli)
- MySQL (dump: `product .sql`)
- Bootstrap

## Run it locally

1. Put the files in your web root.
2. Import `product .sql` into MySQL and set the credentials at the top of the `DataBase` class.
3. Open `index.php`.

## Notes

A learning project from 2023. Written before I knew about prepared statements: the queries interpolate values straight into the SQL string. It stays in the repo as a starting point, and the same CRUD in Laravel is in my other projects.
