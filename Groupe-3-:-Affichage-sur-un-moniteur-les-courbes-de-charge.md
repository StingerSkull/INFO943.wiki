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

## Quel type de commmunication ?
* Graphique
* Led ON/OFF
* Diagrammes
* Camembert
* Cadran à aiguille

## Remarque
C'est dans Taurus qu'on réalise les interfaces utilisateurs, puis dans Sardana qu'on utilise ces interfaces.

## Idées d'interfaces
* **Construire des tableaux de bord interactifs en temps réel :**
 * Voir des graphiques en temps réel
 * Calcul des ratios, moyennes...

* ** Rechercher et corréler les métriques et les évènements:**
 * Voir qui a fait quoi, dans le contexte
 * Mises à jour de configuration pertinentes ou des tâches planifiées
 * Corréler et trouver la cause racine

* ** Partager ce qui a été vu, écrire ce qui a été fait:**
 * Visibilité au sein des équipes
 * Annoter les changements
 * Voir qui a répondu à une alerte

* ** Etre alerté sur les questions critiques:**
 * Être averti des problèmes de performance
 * Recevoir des alertes sur une métrique, pour un seul hôte ou un cluster entier
 * Recevoir des alertes par e-mail

* ** Écrire de nouvelles intégrations:**
 * Accès aux API
 * Capturer les évènements et les paramètres des applications


 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)