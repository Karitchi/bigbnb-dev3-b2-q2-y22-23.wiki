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


Pour assurer la sécurité de notre application, il est essentiel de prendre des mesures pour protéger les éléments clés tels que le code, la base de données (DB) et le serveur. Chacun de ces éléments joue un rôle crucial dans la disponibilité, la confidentialité et l'intégrité de notre système. 

1. Le code :
Le code source de notre application doit être sécurisé pour éviter toute intrusion ou exploitation malveillante. Les éléments importants à sécuriser dans le code incluent les informations sensibles telles que les clés d'API, les mots de passe, les jetons d'authentification, et les algorithmes de chiffrement utilisés. En protégeant ces informations confidentielles, nous empêchons les attaquants d'accéder aux fonctionnalités sensibles de notre application et de compromettre la confidentialité des données.

2. La base de données (DB) :
La DB contient les données vitales de notre application, telles que les informations des utilisateurs, les transactions, les paramètres de configuration, etc. Il est essentiel de sécuriser la DB pour garantir la confidentialité et l'intégrité de ces données. Cela implique la mise en œuvre de mesures de sécurité telles que l'accès restreint aux utilisateurs autorisés, la gestion des privilèges, le chiffrement des données sensibles et la surveillance des activités suspectes. En protégeant notre DB, nous évitons les fuites de données, les modifications non autorisées et les attaques potentielles contre l'intégrité de notre système.

3. Le serveur :
Le serveur sur lequel notre application est hébergée est un autre élément clé à sécuriser. Cela inclut des mesures telles que la configuration sécurisée du serveur, la mise à jour régulière des logiciels et des correctifs de sécurité, la protection contre les attaques de déni de service (DDoS), l'utilisation de pare-feu, et la gestion appropriée des accès et des identifiants. La sécurisation du serveur garantit la disponibilité continue de notre application, protège contre les tentatives d'intrusion et les vulnérabilités connues, et réduit les risques liés aux attaques malveillantes.

En sécurisant ces éléments importants - le code, la DB et le serveur - nous garantissons la disponibilité de notre application pour les utilisateurs, préservons la confidentialité des données sensibles, et maintenons l'intégrité de notre système. Il est important d'adopter une approche holistique de la sécurité, en mettant en place des pratiques de sécurité solides à chaque niveau de notre application pour minimiser les risques potentiels et protéger les intérêts de nos utilisateurs et de notre entreprise.

### Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

Voici une analyse des menaces potentielles pour chaque élément (le code, la DB et le serveur) en termes de probabilité et d'impact d'attaque :

1. Le code :

- Menaces potentielles :
  - Injection de code : Les attaquants peuvent exploiter les vulnérabilités du code pour injecter du code malveillant et exécuter des actions non autorisées.
  - Vol de code source : Les attaquants peuvent accéder au code source de l'application et le voler, compromettant ainsi la propriété intellectuelle et facilitant la création d'attaques ciblées.
  - Vulnérabilités connues : Les attaquants peuvent exploiter les failles de sécurité connues dans le code pour compromettre l'application.

- Probabilité : La probabilité de ces menaces dépend de la qualité du code, de la popularité de l'application, de la visibilité du code source, et des pratiques de développement sécurisé mises en place.

- Impact de l'attaque : Les attaques sur le code peuvent entraîner des dysfonctionnements de l'application, des fuites de données sensibles, des perturbations du service, et potentiellement une compromission du système.

2. La base de données (DB) :

- Menaces potentielles :
  - Accès non autorisé : Des attaquants peuvent tenter d'accéder à la DB en utilisant des identifiants volés, des techniques de force brute ou des failles de sécurité.
  - Vol de données : Les attaquants peuvent extraire des données sensibles de la DB, y compris les informations des utilisateurs, les informations financières, etc.
  - Altération des données : Les attaquants peuvent modifier ou supprimer des données de la DB, entraînant ainsi des incohérences et une perte d'intégrité des données.

