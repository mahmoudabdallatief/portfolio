# Products API in plain PHP

A small JSON API over MySQL written in plain PHP, with a jQuery page that consumes it.

## Files

- `index.php` - returns the products as JSON, joined with their category and brand; accepts `?cat=` to filter by category
- `cat.php` - returns the categories as JSON
- `display.html` + `script.js` - a jQuery page that calls the API and renders the products
- `product .sql` - database dump

## Stack

- PHP, mysqli
- MySQL
- jQuery 3.6

## Run it locally

1. Put the files in your web root.
2. Import `product .sql` into MySQL and set the connection details in `index.php` and `cat.php`.
3. Open `display.html`.

## Notes

A learning project from 2023: the point was to see what an API actually returns before using Laravel's resource classes. The Laravel version is [Laravel-api](https://github.com/mahmoudabdallatief/Laravel-api).
