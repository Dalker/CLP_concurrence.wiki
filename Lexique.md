# LEXIQUE LIE A LA CONCURRENCE:

## Tâche:
Unité d’exécution dite aussi unité de travail. Il s'agit d'un terme global qui peut être précisé par une dénomination plus spécifique tel que le processus, thread, etc.

## Processus vs Thread (aussi nommé processus léger):
Deux processus sont totalement indépendants et isolés l'un de l'autre. Ils ne peuvent interagir qu'à travers une API fournie par le système. Les threads partagent une information sur l'état du processus, des zones de mémoires, ainsi que d'autres ressources. En fait, à part leur pile d’appel, et quelques rares exceptions, les threads partagent tout. 
Puisqu'il n'y a pas de changement de mémoire virtuelle, la commutation de contexte entre deux threads est moins coûteuse en temps que la commutation de contexte entre deux processus.

## Thread vs Coroutine
Une coroutine est comme une sous-routine mais "détachée": l'appelant n'a pas besoin d'attendre le retour de l'appelé pour continuer, mais peut le consulter quand il en a besoin. Des coroutines peuvent "vivre" dans un même fil d'exécution (thread), ou pas.

## Primitive:
Fonction ultra bas niveau, juste au dessus de la couche matérielle, optimisé par rapport au matériel utilisé dans chaque machine.

## Section critique:
Partie d'un programme qui accède à une ressource critique (variable, zone mémoire), c'est-à-dire utilisés par plusieurs tâches s'exécutant en concurrence.

## Verrou (lock):
Il dispose de deux primitives: _acquire_ qui ferme le verrou et _release_ qui l'ouvre. Une tâche qui exécute _acquire_ est bloquée si le verrou est déjà fermé. Ceci sera le cas tant qu'un _release_ n'a pas été exécuté par la tâche ayant acquis le verrou quand celui-ci était ouvert.

## Mutex:
Primitive pour empêcher des tâches d'accéder en même temps à une ressource, basée sur une **attente active** (boucle infinie) tant que la ressource est utilisée et souhaitée par une autre.

