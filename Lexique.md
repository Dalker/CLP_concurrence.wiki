# LEXIQUE LIE A LA CONCURRENCE:

## Processus vs Thread (aussi nommé processus léger):
Deux processus sont totalement indépendants et isolés l'un de l'autre. Ils ne peuvent interagir qu'à travers une API fournie par le système. Les threads partagent une information sur l'état du processus, des zones de mémoires, ainsi que d'autres ressources. En fait, à part leur pile d’appel, et quelques rares exceptions, les threads partagent tout. 
Puisqu'il n'y a pas de changement de mémoire virtuelle, la commutation de contexte entre deux threads est moins coûteuse en temps que la commutation de contexte entre deux processus.

## Primitive:
Fonction ultra bas niveau, juste au dessus de la couche matérielle, optimisé par rapport au matériel utilisé dans chaque machine.

## Section critique:
Partie d'un programme qui accède à une ressource critique, c'est-à-dire potentiellement utile à plusieurs threads s'exécutant en concurrence.

## Mutex:
Primitive pour empêcher des threads d'accéder en même temps à une ressource, basée sur une **attente active** (boucle infinie) tant que la ressource est utilisée et souhaitée par une autre.

## Ordonnanceur:


## Sémaphore:


## Verrou:


## Famine:


## Interblocage (Deadlock):


## Situation de compétition:


## Atomicité:
Opérations d'un programme qui s'exécutent entièrement sans pouvoir être interrompues avant la fin de leur déroulement.
Idéalement, en un cycle d'horloge du CPU: 

