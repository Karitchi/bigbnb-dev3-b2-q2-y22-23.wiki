# Architecture

![diagram backend](https://user-images.githubusercontent.com/92528553/223557496-210545a4-8387-4e4b-b13e-64d491b16f74.png)
Le frontend communique avec l'interface de l'API à l'aide de requêtes HTTP(GET, POST, DELETE, PUT). Celle-ci vont générer une demande à la base de donnée via le serveur Django. La base donnée va renvoyé les informations demandées sous forme de JSON. La page HTML sera générée cotée serveur où le JSON y sera intégré. Pour finir le browser du client affichera la page demandée.


# Backend

Django
Maria DB

## 1. Justification du choix

Notre choix s'est porté sur Django car:

c'est un framework rapide comparé aux framework PHP comme Laravel [1] et même s'il est moins rapide que node JS avec son fonctionnement asynchrone, notre projet ne nécéssite pas forcement de fonctionner en asynchrone car peu de connexions simultanées et le taux de requête vers la base de donnée ne sera pas élevé [2][3][4].

Niveau sécurité, Django est plus performant que ses concurants laravel et node JS [5].

Le modèle MVP permet de créer des modules ce qui rend les "views" réutilisable et facilite le développement [6], d'autre part le code d'un serveur backend Node Js peux très vite se complexifier (>asynchrone) et imbriqué des callback les uns dans les autres ce qui rend le code plus difficle à lire.

De plus Django possède une grande flexibilité, une bonne évolutivité

![Screenshot 2023-03-16 082855](https://user-images.githubusercontent.com/92528553/225545418-1f95963c-3fd1-4511-98b4-a6641988cbec.png)
 [7]


## 2. Organisation du code
![Screenshot 2023-03-08 222437](https://user-images.githubusercontent.com/92528553/223853609-6d74e94d-c74e-4df1-a415-80a90f59e946.png) [11]



## 3. Diagramme de classes UML

[Diagramme de classes]
[Explication textuelle du diagramme de classes]

## 4. Fonctionnement
Le frontend communique avec l'interface de l'API à l'aide de requêtes HTTP(GET, POST, DELETE, PUT). Celle-ci vont générer une demande à la base de donnée via le serveur Django. La base donnée va renvoyé les informations demandées sous forme de JSON. La page HTML sera générée coté front end à partir des données contenues dans les informations sous JSON. Pour finir le browser du client affichera la page demandée.

exemple:

1. Le frontend envoie une requête HTTP à l'interface de l'API. Les types de requêtes HTTP possibles sont GET, POST, DELETE et PUT.

2. L'interface de l'API reçoit la requête HTTP et la transmet au serveur Django pour traiter la demande. Les réponses HTTP possibles à cette étape sont des codes de statut de réponse, tels que 200 OK, 404 Not Found ou 500 Internal Server Error.

3. Le serveur Django accède à la base de données pour récupérer les informations demandées. Les réponses HTTP possibles à cette étape sont des codes de statut de réponse, tels que 200 OK, 404 Not Found ou 500 Internal Server Error.

4. La base de données renvoie les informations demandées sous forme de JSON au serveur Django. Les réponses HTTP possibles à cette étape sont des codes de statut de réponse, tels que 200 OK, 404 Not Found ou 500 Internal Server Error.

5. Le serveur Django génère la page HTML en incorporant les données JSON dans le code HTML. Les réponses HTTP possibles à cette étape sont des codes de statut de réponse, tels que 200 OK, 404 Not Found ou 500 Internal Server Error.

6. Le serveur envoie la page HTML au navigateur du client en réponse à la requête HTTP initiale. Les réponses HTTP possibles à cette étape sont des codes de statut de réponse, tels que 200 OK, 404 Not Found ou 500 Internal Server Error.

7. Le navigateur du client affiche la page HTML générée par le serveur Django. Aucune réponse HTTP n'est nécessaire à cette étape, car la page HTML est déjà affichée dans le navigateur.

# Base de données

Maria DB

## 1. Justification du choix

1. MariaDB a de meilleur performance que PostgreSQL pour les requête simple, mais la tendance s'inverse pour les requêtes plus complexes. [8] [9]
   Maria DB étant une amélioration de MySQL, cette dernière a des performance moindres [10].

2. Fiabilité et stabilité : MariaDB est une base de données open source qui est largement utilisée dans de nombreuses entreprises et organisations, y compris Google, Wikipedia, WordPress, etc. Elle est connue pour être fiable, stable et performante.
3. Facilité d'utilisation : MariaDB est facile à installer, à configurer et à utiliser. Elle est compatible avec de nombreuses plates-formes et langages de programmation.
4. Sécurité : MariaDB offre un certain nombre de fonctionnalités de sécurité intégrées, telles que la prise en charge de SSL/TLS pour les communications chiffrées et l'authentification basée sur les certificats.
5. Évolutivité : MariaDB peut gérer des bases de données de grande taille et est conçue pour être évolutive. Elle peut gérer des charges de travail importantes avec des performances élevées.
6. Coût : MariaDB est une base de données open source et gratuite. Elle peut être téléchargée et utilisée gratuitement, ce qui peut réduire les coûts pour votre projet.

## 2. Gestions des rôles et des permissions
### Visiteur
- Visionner les pages des hotels

### Visiteur connecté
- Visionner les pages des hotels
- Faire un commentaire ou une review d'un hotel
- Consulter mon historique de réservation
- Mettre un hotel dans mes favoris
- Faire une réservation
- Faire un paiement

### Hôte
- Visionner les pages des hotels
- Créer un hotel
- Supprimer hotel
- Modifier hotel
- Consulter les réservations pour mes hotels
- Accepter une demande de réservation
### Administrateur
- Accès interface de gestion du site web
- Accès base de donnée
- Gestion des utilisateurs et des permissions
- Consulter la page d'un hotel

## 3. Diagrammes
### Schéma relationnel
![Schéma DB](https://i.imgur.com/gRVpBLf.png)

### Schéma e.a.
![Diagramme UML](https://i.imgur.com/Ad5Lkb0.png)
- #### City - Hotel :
  Un hôtel va toujours se trouver dans une ville, il ne peut donc pas exister sans
  ville. Par contre, une ville peut exister sans hôtel.
- #### Hotelier - Hotel :
  Un hôtelier doit devoir posséder au moins un hôtel pour pouvoir être
  hôtelier et un hôtel doit toujours avoir un hôtelier.
- #### Hotelier - User :
  Un hôtelier est un utilisateur, mais ayant un ou des hôtels. Il possède
  donc les mêmes données qu'un utilisateur sans hôtel.

- #### Booking - User :
  Un utilisateur peut faire une réservation (booking). Il n'est pas obligé
  d'en faire et peut en faire plusieurs à la fois.
- #### Booking - Hotel :
  Une réservation (booking) ne peut se faire que sur un hôtel, par contre
  un hôtel peut avoir plusieurs réservations.


# Bibliographie
### [1] Cabot, Django vs Laravel: A Comparison of Web Application Frameworks, https://www.cabotsolutions.com/django-vs-laravel-a-comparison-of-web-application-frameworks, consulté le 07/03/23
### [2] Stackify, When to Use (and Not to Use) Asynchronous Programming: 20 Pros Reveal the Best Use Cases, https://stackify.com/when-to-use-asynchronous-programming/, consulté le 07/03/23
### [3] N. Rastogi, Why you should use Node.js over Django, https://levelup.gitconnected.com/why-you-should-use-node-js-over-django-f6870dd8dac0?gi=29b5d2057150, consulté le 07/03/23
### [4] R. Sikder, Asynchronous Programming : Why, When and Why Not!, https://medium.com/@rajatsikder/asynchronous-programming-use-cases-86727de31992, consulté le 07/03/23
### [5] geeks for geeks, Which One is Most Demanding Back-End Web Framework between Laravel , Node.js and Django ?, https://www.geeksforgeeks.org/which-one-is-most-demanding-back-end-web-framework-between-laravel-node-js-and-django/, consulté le 07/03/23
### [6] Baeldung, Difference Between MVC and MVP Patterns, https://www.baeldung.com/mvc-vs-mvp-pattern, consulté le 07/03/23
### [7] Monocubed, Detailed Web Framework Comparison With Pros And Cons, https://www.monocubed.com/blog/web-development-framework-comparison/, consulté le 07/03/23
### [8] Liam, PostgreSQL vs MariaDB(MySQL) 2015,  https://leliam.com/blogposts/postgresql-vs-mariadb-mysql-2015-@4WsWDM0SAS0w7wTYxKqDyu/, consulté le 07/03/23
### [9] C. Mitchell, PostgreSQL vs MariaDB Performance comparison, https://www.sqlpipe.com/blog/postgresql-mariadb-performance, consulté le 07/03/23
### [10] P. Friedenbach, Benchmark: MariaDB vs MySQL on Commodity Cloud Hardware, https://mariadb.com/resources/blog/benchmark-mariadb-vs-mysql-on-commodity-cloud-hardware/, consulté le 07/03/23
### [11] Samyak, Django project structure best practice 2022, https://studygyaan.com/django/best-practice-to-structure-django-project-directories-and-files, consulté le 08/03/23