# Book Review System

A Laravel 10 web application for browsing books and their reviews. It supports searching by title and sorting books with popularity and rating filters.

## Features

- Browse book listings and individual book pages
- Search books by title
- Display review counts and average ratings
- Filter popular and highest-rated books over recent time periods
- Cache book listings and book detail data
- Use Eloquent relationships and query scopes for books and reviews

The current web routes serve book pages. This repository does not currently document a book-review API or provide API endpoints for creating reviews.

## Tech stack

- Laravel 10
- PHP 8.1+
- MySQL or another Laravel-supported database
- Blade and Laravel Vite tooling

## Setup

```bash
git clone https://github.com/mohamedgamal22001/book-review.git
cd book-review
composer install
cp .env.example .env
php artisan key:generate
```

Set the database connection in `.env`, then run:

```bash
php artisan migrate
npm install
npm run build
php artisan serve
```
