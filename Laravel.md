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

```bash
php artisan migrate
```
