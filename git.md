# Introduction

Git est un système de gestion de code source décentralisé créer en 2005 par Linus Torvald

* Manipuler vos fichiers sans peur de les "perdre" des données (Historique des modifications)
* Tester plusieurs idées en "parallèle" ("Branches" dans Git)
* Travailler là dessus avec vos amis (concept de "Remote")

Github est un service web d'hébergement et de gestion de développement de logiciels, utilisant le logiciel de gestion de versions Git.

**[Vidéo évolution code source symfony2](https://www.youtube.com/watch?v=w1C0TjCr76I)**

# Démo time !

## En local

* Création d'un dossier avec un fichier import projet dans SmartGit
* Modif fichier + add + commit
* Modif du fichier + création d'un nouveau (faire 2 commit)
* Push vers github

## Sur serveur distant

* Clone du projet github
* modif + add + commit + push

* Retour en local faire un pull

# Fonctionnement interne de git (ou git démystifié)

## Concept de Hash (MD5, SHA1, ...)

Exemple : 
    echo -e 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam aliquam erat tellus, at mollis ex lacinia tincidunt.' | shasum

## Inside GIt

    git clone https://github.com/revollat/test-git-cours.git

Historique des commits :

    git log --oneline

Voir contenu du commit :

    git cat-file -p 0cdab91

Voir contenu du tree :

    git cat-file -p f71c694ccafe9fd54497742552ab9ad7438da2e1

Voir contenu du tree "dir/"

    git cat-file -p b5f9dfb8fcf3c3d93ca64ee918bc9a550060b3a2

Nous constatons que les 2 fichiers "autre.html" et "dir/page.html" on le meme hash

contenu du hash :

    git cat-file -p 6d1983b1a004ae9ef5f3db47f61dc83e53e6c21e

Sur le disque ce fichier contient des données binaires :

    vim .git/objects/6d/1983b1a004ae9ef5f3db47f61dc83e53e6c21e


c'est juste des données compressées :

    printf "\x1f\x8b\x08\x00\x00\x00\x00\x00" |cat - 1983b1a004ae9ef5f3db47f61dc83e53e6c21e |gzip -dc

![git snapshots](http://git-scm.com/book/en/v2/book/01-introduction/images/snapshots.png)

Remarquez que le commit courant possède un parent 

    git cat-file -p 0cdab91

En fait, techniquement git enregistre l'historique des commit comme un [Graphe orienté acyclique](http://fr.wikipedia.org/wiki/Graphe_orient%C3%A9_acyclique)

![DAG](http://ericsink.com/vcbe/html/images/repo_history_line.jpg)

![workflow2](http://progit.couchone.com/progit/_design/chacon/figures/18333fig0301-tn.png)


### Intégrité des données

Grace aux hash vous pouvez être sur que les données ne sont pas corrompues : **L'intégrité des données est assurée !**

#### Vous ne pouvez pas perdre des données (une fois qu'elle sont commité)

Les actions git ne font qu'ajouter des données dans la base de donnée de git `.git/objects`
Il est (presque) impossible de perdre des données. On peut toujours faire un `undo`.

## Pour les plus Nerds d'entre vous

Implémentation de git en Js/Node écrit en 1000 lignes de code : http://gitlet.maryrosecook.com/docs/gitlet.html

# Workflow

3 "états" de git dans lesquels les fichiers peuvent être :

* committed : donnée stocké (dans `.git/objects`)
* modified : Donnée modifié mais non encore commité (`working directory`)
* staged : Données marquées prêt à être commité (`stagging area`, ou `index`)

Workflow basique :

* Travailler sur vos fichiers (dans le working directory)
* ajouter vos modification à l'index
* Faire un commit, qui prend les fichiers tel qu'il sont dans l'index et les enregistre dans votre dossier `.git/`

![workflow](http://git-scm.com/book/en/v2/book/01-introduction/images/areas.png)

# Démarrer un projet sous git

_NB : Les commandes sont de la forme `git <sous-commande> <arguments>`_

## git init

Dans un dossier vide ou avec des fichiers source. crée la base de donnée de git (i.e. dossier `.git/`)

## git clone

Copie un dépôt existant (avec toute l'historique du projet)
Le dépôt cloné est une copie exacte du dépôt original (il n'y a pas de notion de dépôt central qui contient toute les données et de votre copie qui contiendrait juste votre travail.

![repo-to-repo](https://www.atlassian.com/git/images/tutorials/getting-started/setting-up-a-repository/02.svg)

Exemple :

    git clone ssh://john@example.com/path/to/my-project.git 
    cd my-project
    # Start working on the project

## git config

Permet de paramétrer globalement git ou bien de modifier le comportement d'un dépôt particulier

Exemples :

    git config --global user.name <name>

    git config --global user.email <email>

* `<repo>/.git/config` spécifique à la repo
* `~/.gitconfig` pour l'utilisateur

# Travailler et sauvegarder ses changements

## git add

Ajoute les modifications effectuées dans projet vers le stagging area (ou index, d’ailleurs c'est un fichier .git/index).  
Voyez ça comme une "zone tampon" (ou "buffer" en programmation)

Pour les curieux, [que contient-il exactement](http://stackoverflow.com/questions/4084921/what-does-the-git-index-contain-exactly)  
Ou se référer à la [méthode "add" de gitlet](http://gitlet.maryrosecook.com/docs/gitlet.html#section-135)

Ce mécanisme va nous permettre de choisir finement ce que l'on veut enregistrer au prochain commit.

Exemples :

    git add <file>

    git add <directory>

    git add -u

    git add .

## git commit

    git commit -m "<message>"

    git commit -a (équivalent d'un git add -u suivit d'un git commit)

## Visuellement

![changes to file](http://git-scm.com/book/en/v2/book/02-git-basics/images/lifecycle.png)

# Inspectez le dépôt

## git status

Affiche l’état du working directory et de l'index

Note : on peut ignorer des fichiers/dossiers avec un fichier .gitignore à la racine du projet  
Cf. https://www.gitignore.io/

## git log

Permet de voir l'historique des commits (faire des tests avec la repo https://github.com/symfony/symfony)

Condensé sur une ligne :

    git log --oneline

filtrer par auteur :

    git log --author="<pattern>"

Filtrer les commentaires des commits :

    git log --grep="<pattern>"

Entre deux commits, branch, HEAD

    git log <since>..<until>

Log d'un fichier :

    git log <file>

Version hype :

    git log --graph --decorate --oneline

# Voir les ancienne version du projet, des fichiers, ...

Extraire dans le working dir un version précise d'un fichier et ajout son contenu à l'index (prêt à être commité) :

    git checkout <commit> <file>

Pour annuler 

    git checkout HEAD <file>

En effet `HEAD` est juste un pointeur sur le dernier commit  
`vim .git/HEAD`

Retour à la branche "master"

    git checkout master

`master` tout comme `HEAD` est juste un alias : pointe dur le dernier commit de la branche master  
`vim .git/refs/heads/master`

Pour que le working dir reflète la version spécifiée :

    git checkout <commit>

`git checkout` Déplace la "tête de lecture" `HEAD`

![checkout](https://www.atlassian.com/git/images/tutorials/getting-started/viewing-old-commits/01.svg)

# Annuler les changements

## git revert

Crée un commit qui "défait" les modifications du commit spécifié

    git revert <commit>

`git revert` ajoute seulement un nouveau commit, il préserve l'historique des commits.

## git reset

Si `git revert` est la méthode "douce" pour annuler des modifications/commits, `git reset` est la méthode "brute"

Tout comme `git checkout`, `git reset` opère à pusieurs niveaux :

Annulation de l'ajout d'un fichier à l'index (annule un `git add <file>`)
    git reset <file>

Donc, `git reset` sans argument réinitialise le contenu de index au plus récent commit, i.e. annule tous les `git add` qui aurait pu être fait.

`git reset --hard` en plus de réinitialiser l'index au plus récent commit, fait de même avec le working dir.  
**Attention dans ce cas on perd tout ce qui n'aurait pas été commité**

Variante des 2 commandes précédentes :

Déplace le pointeur de branche (`master` ou autre) pour pointer sur le `<commit>` spécifié, réinitialise l'index mais ne touche pas au working directory.  
Toutes les modifications faites depuis `<commit>` sont dans le working dir

    git reset <commit>

Pareil mais réinitialise en plus le working dir

    git reset --hard <commit>

**vous ne devriez jamais faire ça si les commit après `<commit>` on déjà été partagé publiquement avec d'autres développeurs**

## Pour aller plus loin dans la compréhension des différences entre reset, revert et checkout

http://stackoverflow.com/questions/3639342/whats-the-difference-between-git-reset-and-git-checkout
http://stackoverflow.com/questions/8358035/whats-the-difference-between-git-revert-checkout-and-reset

mais ne vous inquiétez pas trop, les interface graphiques simplifient grandement cette partie, croyez moi, si vous vous sentez un peu embrouillé ça ne vous emperchera pas d'utiliser git efficacement... ça viendra avec le temps :)

## git clean

Pour supprimer les fichiers non tracké (qui ne sont pas sous control de git)

    git clean -df

# Réécriture de l'historique

## git commit --amend

Permet de réécrire le dernier commit, combiner avec les ajout dans l'index ou/et modifier le message du commit

## `git reflog` et `git rebase -i`

à voir si on a le temps

# Branches (la partie fun commence)

## Démo 

    git checkout -b crazy-experiment

    faire modif + commit

    git checkout master

    git merge crazy-experiment

## Recap

Commandes pour voir structure .git/objects (cf au début du cours)

Recap sur les branches (locales et distantes)

Merge avec résolution de conflit

rebase / reflog

Tuto en ligne  
http://pcottle.github.io/learnGitBranching/