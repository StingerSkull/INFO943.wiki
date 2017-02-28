# Récupération des donnés machines

## Introduction

Pour cette partie, le but est de récupérer les informations que nous renvoient les différentes machines et de les insérer dans une base de données. Ces informations seront ensuite récupérées pour être traitées graphiquement.

## Présentation du matériel

![](https://upload.wikimedia.org/wikipedia/commons/2/2d/Raspberry-Pi-2-Bare-FL.jpg)

Le Raspberry Pi est un nano ordinateur de la taille d'une carte de crédit que l'on peut brancher à un écran et utiliser comme un ordinateur standard. Sa petite taille et son prix intéressant font du Raspberry Pi un produit idéal pour tester différents programmes, comme notamment la création d'un serveur Web chez soi. Évidemment, pour sa taille il ne faut pas s'attendre à des performances incroyables, mais pour mettre en ligne des projets afin de les montrer au client ou pouvoir expérimenter avec Linux, c'est amplement suffisant.

## API Docker
![](http://blog.inovia-conseil.fr/wp-content/uploads/2015/05/docker-remote.png)


Docker permet de créer des environnements (appelés containers) de manière à isoler des applications. Docker repose sur le kernel Linux et sur une fonctionnalité : les containers. L'idée est de lancer du code (ou d'exécuter une tâche) dans un environnement isolé. 
Dans ce projet, l'API Docker nous permet de récupérer les données provenant des machines virtuelles. Nous utilisons des requêtes HTTP qui nous retourne les données dans le format JSON. 

##Tango
![](https://image.slidesharecdn.com/tangoworkshop2013-introduction-140826160437-phpapp01/95/20130313-tango-workshop-5-638.jpg?cb=1409069200)

Tango Controls est un projet open-source commencé en 1999 par l’ERSF (Grenoble).
C’est une solution middleware, c’est-à-dire une couche permettant la communication entre la couche matérielle et la couche logicielle.
Le logiciel Tango permet ainsi de regrouper des périphériques au sein d’une base de données composée par une liste d’attributs et de commandes. 
Chacun des types composants disposera de caractéristiques et drivers qui lui sont propres mais structurés par les standards Tango.
Nous avons installé Tango sur la Raspberry pour pouvoir l'utiliser et utiliser ses différentes composantes.

##Pogo
![](https://schneide.files.wordpress.com/2014/12/pogo-timedevice.png)

Pogo  permet d’exporter un code auto-généré de la classe créée (Python, C++, Java). Cette classe intègre toutes les fonctionnalités liées à TANGO comme l’intégration dans la base de données.
Pogo nous a permis de générer les codes en python pour notre utilisation. A savoir recevoir les données et les mettre dans la base de données.

Voici les fonctions que nous avons ajoutées dans le programme python généré automatiquement. Elles permettent de récupérer les informations des machines.

![](https://scontent-cdg2-1.xx.fbcdn.net/v/t34.0-12/17021694_10154468112038284_261927367939712493_n.jpg?oh=de8ac5e22a9321b2d1f86525be80841e&oe=58B7832C)

##Jive
![](http://www.esrf.eu/computing/cs/tango/tango_doc/tools_doc/jive_doc/_images/jive.jpg)

Jive est l’outil d’administration de base de données Tango. Il est développé entièrement en Java par l’ERSF. Il permet de créer des serveurs Tango et d’ajouter des «devices» selon une classe définie.
On peut ensuite configurer le composant mais aussi le tester et le contrôler directement au sein de l’interface de Jive.
Nous avons utilisé Jive pour manipuler les différents devices que nous avons créé pour le projet.

## Base de données

Nous avons implémenté un serveur sur une Raspberry Pi. Notre choix c'est porté sur le SGBD MySQL et sa structure sera gérée par tango. MySQL est un SGBD libre, puissant et massivement utilisé (environ 56 % de parts de marché des SGBD libres).

![](https://upload.wikimedia.org/wikipedia/fr/thumb/6/62/MySQL.svg/1280px-MySQL.svg.png)

##Conclusion

Ce projet nous a permis de travailler en parallèle avec deux autres équipe ainsi que de prendre en main différents logiciels tels que Tango. Nous avons pu découvrir l'utilisation d'un système SCADA pour un projet conséquent.

 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)