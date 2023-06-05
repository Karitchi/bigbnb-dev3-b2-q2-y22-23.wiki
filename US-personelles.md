##*Si les liens ne fonctionnent pas, ils se trouvent dans le temps du projet onglet vidéo ! (excel / vidéo)

# Bilan des implémentations individuelles d'US

## Modification hôtel [Koninckx Corentin]

### 1. Analyse de la US individuelle

* [lien vers la description de la US]( https://github.com/users/Karitchi/projects/4/views/1?pane=issue&itemId=21683146)
* [lien vers le document excel de checklist sur Teams](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/GX_Validation-USXX_Corentin-KONINCKX_description-fonctionnalite.xlsx?d=w6c117e77f6a84e32b9f53b3aca8e6ca5&csf=1&web=1&e=RlwqDb)

_[Pour rappel : L'étudiant a individuellement analysé et rédigé une User story intéressante (non triviale) qui nécessite du backend et du frontend (non liée à la gestion de compte/inscription/connexion) et le wiki indique clairement quelle est sa US. ]_

[Pour chaque étudiant :
- mettre le lien vers sa US personnelle
- mettre le lien vers le fichier de checklist déposé sur Teams, rempli par un autre étudiant qui a vérifié et validé la bonne rédaction complète de la US)]


### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://ephec.sharepoint.com/:v:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/[G12_Video-US_Corentin-KONINCKX_description-fonctionnalite.mp4](https://ephec.sharepoint.com/:v:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/G12_Video-US_Corentin-KONINCKX_description-fonctionnalite.mp4?csf=1&web=1&e=MtZ2fS)?csf=1&web=1&e=MtZ2fS)

[Pour chaque étudiant, le lien vers sa vidéo déposée sur Teams qui présente sa US personnelle. L'étudiant dépose sur Teams une vidéo de présentation de sa US personnelle et fourni le lien dans le wiki. Ce peut être une vidéo très simple, enregistrée comme une réunion Teams par exemple. La vidéo ne doit pas dépasser 10 min.

Cette vidéo doit contenir :

- 1) Faire une démo, montrer que ça fonctionne, ce que ça fait.
- 2) Montrer que la description de cette US se trouve dans le backlog et qu'elle semble bien complète
     (ordre clair dans le backlog, titre, valeur, description, maquettes, scénarios de validation, découpe en tâches)"
