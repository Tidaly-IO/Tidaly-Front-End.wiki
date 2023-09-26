# Introduction

Bienvenue dans la documentation du front-end de notre projet Tidaly !

Cette ressource a pour objectif de vous guider dans le développement, la compréhension et la maintenance de la partie front-end de notre application.

Cette documentation est conçue pour vous aider à travailler efficacement sur le front-end de notre projet.


# Prérequis

Avant de plonger dans le développement du front-end de notre application, il est essentiel de s'assurer que votre environnement de développement est correctement configuré et que vous disposez des outils nécessaires.

***

### 1. Pour commencer, assurez-vous d'avoir installé Node.js sur votre système.

Node.js est un environnement d'exécution JavaScript qui nous permet de build notre application front-end. Vous pouvez vérifier la présence de Node.js en ouvrant votre terminal et en tapant `node -v`.

Si Node.js n'est pas installé, vous pouvez le télécharger depuis le site officiel de Node.js (https://nodejs.org/).


### 2. Notre projet front-end repose sur plusieurs dépendances externes.

Parmi les principales, nous utilisons React pour la création d'interfaces utilisateur, Bootstrap un framework CSS pour la création d'interfaces utilisateur esthétiques, Axios pour les requêtes HTTP ainsi que d'autres. Vous pouvez consulter la liste complète des dépendances et leurs versions dans le fichier `package.json` à la racine de notre projet.


### 3. Outils de développement recommandés.

