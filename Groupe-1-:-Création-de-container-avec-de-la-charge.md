# Introduction

Dans cette partie nous allons nous servir de Docker pour lancer plusieurs machines sur un seul ordinateur.
Et lancer des scriptes qui permettrons de créer de la charge sur les machines. Ensuite les autre groupes s'occupera de la récupération et de la visualisation de la charge.


##Docker : [Lien source](https://www.wanadev.fr/23-tuto-docker-comprendre-docker-partie1/) 
Docker permet de créer des environnements (appelées conainers) de manière à isoler des
applications. Docker n'est pas considéré comme une VM malgré que en terme d'utilisation, il 
peut être apparenté à une VM. Il permet de lancer un environnement, et isoler les composants 
de ce container avec les composants de mon hôte. Mais il est bien plus perfomant que les VMs.
Car dans une machine virtuelle, nous allouons physiquement de la RAM et du stockage alors que 
avec Docker, tout est partagé avec le Linux Hote qui utilise Docker voir image ci-dessous.
      
![](https://www.wanadev.fr/wp-content/uploads/2015/02/docker-containers-vms.png)

Docker fonctionne uniquement en présence du Kernel Linux, cependant des VMs ont été mise 
en place avec un Linux, la plus connue est Boot2docker. 


Création des DockerFiles : 
Les Dockerfile, document de 'chef d'orcherstre' permet à 2 utilisateurs avec des OS 
différents de monter une image similaire.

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

Une fois notre container Ubuntu créé,  nous allons créer un fichier C permettant de lire dans un fichier CSV des données.

Puis, nous allons créer un fichier C permettant de réaliser un algorithme de tri par propagation. Celui-ci consiste à comparer répétitivement les éléments consécutifs d'un tableau, et à les permuter lorsqu'ils sont mal triés. A la fin de l’algorithme, notre fonction nous retournera le tableau des valeurs classées dans l’ordre croissant.
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481892453-image2.png)

Pseudo-code de la fonction “tri_bulles”:
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481896839-progjojo.png)

Ensuite, nous allons créer une autre fonction C permettant de calculer la valeur moyenne avec des coefficients et nous allons créer une fonction permettant de stocker ce résultat dans un fichier CSV.
<p align="center">
![](http://image.noelshack.com/fichiers/2016/50/1481896938-imagejojo.png)


 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)

      