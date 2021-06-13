# LEXIQUE LIE A LA CONCURRENCE:

## Processus vs Thread:
Chaque processus possède sa propre mémoire virtuelle, les threads d'un même processus se partagent sa mémoire virtuelle. Par contre, tous les threads possèdent leur propre pile d'exécution.

## Primitive:
Fonction ultra bas niveau, juste au dessus de la couche matérielle, optimisé par rapport au matériel utilisé dans chaque machine.

## Section critique:
Partie d'un programme qui accède à une ressource critique, c'est-à-dire potentiellement utile à plusieurs threads s'exécutant en concurrence.

## Mutex:
Primitive pour empêcher des threads d'accéder en même temps à une ressource, basée sur une **attente active** (boucle infinie) tant que la ressource est utilisée et souhaitée par une autre.

