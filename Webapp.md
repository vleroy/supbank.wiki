# Principe
L'application Web permet aux utilisateurs d'explorer graphiquement le contenu de la blockchain. Un cas d'utilisation typique pour un explorateur de chaînes de blocs est de vérifier le solde d'une adresse ou d'une clé de publication donnée ou de vérifier qu'une transaction donnée est incluse dans la chaîne de blocs.

# Fonctionnalités
## Comptes utilisateurs
* Créer un compte
* Se connecter à son compte via email/Facebook/Google

## Interfaces web
### Page d'accueil
* Afficher les derniers blocs de transactions et les dernières transactions validées par les différents noeuds.
* Rechercher une transaction par adresse du portefeuille (clé publique)/Noeuds/Identificateur du bloc

### Page détails d'une transactions
* Obtenir les détails d'une transactions (expéditeur/réceptionnaire/montant)

### Page d'état des noeuds
* Afficher une carte en direct du réseau, y compris tous les noeuds connus 

# Technologies
* VueJS
* VueMaterial
* [Vue-i18n](https://kazupon.github.io/vue-i18n/) pour l'internationalisation
* Pour la cartographie il faudrait jeter un oeil à [d3](https://github.com/d3/d3). Exemple de réalisation : [http://d3.artzub.com/wbca/](http://d3.artzub.com/wbca/)
* Et pour la géolocalisation d'une IP il y a cette API hyper simple http://ip-api.com/docs/api:json
* [Lib visualisation des noeuds](http://visjs.org/docs/network/)
* [Lib node pour image de fond] (https://vincentgarreau.com/particles.js/#default)