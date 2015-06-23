Caffeinated Themes comes bundled with a config file that you may publish and customize.

Publishing The Config File
--------------------------
To publish the bundled config file, simply run Laravel's `vendor:publish` Artisan command:

```
php artisan vendor:publish
```

This will copy the bundled config file to `config/themes.php`.

Configuration Options
---------------------

### Default Active Theme
Allows you to define the default active theme, if a theme is not manually set during runtime.

```php
'active' => 'bootstrap'
```

### Templating Engine
Allows you to define which templating engine you'd like use with your themes. Caffeinated Themes comes with support for both Blade and Twig.

```php
'engine' => 'blade'
```

#### Using Twig
Switching to Twig is pretty straight forward - there is only a small amount of set up you must do. After setting the engine config option to `twig`, you must install the Caffeinated Sapling package through Composer, and add it's service provider to your application.

##### Install Composer Package
Add the following to your Composer **require** config array, and run `composer update`:

```
"caffeinated/sapling": "~1.0"
```

##### Add Service Provider
Simply add the Caffeinated Sapling service provider to your app config file:

```php
'Caffeinated\Sapling\SaplingServiceProvider'
```

> **Notice:** The Caffeinated Sapling service provider *must* be defined **before** the Caffeinated Themes service provider.

And that's it! You have the full power of Twig within your themes and view files. All Laravel helpers and facades, as well as theme components are fully supported.

### Themes Path
Allows you to define the location in which your themes can be found.

```php
'path' => public_path('themes')
```

