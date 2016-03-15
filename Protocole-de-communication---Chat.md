
# Messagerie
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

