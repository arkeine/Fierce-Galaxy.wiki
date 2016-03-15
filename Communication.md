# Objectif

Décrire le protocole de communication entre le client et le serveur.

# Format des trames

Les trames sont envoyées au format texte entre le client et le serveur.

Dans le document ci-dessous, elles sont encadrées par des guillemets qui ne font pas parti du contenu de la trame. Les paramètres variables de la trame sont indiqués en _itallique_ et doivent être remplacés (par des données énumérées listées en dessous  ou des variables).

Le sens de l'envoi de la trame est défini à l'aide de la notation:
* C->S pour client vers serveur
* S->C pour serveur vers client

# Situations de communication

Les situations sont regroupées par groupes de fonctionnalité

##Authentification
### Connexion

Le client se connecte au serveur pour la première fois

**Demande**

1. C->S "CONNECT:_pseudo_"

**Réponse positive**

1. S->C "C_OK:_jeton unique_"

**Réponse négative**

1. S->C "C_ERR:_numero d'erreur_" 

### Déconnexion

Le client informe le serveur qu'il se déconnecte. Le client faisant la demande doit être celui qui à initié la connexion.

**Demande**

1. C->S "DISCONNECT:_jeton unique_"

### Ping

Le client peut émettre un ping au serveur afin de lui faire savoir qu'il est toujours présent, si il n'a pas fait d'autres communications.

**Demande**

1. C->S "PING:_jeton unique_"

### Autres commandes

Le client qui veut émettre d'autres commandes présentes ci-dessous doit les encapsuler dans la trame suivante

**Demande**

1. C->S "COMmAND:_jeton unique_:_contenu de la commande_"

## Messagerie
### Envoi message

Le client veux poster un message sur le canal courant

**Demande**

1. C->S "MES:POST:_jeton unique_:_message_"

### Réception de message

Le serveur notifie le client d'un nouveau message dans son canal courant

**Demande**

1. S->C "MES:DELIVERY:_pseudo du posteur_:_horodatage_:_message_"

### Changement de canal

Le serveur change le canal courant du client

**Demande**

1. S->C "MES:SETCAN:_titre du canal_"

## Salon

