# Décomposition 

![Topdown server lvl 1](http://i.imgur.com/9ZBqoc5.png)

* **Communication** s'occupe des échange client-serveur
* **Game**: est la logique, les règles, du jeu
* **Authentication**: authentifier l'utilisateur, connexion au compte
* **Matchmaking**: gestion des salons et découverte d'adversaire

## Communication

![Topdown communication lvl2](http://i.imgur.com/UUKy0EU.png)

La communication avec le client est décomposée en deux parties car chacune d'elle à des besoins spécifiques:

### Around the game

Tout ce qui touche au matchemaking, à l'authentification, au paramétrage, etc.

La latence est acceptable, il n'y a pas besoin d'autant de réactivité que pour la partie de jeu. Il est possible de se simplifier la tache de communication en utilisant WCF.

### Inside a game

La partie de jeu proprement dite

La latence est critique, les actions des joueurs doivent être prisent en comptent le plus vite possible. Dans un premier temps, pour la démo, le module utilisera WCF. Puis, une communication bas niveau via TCP sera implémentée si les performances ne sont pas la.

## Game

Lors d'une conception précédente, le serveur fonctionnait comme suit:

![PreviousDesign](http://i.imgur.com/wtlhJj7.png)

La boucle de jeu était appelée à intervalle régulier et faisait avancer le jeu. L'étape de mise a jour de tout le plateau de jeu est la partie critique: Elle est appelée souvent et pour chaque partie en cours.

Bien que raisonnable pour une partie, multiplié par le nombre de Le problème est que la montée en charge peut être importante avec l'augmentation des parties sur le serveur.

Afin d'anticiper et de minimiser l'impacte, le design a été repensé:

![CurrentDesign](http://i.imgur.com/y21Sfmy.png)

Le jeu est vu comme une fonction du temps (au sens mathématique du terme) et ne nécessite plus de mises à jours continues (via la boucle de jeu). 

L'état du serveur est calculé uniquement quand un événement survient, en fonction du temps. Le gain de performance semble important, mais l’implémentation devient plus complexe. 

## Authentification

//TODO

## Matchmaking

//TODO
