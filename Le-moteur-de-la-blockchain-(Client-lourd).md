# Principe
Moteur permettant la validation des transactions en cours et envoyant à l'ensemble des clients la blockchain.

## Tokens
Pour éviter la conversion directe entre devises, vous avez besoin d'un jeton/argent qui sera utilisé dans toutes les transactions. Vous êtes libre de choisir le prix/valeur du jeton.

## Réseaux Peer-to-Peer
Le réseau peer-to-peer blockchain empêche tout participant ou groupe de participants de contrôler l'infrastructure sous-jacente ou compromettre l'ensemble du système. Les participants au réseau sont tous égaux et adhèrent aux mêmes protocoles.

Un participant ou un groupe de participants est un nœud. Chaque fois qu'une nouvelle transaction se produit, tous les nœuds du réseau qui veulent maintenir la dernière version de la blockchain doivent mettre à jour leur copie de l'enregistrement en ajoutant la nouvelle transaction.

## Sécurité
La solution doit prévenir la fraude et la falsification. La chaîne de blocage doit être immuable (pas de suppression/modification après validation d'une transaction).

## Mécanisme de consensus
Le mécanisme de consensus est l'aspect le plus important et le plus vital de la conception de la chaîne de blocs. C'est le fondement de la confiance entre les utilisateurs que les données stockées sur la chaîne de blocage ne peuvent pas être trafiquées. Ce titre, il doit présenter les caractéristiques suivantes :
* Haute performance (faible latence, grand nombre de transactions par seconde)
* Faible consommation d'énergie
* Irrévocabilité des transactions

## Confidentialité
La blockchain doit être "privée de par sa conception" pour respecter la vie privée des utilisateurs. Vous devez mettre en place une solution de "pseudonymisation" pour vous assurer que toutes les données sont conservées sous une forme qui ne permet pas l'identification directe d'un utilisateur.

## Ressources utiles
* https://www.youtube.com/watch?v=SccvFbyDaUI 
* https://www.youtube.com/watch?v=SSo_EIwHSd4 
* https://www.youtube.com/watch?v=l9jOJk30eQs 
* https://www.youtube.com/watch?v=Lx9zgZCMqXE 
* https://bitcoin.org/en/developer-guide


# Fonctionnalités
* Stocker la blockchain
* Envoyer la blockchain
* Validation d'une transaction
* lister/renvoyer les peers
* Lister/renvoyer les blocks
* Généerer les hash
* Valider une transaction

# Technologies
* C++ + lib QT
* ???

# Blocks
* Hash
* PreviousHash
* Date
* Transaction
 * Adresse publique de l'expéditeur
 * Adresse publique du destinataire
 * Montant de la transaction
 * Solde de l'expéditeur
* Preuve de travail