# Implementer l'API

## Choix d'implementation

### spotify_sdk

Pour implémenter l'API il existe [une librairie spotify_sdk](https://pub.dev/packages/spotify_sdk). C'est une librairie flutter qui wrap les sdk natifs ios et android. Cette méthode est pratique à utiliser, mais pas facile à mettre en place car elle necessite de préparer l'utilisation de 2 API et entraine bien des complications de mise en place par rapport a la solution que nous allons utiliser.

### HTTP

La solution que nous allons utiliser est bien plus general, formatrice et logique, elle consiste a utiliser l'API Web de Spotify en faisant des requetes HTTP.

Pour les requetes HTTP nous utiliserons [un package Flutter](https://pub.dev/packages/http) fait pour, et [la documentation de l'API](https://developer.spotify.com/documentation/web-api/) est assez complete et disponible en ligne.

## Mise en place

### Planification

Voici le shema propose par la documentation de l'API montrant toutes les etapes entrant dans l'authentification :

<p align="center">
  <img src="https://developer.spotify.com/assets/AuthG_AuthoriztionCode.png" />
</p>

### Avancee de l'implementation

#### Etape 1

- [x] get client id 
	* à créer et récup dans dashboard spotify
- [ ] set effective redirect uri 
	* attention à bien mettre une uri https
    * à saisir sur dashboard
    * trouver moyen de récupérer les données envoyées par Spotify sur l'uri, et de retourner sur l'appli
- [x] generate state
	* string aléatoire de 16 caractères à générer dans l'appli
- [ ] choose scopes
	* déterminer nos besoins exact
- [x] open login page in browser
- [ ] get code and state

#### Etape 2

- [x] get client secret
	* à créer et récup dans dashboard spotify
- [ ] get token things

#### Etape 3

...

#### Etape 4

...




