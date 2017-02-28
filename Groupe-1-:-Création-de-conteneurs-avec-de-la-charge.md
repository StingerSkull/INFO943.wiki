# Introduction

Dans cette partie nous allons nous servir de Docker pour lancer plusieurs machines sur un seul ordinateur.
Et lancer des scriptes qui permettrons de créer de la charge sur les machines. Ensuite les autre groupes s'occupera de la récupération et de la visualisation de la charge.


##Docker : [Lien source](https://www.wanadev.fr/23-tuto-docker-comprendre-docker-partie1/) 
Docker permet de créer des environnements (appelées conainers) de manière à isoler des
applications. Docker n'est pas considéré comme une VM malgré que en terme d'utilisation, il 
peut être apparenté à une VM. Il permet de lancer un environnement, et isoler les composants 
de ce conteneur avec les composants de mon hôte. Mais il est bien plus perfomant que les VMs.
Car dans une machine virtuelle, nous allouons physiquement de la RAM et du stockage alors que 
avec Docker, tout est partagé avec le Linux Hote qui utilise Docker voir image ci-dessous.
      
![](https://www.wanadev.fr/wp-content/uploads/2015/02/docker-containers-vms.png)

Docker fonctionne uniquement en présence du Kernel Linux, cependant des VMs ont été mise 
en place avec un Linux, la plus connue est Boot2docker. 


Création des DockerFiles : 
Les Dockerfile, document de 'chef d'orcherstre' permet à 2 utilisateurs avec des OS 
différents de monter une image similaire.

### Travail réalisé :

Docker Remote API : communiquer les données des conteneurs
<p align="center">
![](https://image.noelshack.com/fichiers/2017/09/1488279834-docker1.png)

Afin de transmettre les données de performance des conteneurs, nous avons utilisé l’API de Docker.  
Travaillant sous l’OS Ubuntu, nous avons éditer le fichier /etc/default/docker
puis renseigner la variable d’environnement DOCKER_OPTS comme suit : 
DOCKER_OPTS="-H tcp://0.0.0.0:1234 -H unix:///var/run/docker.sock".

Ainsi, le client Docker installé localement interagit avec le démon via le socket 
UNIX /var/run/docker.sock. Le protocole d’échange utilisé par l’API Docker est de type REST 
et  le corps de la réponse est au format JSON.

Enfin, il suffit de redémarrer le service Docker pour que le système prenne en compte notre
modification avec la commande :

sudo service docker restart

A présent, le démon écoute sur le port TCP 1234 ainsi que sur le socket UNIX
 /var/run/docker.sock.

Maintenant, des clients du réseau (une autre machine),sont en capacité d’interroger l’hôte Docker,
 utiliser la commande docker en renseignant l’option -H avec l’adresse et le port d’écoute de 
l’hôte Docker distant. On supposera par la suite que la machine hôte des conteneurs possède 
l’adresse IP  192.168.0.29.

L’exemple ci-dessous permet d’afficher la liste des conteneurs actifs sur l’hôte Docker distant :
 
jordi@laptop:~$ docker -H=192.168.0.29:1234 ps
CONTAINER ID        IMAGE               COMMAND                CREATED             
STATUS              PORTS               NAMES
6faede9c46af        nginx:latest        “nginx -g ‘daemon of   12 minutes ago      
Up 12 minutes       80/tcp, 443/tcp     sleepy_lalande

Note : On peut aussi renseigner la variable d’environnement DOCKER_HOST sur le poste client 
(export DOCKER_HOST=192.168.0.50:1234) et lancer tout simplement la commande 
docker ps sans l’option -H 

A l’aide de tcpdump, interceptons les échanges entre le client Docker et l’hôte Docker distant :

jordi@laptop:~$ sudo tcpdump -c 20 -s 0 -i en1 -A host 192.168.0.50 and tcp port 1234

On remarquera que la requête issue de la commande docker ps est la suivante :

GET /v1.18/containers/json HTTP/1.1
Host: 192.168.0.50:1234
User-Agent: Docker-Client/1.6.0
Accept-Encoding: gzip

On pourrait donc se passer du client Docker et utiliser directement l’utilitaire cURL, dont la 
commande équivalente à docker ps serait :

jordi@laptop:~$ curl -X GET http://192.168.0.50:1234/v1.18/containers/json

Enfin, on peut directement accéder aux données fournis par l’API Docker en
renseignant l’adresse suivante dans le navigateur web du client :

http://192.168.0.50:1234/v1.18/containers/json

<p align="center">
![](https://image.noelshack.com/fichiers/2017/09/1488280338-docker2.png)

Pour accéder aux données d’un conteneur spécifique, il suffit d’utiliser les
fonctions précédentes avec l’URL :

http://192.168.0.50:1234/v1.18/containers/(id or name)/json

A présent, il est possible d’accéder à distance à toutes les données de
performances des conteneurs d’une machine hôte (CPU, RAM…) mais aussi de créer,
supprimer et modifier les conteneurs.

# Création de scénario de charge pour les PCs

Nous avons chercher plusieurs solutions pour créer différents types de charge ce qui permet d'être cohérent avec la réalités. 

###Création de charge sur un site grâce a TSUNG (cette solution n'a pas été retenu pour notre projet)
[(lien source)](http://www.blog.florian-bogey.fr/tutoriel-tests-montee-charge-tsung-partie-2.html)

 TSUNG est un outil qui permet de faire des test de montée en charge sur une architecture, il peut géré touts type de protocoles tel que HTTP, WebDAV, SOAP, PostgreSQL, MYSQL et le LDAP.
Il permet de simuler la monter en charge automatique ou par des scénarios que nous pouvons définir manuellement ou en enregistrant une activité qui pourra être ensuite reproduite.

###Création de charge à partir d'un lien http (cette solution n'a pas été retenu pour notre projet)

Nous pouvons créé une charge sur un site internet http. <br>Pour cela nous utilisons la commande "ab n100 c30 <site http>".
n100 définie 100 requêtes envoyées et c30 définie 30 machines en parallèle. Donc dans notre exemple il y aura 100 requêtes envoyé à partir de 30 machines sur le site internet http:/.
Cependant, nous avons jugé que ça nous prendrais trop de temps de créer un site internet par des scriptes, puis créer de la charge sur celle-ci. Nous avons donc pas retenu cette solution.

### Solutions retenues :
Après avoir chercher plusieurs solutions nous avons choisi de créer de la charge en lançant des scénarios programmé en Python, C etc... 

###Scénario Ruby : 
[liens utiles](https://www.ruby-lang.org/fr/about/)
[liens utiles](http://www.gecif.net/articles/linux/ruby.html#install)

Le programme ruby va calculer la table de multiplication de 8, le chiffre 8 est multiplié à chaque fois par une variable “N “ qui s’incrémente.On cherche à simuler une boucle infinie pour rendre le calcul le plus consommateur possible en CPU.

<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481902798-resultat.png)

###Scénario Python : 

Dans le programme Python nous utilisons les multi-thread. Nous avons créé une fonction capable d’utiliser de manière aléatoire les CPU, pour cela, nous utilisons des tirages aléatoire et des temporisations.

Dans un premier temps, nous faisons un premier tirage aléatoire d’une variable flottante que l’on met dans une variable. Ensuite, nous rentrons dans une boucle While qui a pour condition de sortie qu’un autre tirage aléatoire soit égale au premier. Quand cette condition est atteinte, un dernier tirage aléatoire est effectué afin de mettre en pause la fonction un certain temps puis celle-ci recommence.

[liens du code](https://github.com/RSPierreLB/INFO943/compare/master...MichaelDefour-patch-1?expand=1#diff-7a95b769d226a5e09188004b06916cbc)

<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481894971-15497525-10211238249450047-1771060274-n.png)

<br>Nous obtenons les résultats de charge suivants :
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481895700-chargeducpu.jpeg)

###Scénario JAVA :

Le programme simule ici des personnes qui achètent des articles sur un site internet. Il faut préciser que le site est imaginaire - pas de site internet et pas de véritable connexion à internet -. Seuls les personnes et les articles sont réels. <br><br>
Au départ le programme génère un nombre  aléatoire de visites sur le site. Ensuite il crée des personnes avec une identité tirée au sort parmi un ensemble d’identités possibles. Chaque personne achète un nombre d’articles compris entre 0 et 6. Chaque article a des propriétés différente. Les articles peuvent être une moto, une voiture, un vélo, un skateboard, des chaussures, un jeu vidéo. Les propriétés d’une voiture par exemple sont sa couleur, son modèle et son année de production tandis que celles d’un vélo sont uniquement sa couleur. Le programme tourne autant  de fois que le nombre de jours défini en paramètre du programme.<br><br>
Pour générer une charge sur le système nous avons décidé de faire tourner le programme en boucle infinie. 
[liens du code](https://github.com/RSPierreLB/INFO943/compare/master...MichaelDefour-patch-2?expand=1#diff-26baf262664d03ea3922db345883510e)

Explication du programme :
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481897797-graphejava.png)

Résultat obtenu :
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481893080-imagejava.png)



 

###Scénario Ubuntu : 

Une fois notre conteneur Ubuntu créé,  nous allons créer un fichier C permettant de lire dans un fichier CSV des données.

Puis, nous allons créer un fichier C permettant de réaliser un algorithme de tri par propagation. Celui-ci consiste à comparer répétitivement les éléments consécutifs d'un tableau, et à les permuter lorsqu'ils sont mal triés. A la fin de l’algorithme, notre fonction nous retournera le tableau des valeurs classées dans l’ordre croissant.
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481892453-image2.png)

Pseudo-code de la fonction “tri_bulles”:
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481896839-progjojo.png)

Ensuite, nous allons créer une autre fonction C permettant de calculer la valeur moyenne avec des coefficients et nous allons créer une fonction permettant de stocker ce résultat dans un fichier CSV.
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481896938-imagejojo.png)

###Création de conteneurs pour les scénarios : 

Pour utiliser les programmes développés précédemment, nous avons créer un script permettant de générer des conteneurs pour chaque programme. Pour cela, nous avons créé un dossier général contenant chacun un dossier par programme. Ceux-ci contiennent chacun un DockerFile. Ces Docker Files permettent de décrire la création de chacun des conteneurs (utilisation de l'image Python, Ubuntu...).

Enfin, le script "bash" créer et démarre chaque conteneur. Ensuite, il copie chaque programme (développés dans le paragraphe précédent) et les démarre sur chaque conteneur correspondant a type de programme. Ainsi, ces programmes permettent de générer de la charge sur chaque conteneur et ainsi faire varier les informations de performances (CPU, RAM...).




Par la suite, le développement d'une machine cliente permettra de lire les données de performance des conteneurs via les données JSON fournis par l'API. Enfin, il sera possible de stocker et visualiser ces données afin de réaliser une application de supervison.

 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)

      