Docker : [Lien source](https://www.wanadev.fr/23-tuto-docker-comprendre-docker-partie1/) 
>Docker permet de créer des environnements (appelées conainers) de manière à isoler des
applications. Docker n'est pas considéré comme une VM malgré que en terme d'utilisation, il 
peut être apparenté à une VM. Il permet de lancer un environnement, et isoler les composants 
de ce container avec les composants de mon hôte. Mais il est bien plus perfomant que les VMs.
Car dans une machine virtuelle, tu alloues physiquement de la RAM et du stockage alors que 
avec Docker, tout est partagé avec le Linux Hote qui utilise Docker voir image ci-dessous.
      
![](https://www.wanadev.fr/wp-content/uploads/2015/02/docker-containers-vms.png)

>Docker fonctionne uniquement en présence du Kernel Linux, cependant des VMs ont été mise 
en place avec un Linux, la plus connue est Boot2docker. 


Création des DockerFiles : 
>Les Dockerfile, document de 'chef d'orcherstre' permet à 2 utilisateurs avec des OS 
diférents de monter une image similaire.

Notre projet : 
>Dans notre projet nous allons nous servir de Docker pour lancer plusieurs machines sur un seul ordinateur.
Et lancer des scriptes qui permettrons de surcharger les machines. Ensuite un autre groupe s'occupera de la visualisation de la charge.

{{grossir|Creation de sénario pour charger les PC}}

Création de charge sur un site grâce a TSUNG [(lien source)](http://www.blog.florian-bogey.fr/tutoriel-tests-montee-charge-tsung-partie-2.html)

> TSUNG est un outil qui permet de faire des test de montée en charge sur une architecture, il peut géré touts type de protocoles tel que HTTP, WebDAV, SOAP, PostgreSQL, MYSQL et le LDAP.
Il permet de simuler la monter en charge automatique ou par des scénarios que nous pouvons définir manuellement ou en enregistrant une activité qui pourra être ensuite reproduite.

 [Retour](https://github.com/RSPierreLB/INFO943/wiki/Projet-INFO-943-Supervision)

      