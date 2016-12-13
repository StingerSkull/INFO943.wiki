# Introduction

Nous allons concevoir un environnement graphique et procéder à la définition d'alertes. Pour cela, nous allons dans un premier temps faire un driver virtuel, qui va permettre de construire un ensemble aléatoire de valeurs pour simuler une vraie machine.
<br><br>

# Cahier des charges
## Contraintes
Nous voulons que notre interface graphique rassemble différents points essentiels. Nous voulons donc qu’elle soit:
* Intuitive
* Flexible
* Esthétique
* En temps réel
* Ergonomique

Nous allons réaliser une interface similaire à celle de DataDOG :

<p align="center">
![](https://cloud.githubusercontent.com/assets/16222573/21144752/18dec1b0-c14c-11e6-99b6-7be70e9747f7.png)

<br><br>

## Combien de pages ? 
Dans un premier temps nous allons créer une page principale présentant les différents services d’échanges. Puis chaque service aura une page associée.

<br><br>

## Que représentes sur celles-ci ?
On récupère des informations qui sont propres à la carte Raspberry PI telles que la charge, la mémoire, le delay, le temps de traitement d'une information. Par exemple, la charge à la granularité de la minute de l'heure et/ou d'une ou de plusieurs machine virtuelle. Il serait éventuellement possible de faire des statistiques dessus.

<br><br>

## Quel type de commmunication ?
* Graphique
* Led ON/OFF
* Diagrammes
* Camembert
* Cadran à aiguille

<br><br>

## Remarque
C'est dans Taurus qu'on réalise les interfaces utilisateurs, puis dans Sardana qu'on utilise ces interfaces.

<br><br>

## Idées d'interfaces
* Construire des tableaux de bord interactifs en temps réel :
 * Voir des graphiques en temps réel
 * Calcul des ratios, moyennes...
<br>
* Rechercher et corréler les métriques et les évènements:
 * Voir qui a fait quoi, dans le contexte
 * Mises à jour de configuration pertinentes ou des tâches planifiées
 * Corréler et trouver la cause racine
<br>
* Partager ce qui a été vu, écrire ce qui a été fait:
 * Visibilité au sein des équipes
 * Annoter les changements
 * Voir qui a répondu à une alerte
<br>
* Etre alerté sur les questions critiques:
 * Être averti des problèmes de performance
 * Recevoir des alertes sur une métrique, pour un seul hôte ou un cluster entier
 * Recevoir des alertes par e-mail
<br>
* Écrire de nouvelles intégrations:
 * Accès aux API
 * Capturer les évènements et les paramètres des applications

<br><br>

# Projet
## Outils utilisés
Dans un premier temps, nous avons procédé à l’installation des différents logiciels nécessaires pour la réalisation de notre partie. Nous avons eu besoin de Docker, Sardana et Tango.

Le logiciel Sardana est basé sur une architecture client-serveur. C’est un outil qui permet de faire des interfaces utilisateurs pour TANGO (Programmation Python).

Jive permet d'accéder à l'ensemble des machines connectées sur le réseau (non-utilisé dans un premier temps: simulation)

Pogo permet de créer des machines Tango (réelles ou virtuelles):
* Pour créer une machine virtuelle il faut spécifier un type de classe "Simulators" dans le champ "Class family".
* Le bus utilisé est le bus "TCP/UDP".
* Des commandes (mise en marche/arrêt/redémarrage/etc) de la machine et attributs (charge CPU, delay, etc) peuvent être implémentés.
* Le fichier généré est un fichier python.

En dehors de la simulation, il y a un driver qui permet d’accéder à la métrique (ou la commande).

Lorsqu’on envoie une url sur l’interface web créée, on récupère la réponse que l’on veut. Le driver virtuel va générer une fonction qui va nous renvoyer une valeur (bout de code qui émule ce que l’on veut construire.

Le système tango s’interface avec des drivers. On génère dans le driver lui-même la valeur de l’équipement.

<br><br>

## Comparatif DataDOG vs Sardana-Tango
DataDog est un logiciel de supervision complet mais payant, il propose une vision des systèmes détaillé et une maintenance complète sans que nous ayons à intervenir.
Le plus gros inconvénient est le prix de ce service qui est extrêmement coûteux comme donnée ci-dessous 

<p align="center">
![](https://cloud.githubusercontent.com/assets/16222573/21145953/5e14fef8-c150-11e6-9483-2f77ee80e4bf.png)

Le service coûte 15€/mois/machine, alors que ces fonctionnalités sont faisables par d’autre moyens.

Le travail qui nous est demandé et de faire une interface graphique qui nous permet de visualiser et contrôler des systèmes à distance comme le ferait DataDOG en s’appuyant sur leur interface : 

<p align="center">
![](https://cloud.githubusercontent.com/assets/16222573/21146035/a5f61932-c150-11e6-92b7-3789dd027f3d.png)

Sur cette interface sont visible :
* Une fenêtre d’alerte avec temps de supervision et notes
* Une liste des applications supervisées
* Un graphique représentant la latence
* Un graphique représentant les données échangé
* et bien plus encore…

Nous avons été orientés vers Sardana qui est un module Python permettant de créer des interfaces graphiques.

<br><br>

## Sardana-Tango
Contrairement à DataDOG, Sardana est gratuit mais il faut le configurer par rapport à nos attentes. Sardana permet d'utiliser des interfaces créées sur Taurus donnant un rendu comme ci-dessous

<p align="center">
![](https://cloud.githubusercontent.com/assets/16222573/21146166/ff1dd446-c150-11e6-9cc9-6782f1e352f3.png)

Pour cela nous devons jongler avec tous les logiciels dont Sardana dépend comme Python, Tango et Taurus.

Nous installerons tout d’abord Tango pour faire fonctionner une machine linux contenant Taurus.
Les interfaces de Taurus ainsi créées ressemblent à ceci

<p align="center">
![](https://cloud.githubusercontent.com/assets/16222573/21146196/1d282ed2-c151-11e6-980e-414c0f1dc989.png)

<br><br>




 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)