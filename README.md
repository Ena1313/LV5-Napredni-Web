# Thesis Management App

A Laravel application for managing Bachelor's and Master's thesis topics, developed for the **Advanced Web Programming** course at FERIT (lab exercise 5).

The app handles users and their roles, adding thesis topics and student applications for them.

## Features

- Authentication (Laravel Breeze)
- Three user roles: admin, teacher, student
- Admin panel for managing users and their roles
- Teachers can add thesis topics (in Croatian and English)
- Students can browse topics and apply for up to 5 of them
- Teachers can accept one student per topic
- Multilingual support
- Simple interface with dark/light mode

## Technologies

- Laravel (PHP)
- Blade
- Tailwind CSS
- MySQL

## Installation

```bash
git clone https://github.com/Ena1313/LV5-Napredni-Web.git
cd LV5-Napredni-Web

composer install
cp .env.example .env
php artisan key:generate

npm install && npm run dev
```

Start MySQL, then run:

```bash
php artisan migrate
php artisan serve
```

User roles are set manually in the database via the `role` column (`admin`, `nastavnik` (teacher), `student`).
