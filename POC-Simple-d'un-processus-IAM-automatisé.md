## Synthèse générale
Le processus de traitement d'une arrivée dans une organisation peut être automatisé de système RH à l'AD.

## Composants
 - Application RH (webapprh)
 - Server qui écoute pour créer un compte AD (serverad)

### webapprh
 - Une application simple Nodejs qui représente le système RH. 
 - Il se connecte localement à une base de donnés mySQL.
 - Il a 1 endpoint pour créer un utilisateur dans la base de donnés.
 - Lorsqu'il crée l'utilisateur, il envoie un webhook au serveur AD.

### serverad
 - Une server web simple aussi Nodejs containerized avec docker.
 - Écoute pour le webhook. 
 - Exécute des shell script pour créer le compte AD avec le CLI azure ad

### Comment Utiliser
 - webapprh
  - `node index` va commencer l'app web

 - serverad
  - `docker-compose up` va commencer le docker container du serverad

 - Lancer une demande
  - `curl -H "Content-Type: application/json" -d '{"nom": "nom", "prenom": "prenom", "statut": "stage", "numero": 12331, "username": "username"}' http://localhost:3000/create` va lancer la demande pour le POC
