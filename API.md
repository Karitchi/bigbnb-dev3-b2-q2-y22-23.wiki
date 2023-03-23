# API

Nous avons décidé d'utiliser Django pour concevoir l'API sans son ORM dans un but 
de plus grande liberté.

Dans la plupart des endpoints, l'utilisateur devra être connecté (*soit en tant que client,
soit en tant qu'hôtelier, dépendant de la ressource*). 
Par exemple, pour accéder aux informations d'un client, celui-ci devra être connecté
et seul lui pourra voir/modifier ses informations. Pour représenter la connexion d'un
client **OAuth2** est actuellement utilisé (*même si ce n'est peut-être la manière
définitive de se connecter*).

**Swagger** a été choisi pour documenter l'API, car permettant beaucoup de liberté.

Pour tester l'API, **Postman** a été choisi.

[Lien vers la liste des endpoints documentés](https://app.swaggerhub.com/apis/MachiganMC/big_bnb/0.0.1#/)