- Probabilité : La probabilité de ces menaces dépend de la qualité des mesures de sécurité mises en place, de la visibilité de la DB, de la valeur des données stockées et de la sophistication des attaquants potentiels.

- Impact de l'attaque : Les attaques contre la DB peuvent entraîner des violations de la confidentialité des données, des pertes financières, des dommages à la réputation de l'entreprise et des conséquences légales.

3. Le serveur :

- Menaces potentielles :
  - Attaques DDoS : Les attaquants peuvent tenter de submerger le serveur avec un trafic excessif, entraînant une indisponibilité temporaire ou prolongée de l'application.
  - Intrusion sur le serveur : Des attaquants peuvent exploiter les vulnérabilités du serveur pour accéder aux ressources, exécuter des commandes malveillantes ou compromettre d'autres parties du système.
  - Exploitation des failles de sécurité : Les attaquants peuvent exploiter les failles de sécurité connues dans les logiciels du serveur pour compromettre l'application et accéder aux données sensibles.

- Probabilité : La probabilité de ces menaces dépend de la visibilité du serveur, des mesures de sécurité mises en place, de la popularité de l'application, et du niveau de sophistication des attaquants potentiels.

- Impact de l'attaque : Les attaques contre le serveur peuvent entraîner une indisponibilité de l'application, des perturbations du service, des vols de données, des pertes financières, et des problèmes de confidentialité.

En général, les attaques de vol de données, les attaques d'accès non autorisé et les attaques DDoS sont considérées comme des menaces à haut risque en raison de leur probabilité relativement élevée et de l'impact significatif qu'elles peuvent avoir sur la disponibilité, la confidentialité et l'intégrité du code, de la base de données et du serveur.

### Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

Voici quelques contre-mesures possibles pour chaque menace identifiée :

1. Menace : Vol de données
   - Contre-mesure : Chiffrer les données sensibles en transit et au repos, en utilisant des protocoles de chiffrement tels que HTTPS, SSL/TLS et le chiffrement de la base de données.
   - Contre-mesure : Mettre en place des contrôles d'accès stricts pour limiter l'accès aux données sensibles uniquement aux utilisateurs autorisés.
   - Contre-mesure : Effectuer des sauvegardes régulières des données et stocker les sauvegardes dans des emplacements sécurisés.

2. Menace : Accès non autorisé
   - Contre-mesure : Mettre en place un système d'authentification robuste, tel qu'une combinaison de mots de passe forts, d'authentification à deux facteurs et de mesures de protection contre les attaques par force brute.
   - Contre-mesure : Utiliser des pare-feux et des listes de contrôle d'accès pour limiter l'accès au serveur et aux services seulement aux adresses IP autorisées.
   - Contre-mesure : Effectuer des audits de sécurité réguliers pour identifier les vulnérabilités potentielles et les corriger rapidement.

3. Menace : Attaque DDoS
   - Contre-mesure : Utiliser un service de protection contre les DDoS pour filtrer le trafic malveillant et atténuer les attaques.
   - Contre-mesure : Configurer des seuils de trafic et des limites de bande passante pour détecter et bloquer les connexions suspectes.
   - Contre-mesure : Mettre en place une architecture de serveur évolutive pour distribuer la charge lors d'une attaque DDoS.

### Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

Au quotidien, pour s'assurer que l'application n'est pas compromise, il est essentiel de mettre en place un processus de surveillance et de maintenance efficace. Les membres de l'équipe seront responsables de cette tâche et pourront s'appuyer sur différentes sources d'informations, notamment :

1. Logs :
   - Les logs de l'application seront disponibles dans les conteneurs Docker correspondants, dans les dossiers spécifiques tels que "/home/user/data/nom_du_conteneur". Ces logs fourniront des informations précieuses sur l'activité de l'application, les erreurs éventuelles et les tentatives d'accès non autorisé.
   - Les logs système et d'accès peuvent également être consultés sur les plateformes utilisées, telles que Cloudflare et Google Cloud Platform. Ces logs permettront de détecter des activités suspectes au niveau du réseau et de l'infrastructure.

