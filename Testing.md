# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

## Tests unitaires : Bilan

[A indiquer : 
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]

### Nombre de tests : 24 (*parfois composés d'autres petits tests*)

### Méthodologie des valeurs d'inputs :
Pour tous les tests unitaires de l'API, les mêmes utilisateurs étaient utilisés pour les méthodes **GET**,
**PATCH** et **DELETE**. Pour la méthode **POST**, des informations étaient générées aléatoirement.

### Tableau input output :
Une base de données de tests étaient utilisées pour les tests avec des entrées de chaque entité.
[Via la méthode ``setUp()`` appelée à chaque lancement des tests](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L43-L81) :

- [Ville](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L46)
- [Utilisateur Hôtelier](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L47-L52)
- [Hôtelier](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L53)
- [Utilisateur Client](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L55-L60)
- [Client](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L61)
- [Hôtel](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L63-L70)
- [Booking](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L72-L81)

Lors des méthodes **POST**, des données étaient générées, mais parfois certaines données dépendent d'autres (*un
hôtel est appartenu par un hôtelier*) dans ces cas, les données précédemment insérées via la méthode ``setUp()``
sont utilisées.
- [Ville via `get_new_city_json()`](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L111-L117)
- [Booking via `get_new_booking_json()`](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L83-L93)
- [Hôtel via `get_new_hotel_json()`](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L128-L136)
- [Client via `get_new_client_json()`](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L138-L148)
- [Hôtelier via `get_new_hotel_owner_json()`](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L157-L161)
- [Utilisateur via `get_new_user_json()`](https://github.com/Karitchi/big_b_n_b/blob/89b29248f6fded595fa124f5e1c51754f92250f3/back/big_b_n_b/tests_utils.py#L227-L233)


### Code coverage : 
Les tests unitaires ont été faits côté backend, le frontend sera testé via les tests end-to-end.
- [Code Coverage *big\_bnb-booking-city*](https://ephec.sharepoint.com/:i:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/Images/Code%20Coverage/projet-booking-city.png?csf=1&web=1&e=CbJyxi)
- [Code Coverage *client-hotel-hotel\_owner*](https://ephec.sharepoint.com/:i:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/Images/Code%20Coverage/client-hotel-hotel_owner.png?csf=1&web=1&e=VI2xa2)
- [Code Coverage *user*](https://ephec.sharepoint.com/:i:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/Images/Code%20Coverage/user.png?csf=1&web=1&e=eMak6V)

### Liens vers le code des tests :
Chaque entité du backend a été testée séparément (*ayant des endpoints et utilisations différentes*).
- [Fichier Utilitaire aux Tests](https://github.com/Karitchi/big_b_n_b/blob/dev/back/big_b_n_b/tests_utils.py)
- [Tests Booking](https://github.com/Karitchi/big_b_n_b/blob/dev/back/booking/tests.py)
- [Tests City](https://github.com/Karitchi/big_b_n_b/blob/dev/back/booking/tests.py)
- [Tests Client](https://github.com/Karitchi/big_b_n_b/blob/dev/back/client/tests.py)
- [Tests Hotel](https://github.com/Karitchi/big_b_n_b/blob/dev/back/hotel/tests.py)
- [Tests Hôtelier](https://github.com/Karitchi/big_b_n_b/blob/dev/back/hotel_owner/tests.py)
## Tests d'intégration : Bilan 

[Idem]


## Tests end-to-end : Bilan

https://github.com/Karitchi/big_b_n_b/tree/dev/front/tests/e2e

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Etudiant 1 (MAES Simon)
Il est assez difficile de montrer les tests end-to-end, j'ai donc préféré présenter les tests via une vidéo
en les expliquant :

[Vidéo Tests E2E](https://ephec.sharepoint.com/:v:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/D%C3%A9monstrations%20Test%20E2E%20-%20Simon%20MAES.mp4?csf=1&web=1&e=yqkhUV)

[Tests E2E](https://github.com/Karitchi/big_b_n_b/blob/main/front/tests/e2e/specs/MyHotels-MyBookings.spec.js)

[Tests Unitaires](https://github.com/Karitchi/big_b_n_b/blob/main/back/user/tests.py)

## Etudiant 2 (KONINCKX Corentin)
https://github.com/Karitchi/big_b_n_b/blob/dev/front/tests/e2e/specs/modification.spec.js

## Etudiant 3 (Biermez Nicolas)
https://github.com/Karitchi/big_b_n_b/blob/dev/front/tests/unit/informations.spec.js
https://github.com/Karitchi/big_b_n_b/blob/dev/front/tests/unit/caroussel.spec.ts
https://github.com/Karitchi/big_b_n_b/blob/dev/front/tests/unit/backButton.spec.ts

## Maxime Renguet
Les test unitaires et d'intégrations ont été présenté en même temps que la vidéos de la US perso (cfr. vidéos US perso)

