# 📚 Book Reviews - Laravel Project

A full-featured **Book Review System** built with Laravel 11, developed step-by-step following a structured course.

This project demonstrates advanced Laravel concepts including relationships, query scopes, caching, aggregations, and performance optimization.

---

## 📌 Project Overview

The Book Reviews system allows users to:

- Browse books
- View detailed book pages
- Add reviews and ratings
- See highest rated & popular books
- Filter books by title
- View recent reviews
- Experience optimized cached queries

---

## 🚀 Features

### 📖 Book Management
- Display list of books
- View single book details page
- Filter books by title
- Show ratings & review counts

---

### ⭐ Reviews System
- Add reviews for books
- Rate books using star system
- Count total reviews per book
- Display average ratings

---

### 📊 Advanced Query Features

- One-to-Many relationships (Book → Reviews)
- Aggregations (AVG ratings, review counts)
- Local Query Scopes
- Popular books logic
- Highest rated books logic
- Recently reviewed books

---

### ⚡ Performance Optimization

- Query caching system
- Cache invalidation strategy
- Optimized database queries
- Reduced N+1 problems

---

### 🎨 UI & Components

- Blade templating system
- Reusable Blade components
- Star rating component
- Responsive book listing UI

---

### 🚦 API & Backend Concepts

- Resource Controllers
- Scoped Resource Controllers
- Form handling
- Validation (for reviews)
- Rate limiting protection

---

## 🧱 Tech Stack

- Laravel 11
- MySQL
- Blade Templates
- Eloquent ORM
- Cache System (Redis / File cache)
- PHP 8+

---

## 📁 Project Structure

```
Books
  ↓
Reviews
  ↓
Ratings
  ↓
Aggregations
  ↓
Caching Layer
  ↓
Blade UI
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/USERNAME/book-reviews.git

cd book-reviews
```

Install dependencies:

```bash
composer install
npm install && npm run dev
```

Setup environment:

```bash
cp .env.example .env
php artisan key:generate
```

Run migrations & seeders:

```bash
php artisan migrate --seed
```

Start server:

```bash
php artisan serve
```

---

## 🗄 Database Design

### 📖 Books Table
- id
- title
- description
- created_at

### ⭐ Reviews Table
- id
- book_id (FK)
- rating (1–5)
- review_text
- created_at

---

## 🔗 Relationships

```
Book
  hasMany → Reviews

Review
  belongsTo → Book
```

---

## 📊 Advanced Features Explained

### 🔥 Popular Books
Based on number of reviews.

### ⭐ Highest Rated Books
Based on average rating.

### 🆕 Recent Reviews
Books sorted by latest reviews.

---

## ⚡ Caching Strategy

- Cache books list queries
- Cache popular books results
- Cache highest rated books
- Invalidate cache on new review

---

## 🧠 Laravel Concepts Used

- Eloquent Relationships
- Query Scopes
- Aggregation Functions
- Resource Controllers
- Route Model Binding
- Blade Components
- Form Requests
- Caching System
- Rate Limiting

---

## 🎯 Learning Outcomes

After this project, you will understand:

- How relational databases work in Laravel
- How to build review/rating systems
- How to optimize queries for performance
- How to use caching effectively
- How to structure scalable Laravel apps

---

## 🚀 Future Improvements

- User authentication system
- Book recommendation engine
- REST API version of project
- Admin dashboard
- Advanced search (full-text search)
- Book categories & tags

---

## 👨‍💻 Author

This project is part of a Laravel 11 learning series focused on building real-world scalable backend applications.
