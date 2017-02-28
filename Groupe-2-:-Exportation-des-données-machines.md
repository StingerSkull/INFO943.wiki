# Récupération des donnés machines

## Introduction

Pour cette partie, le but est de récupérer les informations que nous renvoie les différentes machines. Ces informations seront ensuite récupérées pour être traitées graphiquement.

## Présentation du matériel

![](https://upload.wikimedia.org/wikipedia/commons/2/2d/Raspberry-Pi-2-Bare-FL.jpg)

Le Raspberry pi est un nano ordinateur de la taille d'une carte de crédit que l'on peut brancher à un écran et utilisé comme un ordinateur standard. Sa petite taille, et son prix intéressant fait du Raspberry pi un produit idéal pour tester différentes choses, et notamment la création d'un serveur Web chez soi. Évidemment, pour sa taille il ne faut pas s'attendre à des performances incroyables, mais pour mettre en ligne des projets à montrer au client ou expérimenter avec linux c'est largement suffisant.

## API Docker

Docker permet de créer des environnements (appelées containers) de manière à isoler des applications. Docker repose sur le kernel Linux et sur une fonctionnalité : les containers. L'idée est de lancer du code (ou d'exécuter une tâche) dans un environnement isolé.  

![](http://damiengustave.fr/content/images/2016/07/docker.png)

Dans cette partie, l'API Docker nous permet de récupérer les données provenant des machines virtuelles.

##Tango
![](https://image.slidesharecdn.com/tangoworkshop2013-introduction-140826160437-phpapp01/95/20130313-tango-workshop-5-638.jpg?cb=1409069200)

Tango Controls est un projet open-source commencé en 199 par l’ERSF (grenoble)
C’est une solution middleware, c’est une couche permettant la communication entre la couche matériel et la couche logiciel.
Le logiciel Tango permet ainsi de regrouper des périphériques au sein d’une base de données composée par une liste d’attributs et de commandes. 
Chacun des types composants disposera de caractéristiques et drivers qui lui sont propres mais structurées par les standards Tango.

##Pogo

##Jive
![](http://www.esrf.eu/computing/cs/tango/tango_doc/tools_doc/jive_doc/_images/jive.jpg)

Jive est l’outil d’administration de base de données Tango. Il est développé entièrement en Java par l’ERSF. Il permet de créer des serveurs Tango et d’ajouter des «devices» selon une classe définie.
On peut ensuite configurer le composant mais aussi le tester et le contrôler directement au sein de l’interface de Jive.


## Base de données

Nous avons implémenté un serveur sur une Raspberry Pi. Notre choix c'est porté sur le SGBD MySQL et sa structure sera gérée par tango.

 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)