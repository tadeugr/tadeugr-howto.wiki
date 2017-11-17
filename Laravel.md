# Create project

```bash
composer create-project --prefer-dist laravel/laravel Laravel55
```

Copy .env

```bash
cp .env.example .env
```

Generate app key

```bash
php artisan key:generate
```

Create DB tables

```bash
php artisan migrate
```

# Create model

```bash
php artisan make:model Product -m
```

Edit ```database/migrations/DATE_create_product_table.php```

Apply changes

```bash
php artisan migrate
```

# Create controller

```bash
php artisan make:controller ProductController --resource
```

# Start dev server

```bash
php artisan serve
```

# Tutorial

https://appdividend.com/2017/08/20/laravel-5-5-tutorial-example/