L'API doit permettre la récupération des informations de notre blockchain ainsi qu'à gérer les différentes opérations nécessaires au bon fonctionnement du webapp.

Cette API sera une API REST:
Commun: engine
* GET /api/nodes - récupérer la liste des noeuds

Si une node n'a pas généré de hash depuis X temps, il est supprimé

Dédié au webapp
* GET /api/users/{id} - récupérer un utilisateur
* GET /api/users/{id}/nodes - récupérer les noeuds d'un utilisateur

Structure de données:
Engine:
* ID
* IP Address
* Port
* isAlive
* Public key

Technologies:
NodeJS