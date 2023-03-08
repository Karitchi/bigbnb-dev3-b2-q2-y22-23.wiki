# Architecture 

![diagram backend](https://user-images.githubusercontent.com/92528553/223557496-210545a4-8387-4e4b-b13e-64d491b16f74.png)
Le frontend communique avec l'interface de l'API à l'aide de requêtes HTTP(GET, POST, DELETE, ADD, PUT). Celle-ci vont générer une demande à la base de donnée via le serveur Django. La base donnée va renvoyé les informations demandées sous forme de JSON. La page HTML sera générée cotée serveur où le JSON y sera intégré. Pour finir le browser du client affichera la page demandée.


# Backend

Django
Maria DB

## 1. Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial. 

Notre choix s'est porté sur Django car:

c'est un framework rapide comparé aux framework PHP comme Laravel [1] et même s'il est moins rapide que node JS avec son fonctionnement asynchrone, notre projet ne nécéssite pas forcement de fonctionner en asynchrone car peut de connexions simultanées et le taux de requête vers la base de donnée ne sera pas élevé [2][3][4].

Niveau sécurité, Django est plus performant que ses concurants laravel et node JS [5].

Le modèle MVP permet de créer des modules ce qui rend les "views" réutilisable et facilite le développement [6], d'autre part le code d'un serveur backend Node Js peux très vite se complexifier (>asynchrone) et imbriqué des callback les uns dans les autres ce qui rend le code plus difficle à lire.

De plus Django possède une grande flexibilité, une bonne évolutivité

![Recap](https://user-images.githubusercontent.com/92528553/223571322-cf870726-13fa-4cdc-a108-60940b3c6cd7.png) [7]


## 2. Organisation du code
![Screenshot 2023-03-08 222437](https://user-images.githubusercontent.com/92528553/223853609-6d74e94d-c74e-4df1-a415-80a90f59e946.png) [11]



## 3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

## 4. Fonctionnement
Le frontend communique avec l'interface de l'API à l'aide de requêtes HTTP(GET, POST, DELETE, ADD, PUT). Celle-ci vont générer une demande à la base de donnée via le serveur Django. La base donnée va renvoyé les informations demandées sous forme de JSON. La page HTML sera générée cotée serveur où le JSON y sera intégré. Pour finir le browser du client affichera la page demandée.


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


## 2. Diagrammes
[Schémas EA / Relationnel de la DB]
### schéma relationnel
![image](https://user-images.githubusercontent.com/86003342/223776357-aae923e5-feae-4af7-b75b-6d1a04a67e7c.png)

### schéma e.a.

[Texte expliquant les diagrammes et justifiant les choix de conception]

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