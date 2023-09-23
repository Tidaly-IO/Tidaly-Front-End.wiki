# Introduction

Bienvenue dans la documentation du front-end de notre projet Tidaly !

Cette ressource a pour objectif de vous guider dans le développement, la compréhension et la maintenance de la partie front-end de notre application.

Que vous soyez un développeur ou un membre de notre équipe, cette documentation est conçue pour vous aider à travailler efficacement sur le front-end de notre projet.


# Prérequis

Avant de plonger dans le développement du front-end de notre application, il est essentiel de s'assurer que votre environnement de développement est correctement configuré et que vous disposez des outils nécessaires.

Cette section met en lumière les éléments essentiels que vous devez avoir en place pour travailler efficacement sur le front-end de notre projet.

***

### 1. Pour commencer, assurez-vous d'avoir installé Node.js sur votre système.

Node.js est un environnement d'exécution JavaScript qui nous permet de construire notre application front-end. Vous pouvez vérifier la présence de Node.js en ouvrant votre terminal et en tapant node -v.

Si Node.js n'est pas installé, vous pouvez le télécharger depuis le site officiel de Node.js (https://nodejs.org/).


### 2. Notre projet front-end repose sur plusieurs dépendances externes pour son bon fonctionnement.

Parmi les principales, nous utilisons React pour la création d'interfaces utilisateur interactives, Bootstrap un framework CSS pour la création d'interfaces utilisateur réactives et esthétiques, Axios pour les requêtes HTTP, et bien d'autres. Vous pouvez consulter la liste complète des dépendances et leurs versions dans le fichier package.json à la racine de notre projet.


### 3. Outils de développement recommandés.

Bien que le choix de l'éditeur de code soit personnel, nous recommandons l'utilisation de Visual Studio Code (VS Code) pour le développement sur notre projet. VS Code offre de nombreuses extensions et fonctionnalités qui simplifient le développement front-end. Vous pouvez télécharger VS Code gratuitement depuis le site officiel (https://code.visualstudio.com/).

***

Une fois avoir ces prérequis, vous serez prêt à passer à la configuration de l'environnement de développement et à la mise en place de notre front-end.

Pour des instructions détaillées, veuillez vous référer à la section "Installation et Configuration" de cette documentation.


# Installation et Configuration

Pour commencer à travailler sur le front-end de notre projet, suivez ces étapes pour l'installation et la configuration de l'environnement de développement.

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




