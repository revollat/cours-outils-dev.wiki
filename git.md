# Introduction

Git est un système de gestion de code source décentralisé créer en 2005 par Linus Torvald

* Manipuler vos fichiers sans peur de les "perdre" des données (Historique des modifications)
* Tester plusieurs idées en "parallèle" ("Branches" dans Git)
* Travailler là dessus avec vos amis (concept de "Remote")

Github est un service web d'hébergement et de gestion de développement de logiciels, utilisant le logiciel de gestion de versions Git.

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

# Fonctionnement interne de Git 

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


![git snapshots](http://git-scm.com/book/en/v2/book/01-introduction/images/snapshots.png)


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

![workflow](http://git-scm.com/book/en/v2/book/01-introduction/images/areas.png)

# Tuto en ligne avec try git

https://try.github.io