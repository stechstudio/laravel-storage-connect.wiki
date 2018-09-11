### Install the composer package

```
composer require stechstudio/laravel-storage-connect
```

### Add service provider (older versions of Laravel)
If you are using a version of Laravel earlier than 5.5, you will need to manually add the service provider and facade to your config/app.php file:

```php
'providers' => [
    ...
    STS\StorageConnect\StorageConnectServiceProvider::class,
]
```

```php
'aliases' => [
    ...
    'StorageConnect' => STS\StorageConnect\StorageConnectFacade::class,
]
```