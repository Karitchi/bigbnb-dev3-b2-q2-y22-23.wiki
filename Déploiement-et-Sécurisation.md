# Déploiement
## Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

1. Configuration matérielle :
La plateforme GCP offre une grande flexibilité en termes de configuration matérielle des VM. Nous avons pu sélectionner une configuration adaptée à nos besoins, en ajustant les ressources (CPU, mémoire) pour garantir de bonnes performances de notre application web. De plus, GCP dispose d'une infrastructure robuste et fiable, ce qui assure une disponibilité élevée de notre site.

2. Prix compétitif :
Google Cloud Platform propose une tarification compétitive et transparente pour l'hébergement de nos VM. Nous avons pu choisir parmi différentes options de tarification et bénéficier d'un modèle de paiement à l'usage, ce qui nous permet de maîtriser nos coûts en fonction de la demande de notre site web.

3. Garanties fournies par le fournisseur :
En choisissant GCP, nous bénéficions de la réputation et de l'expertise d'un fournisseur de services cloud de premier plan. Google Cloud Platform garantit une disponibilité élevée de ses services, avec des SLA (Service Level Agreements) bien définis. Cela nous assure une disponibilité et une fiabilité optimales de notre application web, minimisant les risques de temps d'arrêt non planifiés.

4. Écosystème et outils complémentaires :
En optant pour GCP, nous avons accès à un écosystème riche d'outils et de services complémentaires. Cela nous permet de tirer parti des fonctionnalités avancées de la plateforme, tels que les services de base de données managés, les services de surveillance et de logging, ainsi que des options de mise à l'échelle automatique pour nos ressources.

En conclusion, nous avons choisi d'héberger notre site web sur une machine virtuelle sur la plateforme Google Cloud Platform en raison de sa configuration matérielle flexible, de son prix compétitif, des garanties fournies par le fournisseur et de l'écosystème d'outils complémentaires disponibles. Cette décision nous permet de bénéficier d'une infrastructure solide, d'une disponibilité élevée et d'une maîtrise des coûts, tout en profitant des avantages d'un fournisseur cloud de premier plan.

## Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

Nous avons mis en place une méthodologie de déploiement du code sur notre serveur en suivant les étapes suivantes :

1. Clonage du référentiel GitHub :
Tout d'abord, nous clonons le référentiel GitHub contenant notre code source sur notre serveur. Cela nous permet d'obtenir la dernière version de notre application web.

2. Organisation des dossiers :
Une fois le référentiel cloné, nous organisons les dossiers en déplaçant les dossiers "front" et "back" à l'intérieur du dossier "data" situé dans "/home/user/data". Cette structure de dossiers est spécifique à notre configuration et permet de séparer les différents composants de notre application.

3. Déploiement des conteneurs Docker avec Docker Compose et Portainer :
Nous utilisons Docker Compose pour orchestrer le déploiement de nos conteneurs Docker. Nous avons créé un fichier de configuration Docker Compose qui décrit les services nécessaires à notre application, tels que le service Node.js, le service Python, le service MariaDB et le service Nginx Proxy Manager. Chaque conteneur est configuré avec des bind mounts appropriés, liant les répertoires du conteneur aux dossiers correspondants sur notre serveur. Nous utilisons également Portainer, une interface de gestion Docker, pour faciliter le déploiement et la gestion des conteneurs.

4. Adaptation du code :
Une fois les conteneurs déployés, nous effectuons les modifications nécessaires dans le code pour l'adapter à notre serveur. Cela peut inclure des configurations spécifiques au déploiement, telles que la configuration des bases de données ou des connexions réseau.

Le déploiement ou la mise à jour du code sur notre serveur se produit lorsque nous effectuons les étapes ci-dessus. Lorsque nous avons des modifications à apporter à notre application, nous clonons le référentiel, organisons les dossiers, redéployons les conteneurs Docker et adaptons le code si nécessaire.

Nous n'avons pas encore mis en place l'automatisation du processus de déploiement, mais nous avons envisagé d'utiliser des outils tels que des scripts shell ou des outils de déploiement continus tels que Jenkins ou GitLab CI/CD. Ces outils offrent la possibilité de déclencher automatiquement le processus de déploiement dès qu'un nouveau commit est effectué dans le référentiel ou lorsqu'une fusion est réalisée dans une branche spécifique. Cette approche automatisée simplifie et accélère le processus de déploiement, réduisant ainsi les erreurs potentielles et améliorant l'efficacité de notre flux de travail de développement.

En mettant en place cette automatisation, nous pourrions bénéficier d'une intégration continue et d'un déploiement continu (CI/CD), ce qui permettrait de déployer rapidement les nouvelles fonctionnalités et correctifs tout en garantissant la stabilité de notre application. Ces outils de déploiement continu fournissent également des fonctionnalités avancées telles que des tests automatisés, des environnements d'intégration et de pré-production, ainsi que des mécanismes de rollback en cas de problème lors du déploiement.

En envisageant d'implémenter l'automatisation du processus de déploiement à l'avenir, nous nous assurerions une gestion plus efficace des mises à jour du code sur notre serveur et une meilleure collaboration entre les membres de l'équipe de développement.
# Sécurisation 
## Analyse de la sécurité

### Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB
- et le serveur. ]

### Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

### Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

## Cadre légal

### Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

### Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

## Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]



















































