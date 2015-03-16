* Symfony HTTPfoundation
* Monolog
* Twig
* Doctrine Dbal

# Autoloading

éviter d'avoir à inclure tous les fichier php qui contiennent les définitions des classes.

On peut utiliser l'autoloading à la main :

```php
<?php
function __autoload($class_name) {
    include $class_name . '.php';
}

$obj  = new MaClasse1();
$obj2 = new MaClasse2();
?>
```

# Namespace

ezgzeg


# Composer

un fichier à inclure :

`require 'vendor/autoload.php';`

y'a plus qu'a utiliser les classes :

`$log = new Monolog\Logger('name');`

Ajouter vos propres classes :

{
    "autoload": {
        "psr-4": {"Acme\\": "src/"}
    }
}