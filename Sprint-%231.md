## Sprint 1 : 30/09 - 14/10


### Audric
---

* **Travail sur la gestion de projet :** J'ai travaillé sur l'élaboration du WBS. J'ai mis en forme des tâches plus précises à partir des users stories du **Backlog**. Le découpage à permis de trouver plus facilement une estimation du temps. J'ai ensuite mis toutes ces tâches sous forme de diagramme WBS. Voici la liste des tâches : https://docs.google.com/spreadsheets/d/1o1EDNBiHa7J4rkEH6tZk9IvwduC9VrGYJXL_cNzbzns/edit#gid=0

### Félix

---

* **Travail sur la réflexion de la conception :** J'ai réfléchi à la future architecture simplifiée des différentes parties de notre application. J'ai fait une [représentation](https://codefirst.iut.uca.fr/git/DAFLDev/DAFLMusic/src/branch/master/Documentation/Images/Repr%C3%A9sentation%20archi.png) pour pouvoir l'expliquer.

	* Le modèle est composé de nos classes et autres en Dart/Flutter.
    
    * La base de données (en PostgreSQL) sert pour toutes les informations à conserver : tous les likes, les informations des comptes utilisateurs, les messages.

	* Le service web servira à traiter les informations en direct donc trier les localisations et envoyer à chaque utilisateur la liste des profils qu'il peut voir.
    
    * La CI/CD est pour nos tests.
    
    * L'API Web Spotify sera pour récupérer les musiques en direct.
    
    * L'ORM fera les requêtes vers la base de données, il y a des outils à utiliser en Dart pour le faire.
    
    * L'image Docker sera celle sur Code#0 (il faut apprendre à s'en servir).
    
### Dorian

---

* **Création de ticket et organisation du Kanban :** J'ai écrit les différents tickets sur Code first pour pouvoir organiser le Kanban, puis nous les avons modifié avec les nouvelles informations du Kanban que Félix et Audric ont changés. J'ai ensuite organiser ces tickets dans le Kanban dans les différentes sections que propose ce tableau.

