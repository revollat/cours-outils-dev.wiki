![outils](https://pbs.twimg.com/media/B9uruEiIYAAmuiI.jpg)

# Introduction

* _Ce dont il sera question dans ce cours s'applique à tous les technologies (excepté ce qui concerne composer qui est spécifique au monde PHP)_

* _Ce cours n'a pas vocation à être exhaustif il est destiné à vous lancer sur ces outils, vous montrer comment trouver de l'information pour vous aider à démarrer et surtout à **vous donner envie de les utiliser**_

* Les machines perso deviennent de plus en plus puissantes.  
Permettent de reproduire un environnement de développement pour une application complexe en local.

* Les applications web évoluent: constituée d'une nuée de composants/sercies qui peuvent être répartis dans Internet (a.k.a "Le Cloud")

    * API RESTful / découpage en "service" ([Architecture orientée services](http://fr.wikipedia.org/wiki/Architecture_orient%C3%A9e_services))
    * Instances distribuée d'une même application
    * Des développeurs dans plusieurs pays
    * On à tendance à appeler ça une "[stack](http://stackshare.io/trending/stacks)"

* _Découvrons ces outils qui vont permettre de se concentrer sur l'essentiel dans vos développement et donc laissez libre cours à l'inventivité et l'imagination !_

* Tout ça est rendu possible par l'Open Source (et pour l'Open Source)

## Les outils

### Git

* Gestion de code source

* Travail collaboratif décentralisé

* Facilite les développements Open Source (cf. pull request dans github)

### Composer

* Dépôt centralisé de lib/class PHP (comme PEAR à son époque, mais en beaucoup plus évolué)

* Facilité d'installation et de mise à jour d'une librairie

* Plus besoin d'embarquer le code source "en dur" dans son projet

* Autoloading des classes / Standards PSR

### Docker

* VM "light"

* Lancer n'importe quel appli en local en une seule commande !

* Pas besoin d'installer les dépendances sur la machine hôte

* Utilisable sous linux (en natif) mais aussi sous Windows et Mac (avec une petite astuce)

* Les containers peuvent être facilement déployer sur n'importe ou :  
comme pour les transports via cargos, trains, avions, .... le conteneur est une "boite standardisé" facilement transportable)

## Les "best practices"

Cf. [[best practices|best-practices]]

# Git

Cf. [[git|git]]