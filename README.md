---
title: "Construire un Product Backlog"
description: "Qu'est-ce qu'un product backlog ? Construisons-en un !"
show_toc: true
---

## 🎯 Objectifs

- ✅ Comprendre ce qu'est un **product backlog**
- ✅ Construire un **product backlog**

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "Introduction à la méthodologie Agile et Scrum"](https://simplonco.github.io/dev-web-introduction-a-la-methodologie-agile-et-scrum/)

## 📖 Définition

Le **Product Backlog** est une liste dynamique et ordonnée d'éléments nécessaires pour créer un produit, qu'il s'agisse d'une application logicielle, d'un service en ligne ou de tout autre projet.

Cette liste offre une vision complète du travail à accomplir et permet de gérer les priorités de manière évolutive.

Chaque élément qui la compose, également appelé **"Item"**, représente soit :

- une fonctionnalité
- une amélioration
- une tâche technique
- une correction de bug

Les descriptions associées à chaque item doivent être **courtes** et **compréhensibles** par l'ensemble de l'équipe Agile, afin de communiquer efficacement les besoins du produit et les attentes des parties prenantes.

Un de ses aspects essentiels est son caractère adaptatif. Tout au long du projet Agile, elle est régulièrement mise à jour pour refléter les évolutions des besoins, les retours des utilisateurs et les changements de priorités.

Cette flexibilité permet à l'équipe de s'ajuster rapidement en cas de nouvelles données ou d'évolutions du contexte, afin de concentrer ses efforts sur ce qui apporte le plus de valeur.

La priorisation joue un rôle crucial dans le backlog. Les éléments les plus importants, c'est-à-dire ceux qui apportent la plus grande valeur au produit, sont placés en haut de la liste. Ainsi, l'équipe Agile se focalise sur les tâches les plus critiques en priorité, optimisant ainsi son travail.

**C'est l'un des éléments essentiels de SCRUM.**
{:.alert-info}

## 📖 Comparaison avec le "cahier des charges"

Si l'on devait confronter le cahier des charges au product backlog, voici les points essentiels à retenir :

![](images/cahier-des-charges-vs-product-backlog.jpg)

## 📖 Mieux qu'un long discours

Je t'invite à regarder l'explication donnée par Xavier Koma, coach Produit & Agile, qui te présente ce qu'est le product backlog en 4 min.

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=7BZI0tMq3Qg)

## 📖 Papier ou logiciel ?

Les deux mon capitaine, tu peux soit prendre des notes pour concevoir ton Backlog soit utiliser des logiciels.

### 📰 Papier

Sur papier, tu peux utiliser des cartes ou des post-it pour représenter chaque élément.

Chaque carte ou post-it peut contenir une brève description de la fonctionnalité ou de l'exigence, ainsi que des informations supplémentaires si nécessaire.

Tu peux les organiser en fonction de leur priorité et les déplacer facilement si nécessaire.

### 💻 Logiciel

Mais il existe également des logiciels spécifiques avec de nombreuses options disponibles. Certains des outils populaires pour gérer les backlogs de produits sont Jira, Trello, Asana et Azure DevOps. Ceux-ci te permettent de créer, gérer et prioriser facilement les éléments du backlog. Tu peux également ajouter des détails supplémentaires, attribuer des tâches aux membres de l'équipe et suivre l'avancement du travail.

## 🔎 Exemple

Voici un exemple que je te recommande de ne pas regarder tout de suite si tu ne veux pas que cela te pollue l'esprit et que tu souhaites te faire ta propre idée de comment remplir un Backlog (par le biais du challenge).

<details markdown="1">
<summary>Voir l'exemple de Product Backlog</summary>

**Product Backlog - Boutique E-commerce**

1. Créer une page d'accueil attrayante avec des produits en vedette, des offres spéciales et des témoignages clients.
2. Mettre en place un système de gestion des stocks pour suivre les niveaux de produits disponibles.
3. Intégrer un panier d'achat permettant aux utilisateurs d'ajouter des produits et de passer commande.
4. Mettre en place un système de gestion des commandes pour suivre les achats des clients.
5. Ajouter une fonctionnalité d'abonnement à la newsletter pour permettre aux clients de rester informés des offres et des nouveautés.
6. Implémenter une barre de recherche permettant aux utilisateurs de trouver rapidement des produits spécifiques.
7. Optimiser le site pour une expérience mobile conviviale afin de maximiser les ventes sur les appareils mobiles.
8. Ajouter des filtres de recherche avancés pour faciliter la navigation des utilisateurs dans les catégories de produits.
9. Mettre en place une fonctionnalité de suivi des commandes pour que les utilisateurs puissent suivre l'état de leur livraison.
10. Créer une page de blog pour partager des articles pertinents sur les produits, les tendances et les conseils d'achat.

</details>

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Quel est l'objectif principal du \"Product Backlog\" ?", "options": ["Déterminer le budget du projet", "Lister les éléments à réaliser pour un produit", "Répartir les rôles de l'équipe"], "correct": 1}, {"question": "Quand est-ce que le \"product backlog\" est généralement modifié au cours du projet Scrum ?", "options": ["Avant chaque sprint", "Pendant le sprint planning", "À mesure que les besoins et les priorités évoluent"], "correct": 2}, {"question": "Qui est responsable de la gestion du \"Product Backlog\" ?", "options": ["Scrum Master", "L'équipe de développement", "Product Owner"], "correct": 2}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

## 💪 Challenge : Construction du Product Backlog

Imagine que tu travailles en tant que chef de produit (product owner) dans une entreprise de développement logiciel.

Ton équipe a été choisie pour créer une application de **gestion de tâches personnelle**.

Après avoir fait le tour de chaque service, tu as pu échanger et recueillir les besoins de Matthieu (du service compta) :

> J'aimerais pouvoir mettre chaque tâche dans des groupes afin de pouvoir les retrouver rapidement via un système de filtre.  
> Dans ce système de filtre, il faudrait que je puisse retrouver mes tâches également par des mots clés.

Puis de Magalie (du service marketing) :

> Ayant une mémoire surchargée, je dois pouvoir ajouter un rappel sur les tâches pour lesquelles je souhaite avoir une notification à l'écran, afin de me rappeler que je dois m'en occuper à telle date par exemple.

Et enfin de Sylvain (administrateur système devops) :

> J'ai toujours rêvé d'un outil de gestion de tâches avec une API, et donc par exemple qu'avec git je puisse être amené à me créer des tâches lorsque je mets "@todo" dans un commit ou que je puisse déclencher la clôture d'une tâche lorsqu'un déploiement planifié s'est terminé avec succès.  
> Également de pouvoir partager les tâches avec d'autres personnes et donc de créer des "équipes" et des groupes dans lesquels on peut donner des droits à d'autres utilisateurs de l'outil.  
> Il est absolument nécessaire que ton outil autorise de créer des sous-tâches et des tâches récurrentes.  
> Après je dirais.. tout ce qu'on attend d'un outil de gestion de tâches avec des rappels, un peu de personnalisation de l'interface, un suivi d'avancement et j'aurai sûrement tout un tas d'autres idées à l'usage.

**Ta mission est donc de construire le Product Backlog** pour ce projet en prenant soin de bien prendre en compte les user stories ci-dessus.

**Identifie au moins 10 éléments** à inclure dans le backlog, en te concentrant sur les fonctionnalités essentielles à la première version de l'application.

Assure-toi de prendre en compte la valeur pour l'utilisateur et de les ordonner par priorité.
