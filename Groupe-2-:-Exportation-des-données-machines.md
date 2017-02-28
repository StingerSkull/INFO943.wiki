# Récupération des donnés machines

## Introduction

Pour cette partie, le but est de récupérer les informations que nous renvoie les différentes machines. Ces informations seront ensuite récupérées pour être traitées graphiquement.

## Présentation du matériel

![](https://upload.wikimedia.org/wikipedia/commons/2/2d/Raspberry-Pi-2-Bare-FL.jpg)

Le Raspberry pi est un nano ordinateur de la taille d'une carte de crédit que l'on peut brancher à un écran et utilisé comme un ordinateur standard. Sa petite taille, et son prix intéressant fait du Raspberry pi un produit idéal pour tester différentes choses, et notamment la création d'un serveur Web chez soi. Évidemment, pour sa taille il ne faut pas s'attendre à des performances incroyables, mais pour mettre en ligne des projets à montrer au client ou expérimenter avec linux c'est largement suffisant.

## API Docker

L'API Docker nous permet de récupérer les données provenant des machines virtuelles.

## Base de données

Nous avons implémenté un serveur sur une Raspberry Pi. Notre choix c'est porté sur le SGBD MySQL et sa structure sera gérée par tango.

 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)