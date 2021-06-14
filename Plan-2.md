# La concurrence, c'est quoi et à quoi ça sert?
# Modèle 1: fils d'exécution avec mémoire partagée
## problème du dîner des philosophes, famine et interblocages
## verrous, sémaphores (Dijkstra 1964), conditionelles et moniteurs (Hoare 1974)
# Modèle 2: état partagé avec transactions
## idée venant des bases de donnée
## transactions pessimistes (avec verrous) ou optimistes (avec plusieurs tentatives)
## mention du langage Clojure
# Est-ce une bonne idée d'avoir un état partagé?
## les problèmes diminuent si l'état n'est que local (pas besoin de verrous!)
## les problèmes diminuent si seul des immutables sont communiqués (pas besoin de transactions!)
# Modèle 3: Acteurs et Messages
## Acteurs (Hewitt 1973 et Hoare 1978) pouvant envoyer/recevoir des messages, créer des acteur et changer d'état interne
## Messages asynchrones à des "boîtes aux lettres" (0, 1 ou plus par acteur)
## mention du langage Erlang
# Modèle 4: Events et Event handlers
## Events asynchrones d'origine interne ou externe
## Pas de "call stack" mais un "event loop"
## fonctions de callback
# Petit aperçu du "bas-niveau"
## futures/promises pour des tâches asynchrones
## coroutines comme alternative/complément aux threads