Bien que le choix de l'éditeur de code soit personnel, nous recommandons l'utilisation de Visual Studio Code (VS Code) pour le développement sur notre projet. VS Code offre des extensions et fonctionnalités qui simplifient le développement front-end. Vous pouvez télécharger VS Code gratuitement depuis le site officiel (https://code.visualstudio.com/).

***

Une fois avoir ces prérequis vous serez prêt à passer à la configuration de l'environnement de développement et à la mise en place de notre front-end.

Pour des instructions détaillées veuillez vous référer à la section "Installation et Configuration" de cette documentation.


# Installation et Configuration

Pour commencer à travailler sur le front-end de notre projet suivez ces étapes pour l'installation et la configuration de l'environnement de développement.

***

### 1. Clonage du projet :

pour obtenir une copie du code front-end, ouvrez votre terminal et exécutez la commande suivante :

`git clone git@github.com:Tidaly-IO/Tidaly-Front-End.git`


### 2. Installation des dépendances :

Naviguez vers le répertoire du projet nouvellement cloné et installez toutes les dépendances en utilisant npm (Node Package Manager) :

Pour naviguer vers le répertoire veuillez saisir cette commande dans votre terminal à l'endroit ou vous avez cloné le projet :
`cd nom-du-repertoire`.

Une fois dans le répertoire saisissez cette commande pour installer les dépendances :
`npm install`.

### 3. Démarrer l'application et ses configurations :


1. **Pour démarrer l'application en mode développement exécuter la commande suivante :** `npm start`

* Ouvrez http://localhost:3000 pour l'afficher dans votre navigateur.

* La page se rechargera lorsque vous apporterez des modifications. Vous pouvez également voir des erreurs dans la console.

2. **Pour lancer les tests exécuter la commande suivante :** `npm test`

* Si vous voulez en savoir plus à ce sujet aller voir la section  [lancer des tests](https://facebook.github.io/create-react-app/docs/running-tests)

3. **Pour deployer l'application exécuter la commande suivante :** `npm run build`

* Cette commande compile l'application pour la production dans le dossier de build.

* Il regroupe correctement React en mode production et optimise le build pour des performances optimales.

* Consultez la section sur le [déploiement](https://facebook.github.io/create-react-app/docs/deployment) pour plus d'informations.

***

Une fois que vous avez terminé ces étapes, vous serez prêt à contribuer au développement du front-end de notre projet. 

# React

Dans cette section, nous retrouverons la présentation du framework React.


![react_logo-512](https://github.com/Tidaly-IO/Tidaly-Front-End/assets/72009583/7b1645fb-aa84-46dc-80f0-d88f8747aa46)
***

### 1. Principes Fondamentaux de React

React repose sur un ensemble de principes clés qui en font une bibliothèque populaire pour la construction d'interfaces utilisateur. Les principaux concepts comprennent :

**Composants :** Les composants sont les éléments de base de React. Ils encapsulent à la fois la structure et la logique de l'interface utilisateur. Les composants peuvent être réutilisés à travers l'application pour favoriser la modularité et la maintenabilité du code.

**Propriétés (Props) :** Les composants React peuvent recevoir des données appelées "props". Ces propriétés sont immuables (non modifiables) et permettent de transmettre des données d'un composant parent à un composant enfant. Cela favorise la composition des composants et la réutilisation du code.

**État (State) :** Chaque composant React peut avoir un état interne. L'état est mutable (modifiable) et permet aux composants de gérer et de réagir aux changements. Lorsque l'état d'un composant change, il se réexécute, mettant ainsi à jour l'interface utilisateur en conséquence.

**Cycle de Vie des Composants :** Les composants React passent par un cycle de vie spécifique, du montage (lorsqu'ils sont créés) à la mise à jour (lorsque les props ou l'état changent) et enfin au démontage (lorsqu'ils sont supprimés). Comprendre ce cycle de vie est crucial pour gérer efficacement les interactions utilisateur et les ressources.

### 2. Création de Composants

Pour créer un composant React, vous pouvez choisir entre des composants fonctionnels et des composants de classe. Les composants fonctionnels sont simples et utilisent des fonctions pour définir leur rendu, tandis que les composants de classe offrent des fonctionnalités avancées, telles que la gestion de l'état.

Composants Fonctionnels : Les composants fonctionnels sont des fonctions JavaScript pures qui acceptent des props en entrée et renvoient une représentation de l'interface utilisateur. Ils sont privilégiés pour leur simplicité et leur lisibilité.

Composants de Classe : Les composants de classe étendent la classe React.Component. Ils permettent de gérer l'état interne du composant, d'accéder aux méthodes du cycle de vie et de créer des composants plus complexes.

### 3. Gestion des Événements

React facilite la gestion des événements utilisateur, tels que les clics de souris, les saisies au clavier et les soumissions de formulaires.

Vous pouvez ajouter des gestionnaires d'événements directement dans vos composants en utilisant des attributs d'événements, tels que onClick, onChange, et onSubmit.

Les gestionnaires d'événements sont des fonctions qui définissent le comportement en réponse à un événement spécifique.

### 4. Routage avec React Router

Pour gérer la navigation entre les vues ou les pages d'une application React, vous pouvez utiliser React Router. 

Cette bibliothèque vous permet de configurer des routes pour chaque vue, de lier des composants aux URL et de naviguer entre les vues de manière dynamique. 

React Router contribue à créer des applications à une seule page (SPA) avec une expérience utilisateur fluide.


***

Si vous voulez en savoir plus consulter [la documentation officielle](https://legacy.reactjs.org/docs/getting-started.html)

# Bootstrap

Dans cette section, nous retrouverons la présentation du framework Bootstrap.

![Bootstrap_logo svg](https://github.com/Tidaly-IO/Tidaly-Front-End/assets/72009583/8f813ce3-2959-4e8f-a631-2bcf27de9801)


***

### 1. Principaux atouts

Bootstrap repose sur plusieurs principes clés qui en font un choix attractif pour la conception de l'interface utilisateur :

**Grille (Grid System) :** Le système de grille de Bootstrap permet de créer rapidement des mises en page réactives et adaptées aux appareils de toutes tailles. Il utilise une structure de colonnes et de rangées qui s'adapte automatiquement aux écrans larges, aux tablettes et aux téléphones mobiles.

**Composants Préconçus :** Bootstrap offre une vaste bibliothèque de composants prêts à l'emploi, tels que des boutons, des formulaires, des alertes, des modales, des onglets, des barres de navigation, et bien d'autres.

**Styles Personnalisables :** Bien que Bootstrap propose un style par défaut attrayant, il est entièrement personnalisable. Vous pouvez personnaliser les couleurs, les polices, les marges et d'autres aspects pour correspondre à la charte graphique de votre projet.

**Réactivité :** Bootstrap facilite la création d'interfaces réactives qui s'adaptent à différents appareils. Les classes d'utilitaire permettent de masquer, d'afficher ou de modifier le comportement des éléments en fonction de la taille de l'écran.


### 2. Composants et Utilisation

Bootstrap propose une large gamme de composants que vous pouvez utiliser pour construire votre interface utilisateur. Parmi les composants les plus couramment utilisés, on trouve :

**Boutons :** Créez des boutons stylisés pour les appels à l'action, les liens, et bien plus encore.

**Formulaires :** Utilisez des classes Bootstrap pour styliser les formulaires, les champs de saisie, les cases à cocher et les boutons radio.

**Barres de Navigation :** Créez des menus de navigation élégants avec des options de défilement, de déroulement et de menu déroulant.

**Alertes et Modales :** Affichez des alertes pour informer l'utilisateur et utilisez des modales pour interagir avec les données.

**Icônes :** Bootstrap inclut une bibliothèque d'icônes que vous pouvez utiliser pour enrichir votre interface utilisateur.

**Tables :** Créez des tableaux attrayants et interactifs avec des fonctionnalités de tri et de pagination.

**Composants de Mise en Page :** Utilisez des composants de mise en page comme les jumbotron, les carrousels et les accordéons pour organiser votre contenu.

**Styles de Typographie :** Bootstrap offre une typographie propre et lisible, avec des classes pour les titres, les paragraphes, les listes, et plus encore.

**Composants JavaScript :** Bootstrap inclut également des composants JavaScript interactifs tels que les carrousels, les onglets, et les collapse.

### 3. Personnalisation de Bootstrap

Bien que Bootstrap offre un style par défaut attrayant, vous pouvez le personnaliser : 

**Surcharger les Variables :** Bootstrap utilise un système de variables CSS que vous pouvez surcharger pour modifier les couleurs, les polices et d'autres propriétés.

**Personnaliser les Classes :** Vous pouvez ajouter vos propres classes CSS pour personnaliser davantage les composants Bootstrap.

***

Si vous voulez en savoir plus consulter [la documentation officielle](https://getbootstrap.com/docs/5.3/getting-started/introduction/)


# Typescript

Dans cette section, nous retrouverons la présentation de Typescript.

![Typescript_logo_2020 svg](https://github.com/Tidaly-IO/Tidaly-Front-End/assets/72009583/5d95da8c-aa98-441c-8437-ddf0730a794a)



***

### 1. Typescript


TypeScript est un langage de programmation open source développé par Microsoft. Il s'agit d'une extension de JavaScript qui ajoute des fonctionnalités de typage statique, ce qui en fait un choix populaire pour le développement d'applications front-end et back-end. TypeScript offre de nombreux avantages, notamment une meilleure vérification des erreurs, une meilleure maintenabilité du code.

### 2. Principaux Atouts de TypeScript


**Typage Statique :** L'une des principales caractéristiques de TypeScript est le typage statique. Cela signifie que vous pouvez déclarer le type des variables, des fonctions et des objets à l'avance. Le système de typage permet de détecter les erreurs potentielles dès la phase de développement.


**Maintenabilité Améliorée :** Grâce au typage statique, la maintenance du code est facilitée. Vous pouvez comprendre plus facilement la structure du code, détecter les erreurs plus tôt et refactorer plus efficacement.


**Documentation Générée :** TypeScript génère automatiquement de la documentation à partir des commentaires de type JSDoc dans le code source. Cela permet de créer une documentation claire et à jour pour votre projet.

**Compatibilité JavaScript :** TypeScript est une surcouche de JavaScript, ce qui signifie que tout code JavaScript valide est également du code TypeScript valide. Vous pouvez migrer progressivement vers TypeScript ou incorporer du code JavaScript existant dans un projet TypeScript.


### Caractéristiques Clés de TypeScript


**Déclaration de Types :** Vous pouvez déclarer des types pour les variables, les paramètres de fonction, les propriétés d'objet, etc., en utilisant la syntaxe : `type`.

**Interfaces :** Les interfaces vous permettent de définir des contrats pour la structure des objets, favorisant ainsi la cohérence dans le code.

**Classes :** TypeScript prend en charge les classes, l'héritage, les méthodes et les propriétés, ce qui facilite l'écriture de code orienté objet.

**Modules et Espaces de Noms :** Vous pouvez organiser votre code en modules et en espaces de noms pour éviter les collisions de noms et améliorer la modularité.

**Génériques :** Les génériques vous permettent de créer des composants réutilisables et flexibles qui fonctionnent avec différents types de données.

**Énumérations :** TypeScript prend en charge les énumérations pour définir un ensemble de valeurs nommées.

***

Si vous voulez en savoir plus consulter [la documentation officielle](https://www.typescriptlang.org/docs/)


# Structure du projet

La structure du projet est faite pour améliorer l'organisation, la lisibilité et la maintenabilité du code du front-end de notre application. Voici un aperçu de la structure du projet :

<img width="245" alt="Capture d’écran 2023-09-25 à 15 48 13" src="https://github.com/Tidaly-IO/Tidaly-Front-End/assets/72009583/d358313b-d7f1-4665-96b9-991f55200073">

***


### La structure du projet 



- **`public/`**: Ce répertoire contient les fichiers statiques de l'application tels que le fichier HTML principal.

- **`src/`**: C'est le cœur de l'application où se trouve le code source.




  - **`assets`**: Ce répertoire contient les ressources telles que des images, des logos, des bannières ect.

     - **`images/`**: Stockez ici toutes les images utilisées dans l'application.

     - **`Tidaly/`**: Si vous avez des ressources spécifiques à Tidaly, telles que le logo de l'entreprise, elles peuvent être stockées ici.



  - **`pages/`**: Les composants de cette section sont dédiés aux différentes pages de l'application, comme la page d'accueil, la page de      profil, etc.

    - **`AccountSetup`**: Composants et styles spécifiques à la page de configuration du compte.
         - component
         - css
         - AccountSetup.tsx
    - **`component`**: Composants partager à l'entièreté des pages.
         - sideBar
         - config
    - **`homePage`**: Composants et styles spécifiques à la page d'acceuil.
         - component
         - css
         - homePage.tsx
    - **`login`** Composants et styles spécifiques à la page de connexion.
         - component
         - css
         - login.tsx
    - **`register`** Composants et styles spécifiques à la page d'inscription.
         - component
         - css
         - register.tsx
    - **`sensorDetails`** Composants et styles spécifiques à la page des details des capteurs.
         - component
         - css
         - sensorDetails.tsx
    - **`statistics`** Composants et styles spécifiques à la page de statistiques.
         - component
         - css
         - statistics.tsx
    - **`userProfil`** Composants et styles spécifiques à la page de profil.
         - component
         - css
         - userProfil.tsx
    - **`water-meterSetup`** Composants et styles spécifiques à la page de configuration du compteur d'eau.
         - component
         - css
         - water-meterSetup.tsx

  - **`App.css`**: Les styles globaux de l'application.

  - **`App.tsx`**: Le composant racine de l'application où sont définies les routes.

  - **`index.tsx`**: Le point d'entrée de l'application.


- **`package.json`**: Le fichier de configuration de Node.js qui liste toutes les dépendances et les scripts de l'application.

- **`tsconfig`**:  Le fichier de configuration de TypeScript pour spécifier les règles de compilation.

***

Cette structure permet de séparer clairement les différentes parties de l'application facilitant ainsi la gestion du code.


# Comment ajouter une nouvelle page 

Dans cette section nous verrons comment ajouter une nouvelle page au projet front-end. 

***

### 1. Créer un nouveau composant


La première étape consiste à créer un nouveau composant React pour votre page. Vous pouvez le faire en créant un dossier dans le répertoire `src/pages`. Par exemple, si vous créez une page de tableau de bord vous pourriez nommer le dossier `Dashboard`. 

À l'intérieur de ce dossier vous pourrez créer un dossier `component` ou vous mettrez les composants spécifique à la page ainsi qu'un dossier `css` ou vous stockerez les styles spécifique à la page puis votre fichier `dashboard.tsx` par exemple.


Voici un exemple avec la page de register : 

<img width="262" alt="Capture d’écran 2023-09-26 à 10 19 48" src="https://github.com/Tidaly-IO/Tidaly-Front-End/assets/72009583/8e8597f0-0690-4dc5-b5ac-1f6e93bf47d3">


Nous avons le fichier `Register.tsx`, le dossier `components` avec dedans le composant qui gère la requête spécifique à la page et le dossier `css` avec le fichier `Register.css` à l'intérieur.  




### 2. Configurer la Route

Si votre nouvelle page doit être accessible via une URL vous devez configurer la route correspondante. Pour cela vous utiliserez React Router, une bibliothèque de routage pour React. Configurez votre route dans le composant `App.tsx` pour correspondre à l'URL souhaitée et afficher votre nouveau composant.


<img width="605" alt="Capture d’écran 2023-09-26 à 10 11 48" src="https://github.com/Tidaly-IO/Tidaly-Front-End/assets/72009583/d135922e-6ddc-43f9-b887-07242a2a54b0">


***
