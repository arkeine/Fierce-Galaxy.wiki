#Liste des interactions client-serveur

## Module de chat
- Envoi message _Le client veux poster un message sur le canal courant_
- Diffusion message _Le serveur notifie le client d'un nouveau message dans son canal courant_
- Changement canal _Le serveur change le canal courant du client_

## Module de gestion des salons
- Listage des salons _Le client demande au serveur la liste des salons ouvert_
- Création d'un nouveau salon _Le client demande au serveur la création d'un salon_
- Suppression d'un salon _Le client demande au serveur la suppression d'un salon qu'il a initialement créé_
- Entrée dans un salon _Le client entre dans un salon_

## Module de salon
- Listage des maps _Le client demande au serveur la liste des maps disponibles_
- Envoi map personnalisée _Le client envoi une map personnalisé au serveur_
- Choisir map _Le client propriétaire du salon sélectionne une map (existante)
- Renvoyer un joueur _Le client propriétaire du salon renvois un joueur_
- Définir le nombre maximal de joueur _Le client propriétaire du salon défini le nombre de joueurs maximum_
- Démarrage de la partie _Le client propriétaire du salon démarre la partie quand tout les joueurs sont prêt_
- Sélection de couleur _Le client défini la couleur de son camps_
- Sélection de spawn _Le client défini l'emplacement de départ de son camps_
- Changement de status _Le client indique qu'il est prêt à commencer la partie_
- Notifier un changement _le serveur informe les clients d'une modification du salon_

## Module gestion partie de jeu
- Diffusion action joueur _Le serveur notifie les clients d'un changement/action dans la partie_
- Envoi action _Le client envoi une action au serveur_
