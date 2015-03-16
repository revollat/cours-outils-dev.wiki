http://fr.slideshare.net/jpetazzo/docker-non-technical-presentation

http://fr.slideshare.net/jpetazzo/introduction-docker-linux-containers-lxc

http://fr.slideshare.net/jpetazzo/introduction-to-docker-december-2014-tour-de-france-bordeaux-special-edition?qid=48dc16f2-88a6-4cdb-ae5f-418622292d09&v=qf1&b=&from_search=2

https://docs.docker.com/introduction/understanding-docker/

=======

Lancement d'une image :

docker run -d -p 8099:80 tutum/apache-php

clonner 
https://github.com/revollat/cours-docker

puis :
docker build -t my-php-app .

docker run -d -p 8099:80 my-php-app

ensuite push dans hub public puis run d'un autre serveur ....