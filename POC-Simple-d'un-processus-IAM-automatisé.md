## Synthèse générale
Le processus de traitement d'une arrivée dans une organisation peut être automatisé de système RH à l'AD. POC simple qui démontre l’automatisation de l’arrivée des employés dans un système client. La création d’un utilisateur dans une base de données RH est suivie de la création d’un utilisateur dans azure AD.

## Composants
 - Application web RH (webapprh).
 - Server qui écoute pour créer un compte AD (serverad).

### webapprh
 - Une application simple Nodejs qui représente le système RH. 
 - Il se connecte localement à une base de données mySQL.
 - Il a 1 endpoint pour créer un utilisateur dans la base de donnés. (/create)
 - Lorsqu'il crée l'utilisateur, il envoie un webhook au serveur AD.

### serverad
 - Une server web simple aussi Nodejs containerized avec docker.
 - Écoute pour le webhook sur 1 endpoint. (/createad)
 - Exécute des shell script pour créer le compte AD avec le CLI azure ad.
 - L’utilisateur du conteneur docker doit avoir des privilèges pour créer/supprimer un utilisateur dans Azure AD.
 - Indépendant de l’application web.

### Comment Utiliser
 #### webapprh
  - Execute `node index` dans le dossier _webapprh_ pour commencer l'app web.

 #### serverad
  - Exécuter `docker-compose up` dans le dossier _serverad_ pour commencer le docker container du serverad.

 #### Lancer une demande
  - Configurer et exécuter la commande ci-dessous pour lancer la demande dans le système RH. Cela déclenchera une automatisation sur le serverad pour créer un compte Azure AD.
  - `curl -H "Content-Type: application/json" -d '{"nom": "nom", "prenom": "prenom", "statut": "stage", "numero": 12331, "username": "username"}' http://localhost:3000/create`