2. Monitoring :
   - La mise en place d'un système de monitoring permettra de surveiller en temps réel les performances de l'application, les ressources système, la disponibilité et d'autres métriques clés. Des outils tels que Prometheus, Grafana ou Datadog peuvent être utilisés pour collecter et visualiser ces données.
   - Les métriques du serveur, des conteneurs Docker et de la base de données MariaDB devront être surveillées afin de détecter les éventuelles anomalies ou les pics d'utilisation.

## Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

Non, jusqu'à présent, nous n'avons pas utilisé d'outils de vérification de la sécurité spécifiques pour notre application, ni effectué de pentest en collaboration avec un autre groupe. Cependant, nous reconnaissons l'importance de ces mesures pour garantir la sécurité de notre application.

À l'avenir, nous envisageons sérieusement d'implémenter des outils de vérification de la sécurité, tels que des scanners de vulnérabilités automatisés, des outils d'analyse statique du code ou des outils de détection d'intrusion. Ces outils peuvent nous aider à identifier les faiblesses potentielles de notre application et à renforcer sa sécurité.

De même, nous envisageons également de collaborer avec des groupes de sécurité ou des experts externes pour effectuer des tests de pénétration (pentests) de notre application. Les pentests peuvent révéler des vulnérabilités et des scénarios d'attaques réalistes, nous permettant ainsi de prendre des mesures préventives pour améliorer la sécurité de notre application.

La sécurité de notre application est une priorité pour nous, et nous continuerons à explorer ces options pour renforcer davantage notre posture de sécurité.

## Cadre légal

### Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]
En tant que site web permettant la réservation d'hôtels, notre application est soumise à certaines contraintes légales afin de garantir la protection des utilisateurs et la conformité aux réglementations en vigueur. Voici les principales contraintes légales qui s'appliquent à notre application :

1. Protection des données personnelles : Nous devons respecter les lois sur la protection des données personnelles, telles que le Règlement Général sur la Protection des Données (RGPD) en Europe ou des lois similaires dans d'autres juridictions. Cela implique la collecte, le stockage et le traitement appropriés des informations personnelles des utilisateurs, ainsi que la mise en place de mesures de sécurité pour prévenir les violations de données.

2. Sécurité des paiements : Étant donné que notre application permet les réservations et les paiements en ligne, nous devons nous conformer aux normes de sécurité des paiements, telles que le standard PCI DSS (Payment Card Industry Data Security Standard). Cela garantit la protection des données sensibles liées aux transactions financières des utilisateurs.

3. Droit de la consommation : En tant que plateforme de réservation d'hôtels, nous devons respecter les lois sur la protection des consommateurs. Cela peut inclure des dispositions concernant l'information précontractuelle, le droit de rétractation, les pratiques commerciales déloyales, et la résolution des litiges.

4. Propriété intellectuelle : Nous devons nous assurer de respecter les droits de propriété intellectuelle, tels que les droits d'auteur et les marques déposées, en évitant la violation de ces droits dans le contenu et les informations affichées sur notre site web.

5. Législation sur le tourisme : Selon la juridiction dans laquelle nous opérons, il peut y avoir des réglementations spécifiques liées à l'activité touristique et à la réservation d'hôtels. Nous devons nous conformer à ces lois et réglementations, par exemple en ce qui concerne les licences ou les taxes touristiques.

Il est important de souligner que les contraintes légales peuvent varier en fonction du pays ou de la région dans laquelle notre application est utilisée. Par conséquent, nous devons rester vigilants et nous tenir informés des évolutions légales pertinentes pour notre activité, afin de maintenir la conformité et d'assurer la confiance des utilisateurs dans notre application.

### Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

![Alt Text](https://media.giphy.com/media/Az1CJ2MEjmsp2/giphy.gif)

## Bilan de la sécurisation

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]



















































