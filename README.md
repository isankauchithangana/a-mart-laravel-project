# Laravel Admin Panel & E-Commerce Website

This repository contains two separate Laravel applications:
1. **Admin Panel** -- for managing products, categories, orders, and
users.
2. **E-Commerce Website** -- a front-end online shopping system with
cart, checkout, and customer login features.

Both systems work together to form a complete online shopping platform.

------------------------------------------------------------------------

## Features

### Admin Panel

-   Admin authentication (Login/Logout)
-   Dashboard
-   User & Role management
-   Product Management (Create, Update, Delete)
-   Category Management
-   Order Management
-   Product Image Uploading
-   Secure CRUD operations

### E-Commerce Website

-   Product listing & searching
-   Product categories
-   Shopping cart functionality
-   Checkout process
-   Customer registration & login
-   Customer profile & order history
-   Responsive front-end pages (mobile friendly)
-   Secure Laravel authentication

------------------------------------------------------------------------

## Folder Structure

    project-root/
       ├── admin-panel/        # Laravel Admin Panel
       └── ecommerce-site/     # Laravel E-Commerce 

------------------------------------------------------------------------

## Technologies Used

-   Laravel / PHP
-   MySQL Database
-   Blade Templates
-   HTML / CSS / JavaScript
-   Bootstrap 
-   Composer
-   Git & GitHub

------------------------------------------------------------------------

## Installation Guide

### 1. Clone the repository

    git clone https://github.com/isankauchithangana/a-mart-laravel-project.git

### 2. Navigate to each project

    cd admin-panel
    cd ecommerce-site

### 3. Install dependencies

    composer install

### 4. Copy environment file

    cp .env.example .env

### 5. Generate app key

    php artisan key:generate

### 6. Run migrations

    php artisan migrate

### 7. Start development server

    php artisan serve


