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

### The PEAR Coding Standard

`Zend_Translate` définie dans `file Zend/Translate.php`

Exemlpe d'autoloader :

```php
<?php
function __autoload($className) {
    $extensions = array(".php", ".class.php", ".inc");
    $paths = explode(PATH_SEPARATOR, get_include_path());
    $className = str_replace("_" , DIRECTORY_SEPARATOR, $className);
    foreach ($paths as $path) {
        $filename = $path . DIRECTORY_SEPARATOR . $className;
        foreach ($extensions as $ext) {
            if (is_readable($filename . $ext)) {
                require_once $filename . $ext;
                break;
           }
       }
    }
}
```

### Standard PSR

http://www.php-fig.org/psr/psr-4/


# Namespace

https://www.youtube.com/watch?v=d1kDT8YFAhI

# Composer

Téléchargement de packages/librairies, gestion de dépendances, MàJ, autoloading.

The problem that Composer solves is this:

a) You have a project that depends on a number of libraries.

b) Some of those libraries depend on other libraries.

c) You declare the things you depend on.

d) Composer finds out which versions of which packages need to be installed, and installs them (meaning it downloads them into your project).

### Usage basique

```json
{
    "require": {
        "monolog/monolog": "1.2.*"
    }
}
```

un fichier à inclure :

`require 'vendor/autoload.php';`

y'a plus qu'a utiliser les classes :

`$log = new Monolog\Logger('name');`

Ajouter vos propres classes :

```json
{
    "autoload": {
        "psr-4": {"Acme\\": "src/"}
    }
}
```

### fichier composer.lock

### site packagist

### Libs à tester

* Symfony HTTPfoundation
* Monolog
* Twig
* Doctrine Dbal
* Swiftmailer 
* Symfony\Yaml


http://www.phptherightway.com/

en français :
http://eilgin.github.io/php-the-right-way/
