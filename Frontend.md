# Frontend

**[Technologie(s) choisie(s)]**

## 1. Justification du choix du framework JS

Nous avons opté pour Vue.js, l'une des principales raisons est qu'il est facile à prendre en main notamment grâce à ses expressions d'interpolation qui ne nous forcent pas à apprendre un langage de modèle propriétaire et qui de plus sont facilement compréhensibles ce qui nous permettra de relire avec clarté et facilité le code écrit par les autres membres du groupe, la durée d’apprentissage du framework étant réduite, nous nous réservons plus de temps pour coder et donc réaliser nos objectifs.

Ensuite Vue.js ayant une taille de package plus légère que les autres framework, les temps de chargement s'en retrouveront réduits, le site web ayant pour but d'avoir une grande visibilité auprès du public, il est donc important que le moteur de recherche lui offre un bon référencement, de plus si la page met trop de temps à charger, les visiteurs seront tentés de s'en aller sans même avoir vu le contenu du site.

Dernière chose, Vue.js est plutôt stable, à l'inverse de Angular qui effectue parfois des gros revirements dans le développement de son code et qui casse les projets des développeurs travaillant avec Angular.

![image](https://user-images.githubusercontent.com/92695025/227017542-fcb1273c-0b57-4a10-948c-4ab130684604.png)


## 2. Justification du choix pour la mise en œuvre du CSS (Framework?)
Pour le framework css nous avons choisis Bootstrap pour les raisons suivantes:
* Documentation : Bootstrap est livré avec une documentation détaillée et facile à comprendre qui fournit des exemples de code, des informations sur les composants, les styles et les fonctionnalités. Encore une fois on vise une prise en main facile et rapide du framework.
* Compatibilité : Bootstrap est compatible avec la plupart des navigateurs modernes, ce qui garantit que les sites web construits avec Bootstrap fonctionnent de manière cohérente sur différentes plates-formes. Cela assure une expérience utilisateur optimale pour tous les visiteurs du site.
* Responsivité : Bootstrap est conçu pour être responsive, ce qui signifie que les sites web créés avec Bootstrap s'adaptent facilement à différents appareils et tailles d'écran.
* Facilité d'utilisation : Bootstrap offre une grande variété de composants prêts à l'emploi, tels que des boutons, des formulaires, des modèles, etc., qui peuvent être facilement personnalisés et intégrés dans un site web. Ça va nous permettre de gagner du temps dans le développement et de garantir une cohérence dans le style du site.
* Inconvénients : Bootstrap ne nous permet pas une grande flexibilité, on a pas une grosse liberté de personnalisation des éléments mais nous visons quelque chose de simple et efficace, étant donné que nous avons prévu de rester sobre dans le style du site, ça ne devrait pas poser problème.
Le package est imposant mais il est possible de n'importer que ce dont nous avons besoin.

## exemple:

importation de la grille Bootstrap (html):
```html
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap-grid.min.css">
```
importation bouton/modals (Javascrypt):
```js
import { Modal, Button } from 'bootstrap';
```

on peut tout aussi bien importer dans l'html que dans la partie JavaScript.

![image](https://user-images.githubusercontent.com/92695025/227069780-a2a0e233-f50d-4348-88b5-55e9df346f8c.png)

![image](https://user-images.githubusercontent.com/92695025/227070523-7afe0eab-0ffc-499a-b642-47b7b20d7a04.png)


## 3. Organisation du code
**Vue** a l'avantage de laisser pas mal de libertés concernant sa structure de projet.
Nous nous sommes basés sur l'exemple repris sur le guide de **Vue**¹, de la
structure de base d'un projet **Vue**, ainsi que
des exemples de projet de **Vue** de GitHub². Pour **Bootstrap**, nous allons l'ajouter via la
balise ``<style``.
```
├── index.html
├── main.js
├── assets
│   ├── logo.png
│   └── ...
└── components
    ├── App.vue
    ├── Hotel.vue
    ├── Reservation.vue
    └── ...
```

## 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

## 5.  Fonctionnement

1. L'utilisateur interagit avec l'interface utilisateur du frontend, par exemple en cliquant sur un bouton ou en remplissant un formulaire.

2. L'événement déclenché par l'utilisateur est capturé par le frontend, qui exécute une fonction associée à l'événement.

3. La fonction associée à l'événement peut inclure une requête HTTP(GET, POST, DELETE, PUT) vers l'API Django pour récupérer ou envoyer des données.

4. L'API Django reçoit la requête HTTP et traite la demande en utilisant les données envoyées dans la requête. Par exemple, si la demande est une requête GET pour récupérer des données depuis la base de données MariaDB, l'API Django va interroger la base de données et renvoyer les données sous forme de réponse HTTP.

5. La base de données MariaDB renvoie les informations demandées sous forme de JSON à l'API Django.

6. L'API Django renvoie la réponse HTTP, qui contient les données récupérées depuis la base de données, au frontend.

7. Le frontend reçoit la réponse HTTP contenant les données au format JSON.

8. Le frontend utilise les technologies Bootstrap et Vue.js pour générer dynamiquement le contenu HTML de la page demandée à partir des données JSON reçues.

9. Le navigateur du client reçoit la page HTML et l'affiche à l'utilisateur, qui peut ainsi voir le résultat de son action.

Il est important de noter que la page HTML est générée du côté client et non du côté serveur. Les technologies Bootstrap et Vue.js sont utilisées pour générer la page HTML dynamiquement en utilisant les données JSON reçues du serveur Django.

## 6. Bibliographie 
1. [Exemple de structure de projet Vue](https://vuex.vuejs.org/guide/structure.html)
2. [Exemple de petits projets Vue](https://github.com/vuejs/vuex/tree/main/examples/classic)
3. [comparaison front end js](https://blog.code-jobs.io/tout-savoir-frameworks-javascript/)
4. [comparaison bootstrap / tailwind](https://www.reddit.com/user/Sys_Rex/comments/yut1w2/bootstrap_vs_tailwind_css_comparison/)
5. [comparaison bootstrap / bulma](https://code.pieces.app/blog/bootstrap-bulma)
6. [Docu Bootstrap](https://getbootstrap.com/docs/3.3/getting-started/)
7. [Docu Vue.js](https://vuejs.org/guide/quick-start.html)
8. [Les requêtes HTTP expliquées simplement](https://www.ionos.fr/digitalguide/hebergement/aspects-techniques/requete-http/)