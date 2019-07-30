# Expression fonctionnelle
L'objectif principal de ce premier PoC est de permettre les transactions entre utilisateurs. L'utilisateur pourra envoyer des fonds par l'intermédiaire de son porte-monnaie électronique. Une fois la transaction validée par l'utilisateur, elle sera convertie en jetons puis soumise à validation sur le réseau décentralisé de la chaîne de blocs.

Une transaction est faite de : Une adresse publique de l'expéditeur, une adresse publique du destinataire.

* Une adresse publique de l'expéditeur 
* Adresse publique du destinataire (une ou plusieurs)
* Montant de la transaction

Chaque nœud du réseau de la chaîne de blocs devra valider (ou non) la transaction au moyen d'un algorithme cryptographique. Chaque transaction est horodatée et ajoutée à la chaîne de blocage après validation.

Chaque nœud doit avoir une copie de la chaîne de blocs. Vous êtes libre d'utiliser n'importe quel moteur de stockage approprié (base de données, fichiers, ...) tant que la chaîne de blocs est toujours disponible et décentralisée.