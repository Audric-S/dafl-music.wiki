# Sprint 3 : 


## Audric

* Github Mvc exemple : https://github.com/brianegan/flutter_architecture_samples/tree/master/mvc/lib/src


* **Recherche sur un architecture de persistence:** Data Transfer object 

	* https://martinfowler.com/eaaCatalog/dataTransferObject.html
    * https://www.baeldung.com/java-dto-pattern
	* https://developer.android.com/topic/architecture/data-layer
    * https://codewithandrea.com/articles/flutter-repository-pattern/
    * https://infinum.com/handbook/android/project-architecture/mobile-app-architecture
    * https://rv26t.developpez.com/tutoriels/dotnet/c-sharp/data-transfert-object-partie1/#LII
    
    * https://librecours.net/module/picasoft/run/pg01/exempleConfighba.xhtml



---
## Félix



---
## Dorian

* **Récupération des coordonnées satélites de l'utilisateur** J'ai écrit une fonction permettant de récupérer la longitude et la latitude de l'utilisateur à chaque ouverture de l'application. J'ai utilisé le module "geolocator" de Flutter pour récuperer ces informations. La fonction renvoie une Tuple de 2 'double', qui correspondent à la latitude et à la longitude.

* **Codage d'une fonction en PHP qui retourne la distance entre deux coordonées GPS** J'ai codé une fonction PHP permettant de comparer les coordonées GPS de deux utilisateurs afin de retourner la distance en mètre entre ces deux points. J'explique comment la fonction marche dans une page explicative (pas encore écrite). J'ai aussi commencé à coder une fonction, toujours en PHP, renvoyant la liste des utilisateurs à moins de 100 mètres de l'utilisateur ciblé, mais il manque 75% de la fonction car j'attend de bien comprendre comment marche notre serveur Web de notre projet.

---
## Lucas

* **Binding des pages** J'ai bindé les pages settings pour modifier le mot de passe et le nom d'utilisateur, j'ai aussi bindé la page principale en faisant une nouvelle classe 'Spots' qui est un lien entre un utilisateur et une musique. La page principale permet maintenant d'ajouter réelement les musiques dans la playlist. Le bouton message peut maintenant permettre a l'utilisateur d'écrire un message qui peut etre envoyer a un utilisateur (possible mais en attente de la base de données et de définir entre nous comment on va gerer la messagerie... package ou par nous meme). Enfin la page des messages permet maintenant d'écrire et envoyer un message en affichant bien a droite les messages venu du usercourant et a gauche celui de son interlocuteur ( reste encore une fois a voir entre nous comment on va gerer la messagerie).

* **notifications d'erreur et fonction de vérification input** J'ai fais des notifications personnalisés qui sont appelé grace a une fonction notamment pour avertir l'utilisateur d'une mauvaise entré ou d'une action qui c'est bien achevé ( modification mot de passe etc). Cette fonction a été utile notamment pour Audric afin de finaliser la connexion et l'inscription des utilisateurs en BDD.

* **Finalisation des pages** J'ai fini les interfaces de l'appli, il reste uniquement la page des préférences musicales qui nécessite l'API (arrive bientot).