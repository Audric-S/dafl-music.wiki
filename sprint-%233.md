# Sprint 3 : 


## Audric


* **Mise en place de l'accès à la base de données:** J'ai codé les classes permettant à un utilisateur de se connecter. J'ai séparer cela en trois interfaces. Ces interfaces sont : **DatabaseConnexion** qui gère une connection à la base, **DatabaseSearcher** qui cherche si un utilisateur est dans la base, **DataBaseLoader** qui charge les données d'un utilisateur de la base. J'ai également créé une classe qui lit un fichier sur le télephone qui conctient les logs de connexion à la BD afin que les logs ne soient pas sur le repo.

* **Utilisation des notifications graphiques de Lucas:** J'ai utilisé les notification de Lucas pour montrer à l'utilisateur un problème de connexion (mot de passe incorrect, utilisateur déja existant...).

* **Test sur un autre repo d'une Bd containerisé sous docker avec code#0:** J'ai mis en place une base de données postgres via docker sur code#0 afin de pouvoir l'utiliser sans laisser une machine allumée h24 chez moi. Nous pensons qu'il faudra prochainement mettre n place une API qui se chargera de la connexion à la BDD pour ne pas laisser les logs de connexion libre à l'utilisateur. L'explication de la démarche de création de l'image et de son paramétrage sera bientôt disponible sur la page Docker/postgreSQL

* **Mise en place d'un MVC:** J'ai commencé à mettre e place le code en suivant un design MVC.
	* Github Mvc exemple : https://github.com/brianegan/flutter_architecture_samples/tree/master/mvc/lib/src



---
## Félix

* **Avancée de l'API** : J'ai finis décrire la moajorité des méthodes en lien avec l'API Spotify

* **Mise en place de Drone et Sonar** : J'ai mis en place drone qui pour l'instant test si le build se fait et héberge la page web qui permet de récupérer certaines données nécessaires pour l'API de Spotify. Sonar permet de faire l'analyse de code. 


---
## Dorian

* **Récupération des coordonnées satélites de l'utilisateur** J'ai écrit une fonction permettant de récupérer la longitude et la latitude de l'utilisateur à chaque ouverture de l'application. J'ai utilisé le module "geolocator" de Flutter pour récuperer ces informations. La fonction renvoie une Tuple de 2 'double', qui correspondent à la latitude et à la longitude.

* **Codage d'une fonction en PHP qui retourne la distance entre deux coordonées GPS** J'ai codé une fonction PHP permettant de comparer les coordonées GPS de deux utilisateurs afin de retourner la distance en mètre entre ces deux points. J'explique comment la fonction marche dans une page explicative (pas encore écrite). J'ai aussi commencé à coder une fonction, toujours en PHP, renvoyant la liste des utilisateurs à moins de 100 mètres de l'utilisateur ciblé, mais il manque 75% de la fonction car j'attend de bien comprendre comment marche notre serveur Web de notre projet.

---
## Lucas

* **Binding des pages (8h)** J'ai bindé les pages settings pour modifier le mot de passe et le nom d'utilisateur, j'ai aussi bindé la page principale en faisant une nouvelle classe 'Spots' qui est un lien entre un utilisateur et une musique. La page principale permet maintenant d'ajouter réelement les musiques dans la playlist. Le bouton message peut maintenant permettre a l'utilisateur d'écrire un message qui peut etre envoyer a un utilisateur (possible mais en attente de la base de données et de définir entre nous comment on va gerer la messagerie... package ou par nous meme). Enfin la page des messages permet maintenant d'écrire et envoyer un message en affichant bien a droite les messages venu du usercourant et a gauche celui de son interlocuteur ( reste encore une fois a voir entre nous comment on va gerer la messagerie).

* **notifications d'erreur et fonction de vérification input (5h)** J'ai fais des notifications personnalisés qui sont appelé grace a une fonction notamment pour avertir l'utilisateur d'une mauvaise entré ou d'une action qui c'est bien achevé ( modification mot de passe etc). Cette fonction a été utile notamment pour Audric afin de finaliser la connexion et l'inscription des utilisateurs en BDD.

* **Finalisation des pages(4h)** J'ai fini les interfaces de l'appli, il reste uniquement la page des préférences musicales qui nécessite l'API (arrive bientot).

* **Début de reflection a propos de la messagerie(1h)** Nous commencons a reflechir sur comment faire pour réaliser la messagerie et mettre a jour une conversation quand un nouveau message nous est envoyé. Plusieurs possibilités, package stream de flutter, package dédié a des messageries, ou a la main ( solution envisagé car apporte des connaissances ) avec une base de données ...

* ***Annexe: nouveau logo, et esthétique du depot***