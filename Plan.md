# Plan original (trop long / trop d'implémentation)
* Définition
* programme 1 (simpliste = non dépendante)
* concurrence dépendante -> problèmes (non déterm., Race Condition, etc.)
* programme 2 (avec corruption de données)
* solutions simples: verrous (+ sémaphores, moniteurs, etc.)
* programme 3 (avec verrou)
* problèmes: famine (deadlock)
* programme 4 (deadlock)
* Débogage complexe (systèmes distribués, parallèles, etc.)
* “programme 5” (OS) ordonnanceur, verrous, opérations atomiques (CAS)
* Mécanismes “haut niveau” -> futures
* programme 6 (futures gèrent verrous, communication, prod-cons, etc.)
* accès I/O : multithread permet gain important de vitesse
* programme 7 (I/O: Chronométrage de solutions multi threads ou pas)
* mais si threads = CPU bounded, problème...
* programme 8 (CALCUL: Chronométrage de solutions multi threads ou pas)
* Problème = GIL
* programme 9 (rajoute le multi process au multi thread)
* GIL = Python. Quid des autres langages ???
* programme 10 (Scala, etc.)
* Conclusion: complexe, dangereux mais nécessaire (multi-coeurs, distribué, cloud, OS, cerveau, etc.)
