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