* Symfony HTTPfoundation
* Monolog
* Twig
* Doctrine Dbal

# Autoloading

éviter d'avoir à inclure tous les fichiers PHP qui contiennent les définitions des classes.

On peut utiliser l'autoloading "à la main" :

```php
<?php
function __autoload($class_name) {
    include $class_name . '.php';
}

$obj  = new MaClasse1();
$obj2 = new MaClasse2();
?>
```

Un peu plus propre en gérant les erreurs :

```php
<?php
function __autoload($name) {
    echo "Tentative de chargement de $name.\n";
    throw new MissingException("Impossible de charger $name.");
}

try {
    $obj = new NonLoadableClass();
} catch (Exception $e) {
    echo $e->getMessage(), "\n";
}
?>
```

Avec `spl_autoload_register` on peut appeler une "chaine" d'autoloaders :

```php
<?php
function autoloadModel($className) {
    $filename = "models/" . $className . ".php";
    if (is_readable($filename)) {
        require $filename;
    }
}
 
function autoloadController($className) {
    $filename = "controllers/" . $className . ".php";
    if (is_readable($filename)) {
        require $filename;
    }
}
 
spl_autoload_register("autoloadModel");
spl_autoload_register("autoloadController");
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