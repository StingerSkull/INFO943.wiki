# Introduction

Nous allons concevoir un environnement graphique et procéder à la définition d'alertes. Pour cela, nous allons dans un premier temps faire un driver virtuel, qui va permettre de construire un ensemble aléatoire de valeurs pour simuler une vraie machine.


# Cahier des charges
## Contraintes
Nous voulons que notre interface graphique rassemble différents points essentiels. Nous voulons donc qu’elle soit:
* Intuitive
* Flexible
* Esthétique
* En temps réel
* Ergonomique

Nous allons réaliser une interface similaire à celle de DataDOG :

![](https://cloud.githubusercontent.com/assets/16222573/21144752/18dec1b0-c14c-11e6-99b6-7be70e9747f7.png)

## Combien de pages ? 
Dans un premier temps nous allons créer une page principale présentant les différents services d’échanges. Puis chaque service aura une page associée.

## Que représentes sur celles-ci ?
On récupère des informations qui sont propres à la carte Raspberry PI telles que la charge, la mémoire, le delay, le temps de traitement d'une information. Par exemple, la charge à la granularité de la minute de l'heure et/ou d'une ou de plusieurs machine virtuelle. Il serait éventuellement possible de faire des statistiques dessus.




 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)