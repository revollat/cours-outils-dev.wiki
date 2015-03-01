# Best practices ?

### Je vous présente : Bill G., développeur web.

* Il développe sous Windows

    * Norme POSIX (1988), Pour standardiser l'Interface (API) UNIX :

        * Définition des programmes de bases
        * Organisation du système de fichiers, chemin (c'est pas c:\blabal\nooooooooooon, ni sous Linux ni sous Mac)
        * et bien plus encore ...
        * Sous Zindow$ : utilisez "Cygwin" qui offre un compatibilité POSIX.

* Son éditeur de texte préféré : Notepad

    * Pb encodage UTF-8
    * Pas coloration syntaxique
    * Pas de complétion de code
    * Pas de "gestion de projet"
    * What else ... à bannir, à moins d’être SM

* Lorsqu'il a besoin d'une fonctionnalité complexe il développe lui même sa classe de zéro

    * Des pb de sécurité / stabilité surgirons inévitablement
    * OK dans un but pédagogique, mais pas pour une vraie application web en production

* Parfois il récupère sur Internet un zip d'une libraire/classe PHP qu'il copie/colle dans son projet et va ajouter tous les `include` dans ces source .php

    * Maintenance très difficile (surtout si la même librairie est copié/collé dans différents projets)
    * Éventuellement pb de sécurité lié à une lib mal/pas testé
    * Écosystème deviens hétérogène

* Il envoi un zip de tout son projet à son pote graphiste Steve J. qui l'aide sur la partie design/css

    * Comment fusionner les modifications ensuite si le designer a du toucher aux même fichier que le développeur ? ... bon courage pour faire ça à la main sans foutre en l'air votre code source !  
Et encore on ne parle ici que de 2 personnes qui travaillent sur le projet ... ça pourrait être pire.

* Il fait de temps en temps des sauvegardes du dossier de son projet

    * Mouais ... ça peut limiter le dégâts, mais c'est du bricolage

### Quelques réflexions en plus

Où vont être utile les outils : Git, Docker, Composer ?

On aurait pu aussi parler :

* des tests : unitaires, fonctionnels...

* Des méthodes de déploiement de l'application en prod
