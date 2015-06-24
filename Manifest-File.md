Each theme can come supplied with a manifest file (`theme.json`) stored at the root of the theme, which can detail any supplemental details about the theme. Below is an example of what a theme manifest file could contain:

```json
{
	"slug": "bootstrap",
	"name": "Bootstrap",
	"author": "John Doe",
	"description": "This is an example bootstrap theme.",
	"version": "1.0.0"
}
```

The manifest file can store any "fields" that you'd like. These values can be retrieved and even set through a couple helper methods:

Get Manifest Properties
-----------------------
```php
echo Theme::getProperty('theme::property_key', 'default value if nothing is returned');
```

Set Manifest Properties
-----------------------
```php
Theme::setProperty('theme::property_key', 'new value to be set');
```