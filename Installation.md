### Install through Composer.

```
composer require luminee/escalator  
```

## In Laravel

### Add service provider in your project's config/app.php file:

```php
Luminee\Escalator\ControllerServiceProvider::class
```

### Optimize the autoload file

```
php artisan optimize
```

## In Lumen

### Add service provider in your project's bootstrap/app.php file:

```php
$app->register(Luminee\Escalator\LumenServiceProvider::class)
```
> You must append after this:

```
$app->group(['namespace' => 'App\Http\Controllers'], function ($app) {
    require __DIR__.'/../app/Http/routes.php';
});
```