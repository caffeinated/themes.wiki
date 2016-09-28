As you do not have complete access to all the controllers within Spark without really digging under the hood, you may set the current active theme within your `AppServiceProvider`'s boot method:

```php
Theme::setLayout('layouts.default');
```

And finally, when building your views and extending the layout, you may use the `getLayout` method in place of `$theme_layout`:

```php
@extends(\Theme::getLayout())
```

Thanks to [@drjonnicholson](https://github.com/drjonnicholson) for sharing this information!