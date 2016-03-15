# Information

Les trames de communication du chat listé ci-dessous sont à encapsuler dans les trames de l'authentification destinées au sous-commande.[Voir ici.](https://github.com/arkeine/Fierce-Galaxy/wiki/Protocole-de-communication#autres-commandes)


# Protocole

Les messages sont regroupées par groupes de fonctionnalité

## Envoi message

Le client veux poster un message sur le canal courant

1. C->S "MES**:**POST**:**_message_"

### Réception de message

Le serveur notifie le client d'un nouveau message dans son canal courant

1. S->C "MES**:**DELIVERY**:**_pseudo du posteur_**:**_horodatage_**:**_message_"

### Changement de canal

Le serveur change le canal courant du client

1. S->C "MES**:**CANAL**:**_titre du canal_"

