# LEXIQUE LIE A LA CONCURRENCE:

## Tâche:
Unité d’exécution dite aussi unité de travail. Il s'agit d'un terme global qui peut être précisé par une dénomination plus spécifique tel que le processus, thread, etc.

## Processus vs Thread (aussi nommé processus léger):
Deux processus sont totalement indépendants et isolés l'un de l'autre. Ils ne peuvent interagir qu'à travers une API fournie par le système. Les threads partagent une information sur l'état du processus, des zones de mémoires, ainsi que d'autres ressources. En fait, à part leur pile d’appel, et quelques rares exceptions, les threads partagent tout. 
Puisqu'il n'y a pas de changement de mémoire virtuelle, la commutation de contexte entre deux threads est moins coûteuse en temps que la commutation de contexte entre deux processus.

## Primitive:
Fonction ultra bas niveau, juste au dessus de la couche matérielle, optimisé par rapport au matériel utilisé dans chaque machine.

## Section critique:
Partie d'un programme qui accède à une ressource critique (variable, zone mémoire), c'est-à-dire utilisés par plusieurs tâches s'exécutant en concurrence.

## Mutex:
Primitive pour empêcher des tâches d'accéder en même temps à une ressource, basée sur une **attente active** (boucle infinie) tant que la ressource est utilisée et souhaitée par une autre.

## Ordonnanceur:


## Sémaphore:


## Verrou:


## Famine:


## Interblocage (Deadlock):


## Situation de compétition:


## Atomicité:
Opérations d'une tâche qui s'exécutent entièrement sans pouvoir être interrompues avant la fin de leur déroulement.
Idéalement, en un cycle d'horloge du CPU mais à cause du parallélisme, ceci ne permet pas d'assurer qu'il n'y ait des situations de compétition...
Exemples typiques:  TAS (Test And Set), FAA (Fetch And Add), CAS (Compare And Swap), etc.

## Interblocage (deadlock):
L'interblocage se produit, par exemple, lorsqu'une tâche T1 ayant déjà acquis la ressource R1 demande l'accès à une ressource R2, pendant que la tâche T2, ayant déjà acquis la ressource R2, demande l'accès à la ressource R1. Chacun des deux tâches attend alors la libération de la ressource possédée par l'autre. La situation est donc bloquée.
Un interblocage peut également se produire si une seule tâche demande l'accès à une ressource qu'elle a déjà acquise (par exemple récursivité) -> mutex réentrant

## Inversion de priorité:
Si des tâches de priorités différentes accèdent à des ressources partagées (protégées par un mutex ou autre), il peut se produire des inversions de priorités:
Ex: La tâche B (basse priorité) acquiert le mutex X. Un événement réveille la tâche A (haute priorité); A essaye d'obtenir le mutex mais il est encore acquis par la tâche B, la tâche A est donc mise en attente. 
Solutions: analyse approfondie des programmes, chien de garde, etc.


