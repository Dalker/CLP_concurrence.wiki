* Introduction: la concurrence hors de l'informatique
- le cerveau
- les rails pour les trains
- la cuisine
- les baguettes chinoises des philosophes?
* Concurrence basée sur _fils d'exécution_ et _état partagé-
- exemples fondamentaux: l'OS, toute application distribuée (par exemple un service web)
- threads et processus: I/O vs CPU
- communication synchrone et asynchrone
- nécessité de scheduler/interleaving et indéterminisme: pour être prouvé *correct*, un programme doit être correct pour tous les interleavings possibles
- bout d'exemple de code bydonne introduisant l'exemple bydonne
- problèmes de base: famine, interblocage (deadlock) -> _sections critiques_ à protéger
- solutions de base: verrous, sémaphores, moniteurs, (futures et promises)
- bout d'exemple de code bydonne avec un de ces machins
- solutions plus "haut-niveau": futures et promises
- bout d'exemple de code avec un de ces machins
* Se débarasser de la mémoire partagée: autres paradigmes concurrents
- 1. commits: on garde la mémoire partagée mais on la protège -> langage *Clojure*
- mémoire partagée: c'est mal => préférer les mémoires "localisées" et ne communiquer que par immuables - on remplace alors la mémoire partagée (communication directe) par des messages (communication indirecte)
- 2. Modèle des Acteurs de Hewitt (acteurs et messages - un chouia plus détaillé) -> langage *Erlang*
- 3. Paradigme "événements avec boucle d'événements et callbacks"
* Conclusion/Ouverture
- les réseaux de neurone