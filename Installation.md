Begin by installing the package through Composer. Depending on what version of Laravel you are using (5.0 or 5.1), you'll want to pull in the `~1.0` or `~2.0` release, respectively:

#### Laravel 5.0.x
```
composer require caffeinated/themes=~1.0
```

#### Laravel 5.1.x
```
composer require caffeinated/themes=~2.0
```

Once this operation is complete, simply add both the service provider and facade classes to your project's `config/app.php` file:

#### Laravel 5.0.x
##### Service Provider
```php
'Caffeinated\Themes\ThemesServiceProvider',
```

##### Facade
```php
'Theme' => 'Caffeinated\Themes\Facades\Theme',
'Component' => 'Caffeinated\Themes\Facades\Component',
```

#### Laravel 5.1.x
##### Service Provider
```php
Caffeinated\Themes\ThemesServiceProvider::class,
```

##### Facade
```php
'Theme' => Caffeinated\Themes\Facades\Theme::class,
'Component' => Caffeinated\Themes\Facades\Component::class,
```

And that's it! With your coffee in reach, start building some awesome themes!