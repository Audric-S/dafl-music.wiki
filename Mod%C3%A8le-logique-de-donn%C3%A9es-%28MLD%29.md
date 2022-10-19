```mermaid
erDiagram 
    Utilisateur { 
        char id 
        varchar nom 
        varchat prenom
        varchar tokenSpotify
        numeric age
    }
    Musique {
        char id
        varchar titre
        varchar artiste
        varchar album
        
   
    }
    Utilisateur ||--|{ Musique : contains

```

---