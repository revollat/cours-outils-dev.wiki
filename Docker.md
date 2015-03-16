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




-------------
https://github.com/revollat/docker-nginx-php-composer

https://registry.hub.docker.com/u/revollat/nginx-php-composer/


```
docker run --name appli -d -v $PWD:/var/www -p 80:80 revollat/nginx-php-composer

docker exec appli bash -c "chown www-data:www-data /var/www"

docker exec -it appli bash -c "su - www-data"

composer install --prefer-dist
```