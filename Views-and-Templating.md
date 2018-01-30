The views are under the app/views directory. We use [Twig Template Engine](https://twig.symfony.com/).

Each controller has a template object inside and you can use to render template and share data to the templates.

```php
//Without Data
$this->template->render('template');

//With Data
$var = 10;
$this->template->render('template', ['variable' => $var])
```