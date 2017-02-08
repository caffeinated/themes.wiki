Begin by installing the package through Composer:

```
composer require caffeinated/themes
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file:

#### Service Provider
```php
Caffeinated\Themes\ThemesServiceProvider::class,
```

#### Facade
```php
'Theme' => Caffeinated\Themes\Facades\Theme::class
```

And that's it! With your coffee in reach, start building some awesome themes!