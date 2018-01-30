If you want to define your routes manually, you should create a file called routes.php inside app directory. Then, return an assoc array to define the routes. The code you should write should be like this:
```php
//Filename: app/routes.php
<?php
return [
  '/'    => 'HomeController',
  'user' => 'UserController'
];
```

If this file is created, framework sees only this routes anymore. Auto-mapping is closed except the HomeController. If it is not defined here HomeController will be default main route for your website.