## Sémaphore:
Un Sémaphore est une structure permettant à un certain nombre de tâches d'accéder à une ressource. 
Le sémaphore contient un compteur qui compte le nombre de tâches accédant à la ressource. Le nombre maximal de places disponibles est défini à l'initialisation du sémaphore.
LEs tâches accèdent à la ressource critique à l'aide de la primitive _P_. Celle-ci bloque la tâche si le compteur a déjà atteint sa valeur max ou sinon, elle lui  donne l'accès à la tâche et incrémente le compteur.
Une tâche ayant terminé son accès à la ressource critique exécute l'autre primitive _V_. Ceci déclenche une notification auprès des éventuelles tâches bloquées et décrémente le compteur. 
Un Mutex est un Semaphore binaire (nb max = 1), donc mutuellement exclusif.
Le sémaphore a été inventé par Edsger Dijkstra et utilisé pour la première fois dans le système d'exploitation THE Operating system.
![Image de Semaphore](https://commons.wikimedia.org/wiki/File:Semaphore_SEM.png#/media/Fichier:Semaphore_SEM.png)


## Moniteurs
Hoare et Brinch-Hansen ont inventé le moniteur pour gérer les ressources partagées.
C'est un verrou avec la possibilité de définir des conditions. Chaque condition permet de gérer une file d'attente de processus souhaitant accéder à une ressource ou à un état particulier. Hoare a montré l'équivalence avec un Sémaphore.
Les moniteurs sont implémentés dans de nombreux langages, par exemple dans Java avec _Wait_ et _Notify_ ou dans Python (objet _Condition_).
[Ici](https://en.wikipedia.org/wiki/Concurrent_Pascal), on trouve un exemple dans Concurrent Pascal, langage créé à partir de Pascal par Brinch-Hansen.

## Interblocage (deadlock):
L'interblocage se produit, par exemple, lorsqu'une tâche T1 ayant déjà acquis la ressource R1 demande l'accès à une ressource R2, pendant que la tâche T2, ayant déjà acquis la ressource R2, demande l'accès à la ressource R1. Chacun des deux tâches attend alors la libération de la ressource possédée par l'autre. La situation est donc bloquée.
Un interblocage peut également se produire si une seule tâche demande l'accès à une ressource qu'elle a déjà acquise (par exemple récursivité) -> mutex réentrant


## Famine:
La famine est un problème que peut avoir un algorithme d'exclusion mutuelle, lorsqu'un processus est perpétuellement privé des ressources nécessaires afin de terminer son exécution. Il se produit lorsqu'un algorithme n'est pas équitable, c'est-à-dire qu'il ne garantit pas à tous les threads souhaitant accéder à une section critique une probabilité non nulle d'y parvenir en un temps fini.
## Interblocage (Deadlock):


## Situation de compétition:
Deux tâches accèdent à une ressource partagée et des lectures et écritures se bousculent, ce qui résulte en des corruptions de données.
Dans les cas réels, ceci se produit souvent de manière sporadique et provoque des bugs de manière aléatoire qui sont très difficiles à détecter et encore moins à corriger.

## Atomicité:
Opérations d'une tâche qui s'exécutent entièrement sans pouvoir être interrompues avant la fin de leur déroulement.
Idéalement, en un cycle d'horloge du CPU mais à cause du parallélisme, ceci ne permet pas d'assurer qu'il n'y ait des situations de compétition...
Exemples typiques:  TAS (Test And Set), FAA (Fetch And Add), CAS (Compare And Swap), etc.


## Inversion de priorité:
Si des tâches de priorités différentes accèdent à des ressources partagées (protégées par un mutex ou autre), il peut se produire des inversions de priorités:
Ex: La tâche B (basse priorité) acquiert le mutex X. Un événement réveille la tâche A (haute priorité); A essaye d'obtenir le mutex mais il est encore acquis par la tâche B, la tâche A est donc mise en attente. 
Solutions: analyse approfondie des programmes, chien de garde, etc.

## Python: GIL
Chaque processus Python est accompagné d'un interpréteur qui est protégé par un verrou global (GIL). Ainsi, les différents threads produits au sein d'un même processus ne peuvent pas s'exécuter simultanément. Pas de problème pour les problèmes asynchrones (I/O avec des temps de réponse longs) puisque dans ce cas, dès qu'une requête I/O est lancée, le thread se met en attente et laisse les autres s'exécuter. Par contre, les threads qui utilisent de manière prolongée le CPU (calcul intense) ne se mettent pas en attente et veulent rester collés au CPU (CPU bound). L'ordonnanceur doit donc les arracher de force au CPU pour laisser la place aux autres threads et le calcul n'est pas optimisé, au contraire. Voilà pourquoi il faut utiliser du multi processus et non pas du multi thread avec Python pour optimiser les tâches avec beaucoup de temps de calcul.

## Futures, Promises:
Des abstractions de plus haut niveau ont été développées afin de disposer de l'expressivité de la concurrence sans les inconvénients associés à l'usage des primitives de synchronisation de bas niveau.

## Ordonnanceur (scheduler):
Dans le noyau de l'OS, son rôle est de partager le temps du (des) coeurs pour les attribuer à telle ou telle tâche.
C'est une partie essentielle de l'OS car un mauvaise gestion du temps de CPU ruinerait les performances de la machine.
Chaque changement de contexte est coûteux en temps car il faut sauvegarder la pile du process A, charger la pile de B puis restaurer l'état du coeur (registres).


## Actor's Model
Tout est acteur! Chaque acteur peut créer de nouveaux acteurs ainsi que des messages qu'il peut destiner à ses rejetons. Les messages sont transmis de manière asynchrone. 
_Ils permettent de s'assurer que la compétition se passe sans corruption?_

## Réseau neuronal
En imitant ce qu'on sait du fonctionnement du cerveau humain (pas grand-chose!), les réseaux neuronaux permettent de fabriquer des machines capables d'apprendre en se basant sur des exemples, donc en apprenant.
Les neurones ont des entrées dont chaque valeur est multipliée par un poids. Une fonction de sommation de ces entrées permet d'obtenir une valeur qui sera couplée avec une fonction de seuil (dont le but est de s'écarter de la réaction linéaire). Cette sortie (discrète ou pas) sera alors renvoyée vers une couche suivante de neurones, etc.
La première couche est la couche d'entrée, la dernière la couche de sortie. Les couches intermédiaires sont les couches cachées.
