# Sources récupérées de Discord

## Concurrence vs Parallélisme

https://medium.com/fintechexplained/advanced-python-concurrency-and-parallelism-82e378f26ced

## Futures
* https://en.wikipedia.org/wiki/Futures_and_promises

## Python
* https://medium.com/@santiagobasulto/python-concurrency-tutorial-a5a8aee3b595
* https://docs.python.org/fr/3.9/library/concurrent.futures.html#module-concurrent.futures
* Et ça pour le traitement plus "bas niveau" avec ces lock et compagnie:
  https://docs.python.org/fr/3.9/library/threading.html

## Langages spécifiquement dédiés à la concurrence
* https://fr.wikipedia.org/wiki/Erlang_(langage) 
* https://fr.m.wikipedia.org/wiki/Go_(langage)

## "prof à voie haut perchée"
* https://pagesperso.lip6.fr/Fabrice.Kordon/index.php?N1=3&N2=1
* chapitre 0: https://pagesperso.lip6.fr/Fabrice.Kordon/moocprc2017.php
* Playlist ("mais je vais chercher ailleurs car il ne parle pas de futur!)
  https://www.youtube.com/watch?v=FhHjcewB2AE&list=PLABHMI-ayZf49IyE3Uqy9I08zc0DinNrS
## future à partir de locks
https://code.activestate.com/recipes/84317/
## Utilité du verrou
petite séquence vidéo avec le programme sans verrou qui voit les données corruptes puis avec le verrou, ça corrige le problème.
(Java) https://drive.google.com/file/d/1Vdr6SUTpHQuxvP_gm_GJJMiDa_zFNrHG/view?usp=sharing

Python et son GIL nous empêche de corruptionner des données partagées...
https://drive.google.com/file/d/1JVJ7Ybyam5DHuzSx-lBI_qnS26fkGWkM/view?usp=sharing