- 3) Montrer que cette US se trouve dans votre gestionnaire de tâche, de manière claire, au bon endroit, avec la bonne personne assignée, complétée comme il se doit
- 4) Montrer les commits git liés à votre US, quand ils ont eu lieux, l'utilisateur qui les a réalisé, dans quelle branche, avec des noms clairs
- 5) Expliquer techniquement comment votre US fonctionne, si besoin avec des schémas, par exemple pour une fonctionnalité web : montrer le code du frontend intéressant, comment les actions sont gérées, comment l'information arrive au backend, comment le backend traite, comment la DB est utilisée, comment l'information revient, comment elle est traitée en front end pour mettre à jour, les api utilisées, la logique, etc...
- 6) Expliquer ce que vous avez réalisé pour le testing de votre fonctionnalité.
     (test par un autre membre du groupe pour valider, mais surtout avec les outils pour automatiser les tests, ainsi que l'avis du client.) ]

### 3. Bilan

_[Bilan sur ce qui a été réalisé : qualité de la réalisation, difficultés rencontrées,... ]_

Lors de la réalisation du formulaire de modification pour un site similaire à Airbnb, j'ai été confronté à certains défis, notamment pour comprendre la relation entre le front-end et le back-end. Cependant, la structure organisée des dossiers et fichiers dans Django m'a grandement aidé à m'adapter et à mieux appréhender cette relation.

En ce qui concerne la qualité de réalisation, j'ai veillé à suivre les bonnes pratiques de développement et à maintenir un code propre et bien structuré. J'ai mis l'accent sur l'organisation des différentes parties du formulaire, la validation des données entrées par l'hôtelier, ainsi que la gestion des erreurs et des messages de retour pertinents.

Cependant, j'ai rencontré des difficultés lors de la manipulation des requêtes HTTP. Comprendre le fonctionnement des requêtes GET, PUT (PATCH par la suite), et les différentes méthodes disponibles a été un véritable défi pour moi. J'ai dû investir du temps et des efforts supplémentaires pour maîtriser cet aspect, mais cela m'a permis d'acquérir de nouvelles compétences et de renforcer mes connaissances en développement web.

## US perso étudiant 2 [Maes Simon]

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://github.com/users/Karitchi/projects/4/views/1?pane=issue&itemId=27981721)
* [lien vers le document excel de checklist sur Teams](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants/Documents%20partages/General/workshops/Description%20d%27une%20User%20Story/D%C3%A9p%C3%B4t%20des%20US%20avant%20la%20fin%20du%20workshop/Workshop-US_Simon-Maes.xlsx?d=wb81cf1a5d38c4b58b24885d497889086&csf=1&web=1&e=3yTJbt)

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://ephec.sharepoint.com/:v:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/G12-US_Simon-MAES_liste_hotels_r%C3%A9servations%5BINCOMPLET%20-%20Test%5D.mp4?csf=1&web=1&e=R1YfGT)

### 3. Bilan
Je pense avoir implémenté suffisamment de fonctionnalités pour cette US, dans
l'ensemble je suis satisfait, j'aurai bien ajouter 2 ou 3 trucs, mais c'était
plus cosmétique qu'autre chose et malheureusement le temps ne permet pas de
se plonger sur de tels détails.

En terme de difficulté, le plus dur était de comprendre comment bien
implémenter les endpoints de l'API, malgré pas mal de temps d'apprentissage
(la prise en main du backend est plus compliquée que pour le frontend).

## US perso étudiant 3 [Nicolas BIERMEZ]

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://github.com/users/Karitchi/projects/4/views/1?pane=issue&itemId=28932667)
* [lien vers le document excel de checklist sur Teams](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/[Workshop-US_Nicolas-Biermez-V2.xlsx](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/Workshop-US_Nicolas-Biermez-V2.xlsx?d=w67cd288bb72f4ac3b7b6562397d79497&csf=1&web=1&e=EKAsfo)?d=w67cd288bb72f4ac3b7b6562397d79497&csf=1&web=1&e=EKAsfo)

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://ephec.sharepoint.com/:v:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/G12_Vid%C3%A9o_us_Nicolas_Biermez_commentaires.mp4?csf=1&web=1&e=PRE2vV)

### 3. Bilan
Je suis plutôt satisfait de l'implémentation de ma user story. Malgré des débuts difficile avec django et vue, je suis arrivé à comprendre le fonctionnement des deux technologie et à coder cette fonctionnalité de réservation d'hôtel.
La fonctionnalité n'est pas forcément complète dans le sens ou les utilisateurs ne peuvent pas payer leur réservation avec une carte de banque, mais l'encart de réservation est tout de même fonctionnel et s'intègre bien avec le reste de la page.
Les tests permettant d'être certain de la validité de la réservation et la sécurisation de cette us m'ont aussi permis de comprendre comment cela fonctionnait.


## Filtre Résultat hotel  [Maxime Renguet]

### 1. Analyse de la US individuelle

* [lien vers la description de la US](https://github.com/Karitchi/big_b_n_b/issues/1)
* [lien vers le document excel de checklist sur Teams](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants/Documents%20partages/General/workshops/Description%20d%27une%20User%20Story/D%C3%A9p%C3%B4t%20des%20US%20avant%20la%20fin%20du%20workshop/[Workshop-US_Maxime_Renguet.xlsx](https://ephec.sharepoint.com/:x:/r/sites/DEVIII-ProjetWeb2023-Etudiants/Documents%20partages/General/workshops/Description%20d%27une%20User%20Story/D%C3%A9p%C3%B4t%20des%20US%20avant%20la%20fin%20du%20workshop/Workshop-US_Maxime_Renguet.xlsx?d=waf80eec860f44de08cee604a890c6189&csf=1&web=1&e=Gs86II)?d=waf80eec860f44de08cee604a890c6189&csf=1&web=1&e=Gs86II)

### 2. Présentation de la US individuelle

* [lien vers la vidéo de présentation sur Teams](https://ephec.sharepoint.com/:v:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/[G12-Video-US_Maxime_Renguet_filtre_resulat.mkv](https://ephec.sharepoint.com/:v:/r/sites/DEVIII-ProjetWeb2023-Etudiants-G12/Documents%20partages/G12%20-%20Hotels/vid%C3%A9os/G12-Video-US_Maxime_Renguet_filtre_resulat.mkv?csf=1&web=1&e=0Un85J)?csf=1&web=1&e=0Un85J)

### 3. Bilan
Pour ma part la réalisation consistait à faire un filtre qui permetrait de n'afficher que les résultant correspondant aux critères de recherche de l'utilisateur. Avant de commencer, la difficulté se situait pour moi au niveau du backend, mais finalement avec l'ORM cela a été plutot facile. En réalité la difficulté a été pour moi du coté frontend car j'ai voulu présenté la possibilité de filtré la plus ergonomique possible mais je n'ai pas vraiment réussi à trouver ce que je rechais réelement dans le temps qui m'y était consacré. Finalement j'ai trouvé l'approche API très intéressante et m'a donné envie d'approfondir un peu plus la question.

