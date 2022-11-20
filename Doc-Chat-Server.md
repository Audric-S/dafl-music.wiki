# Technologies utilisées

## Protocole Websocket

### Présentation générale :

Websocket est une technologie qui permet d’ouvrir de façon permanente un canal de communication bidirectionnel (full-duplex) entre un client et un serveur. Cette technologie repose sur le protocole TCP qui s’occupe du transport des données.

### Fonctionnement :

Avec le protocole WebSocket, il suffit au client d’établir la connexion avec un serveur Web. La connexion entre le client et le serveur s’établit grâce à la phase de handshake du protocole WebSocket. Dans ce cas, le client envoie toutes les identifications nécessaires à l’échange de données au serveur.

Une fois établi, le canal de communication reste semi-ouvert. Le serveur peut s’activer de lui-même et transmettre au client toutes les informations sans que le client ne les demande. Si de nouvelles informations sont disponibles sur le serveur, le serveur les communique au client sans que celui-ci n’ait à émettre de requête.




![WS_vs_HTTP](https://codefirst.iut.uca.fr/git/DAFLDev/DAFLMusic/raw/branch/master/Documentation/Images/WS_vs_HTTP.png)


### Problèmes  : 

Forte utilisation de la batterie du téléphone 


## Protocole MQTT :

MQTT est un protocole de messagerie push-subscribe basé sur le protocole TCP/IP. Dans l’architecture MQTT, il existe deux types de systèmes : les clients et les brokers. Le broker est le serveur avec lequel les clients communiquent. Il reçoit les communications des clients et les retransmet à d’autres clients. Les clients ne communiquent pas directement entre eux, mais par l’intermédiaire du broker. Chaque client peut être soit éditeur, soit abonné, soit les deux.

MQTT est un protocole orienté événements. Afin de minimiser le nombre de transmissions, les données ne sont envoyées ni à intervalles définis, ni en continu. Un client publie uniquement quand il a des informations à transmettre, et un broker n’envoie des informations aux abonnés que quand il reçoit de nouvelles données.


### Problèmes  :

Connexion avec le broker quand l'application est fermé, notification compliquées.

