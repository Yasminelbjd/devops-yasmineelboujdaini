

# Projet DevOps – Yasmine El Bouzdaini

## Présentation du projet

Ce mini-projet a été réalisé dans le but d’appliquer les concepts essentiels du DevOps, en particulier la mise en place d’une chaîne d’intégration continue (CI). Il s’appuie sur un dépôt GitHub, des workflows GitHub Actions ainsi qu’un pipeline Jenkins pour automatiser les différentes étapes du cycle de vie d’une application Java simple.

L’application développée sert de support pédagogique afin de démontrer l’automatisation du build, l’exécution des tests, la production des artefacts et la notification des résultats du pipeline.

## Objectifs pédagogiques

* Comprendre les bases de l’intégration continue (CI)
* Mettre en place un dépôt Git structuré sur GitHub
* Automatiser la compilation et les tests avec GitHub Actions
* Configurer un pipeline Jenkins pour le build et l’archivage des artefacts
* Assurer la traçabilité des changements à travers les commits et les Pull Requests
* Mettre en place des notifications automatiques du pipeline via Slack

## Architecture générale

L’architecture du projet repose sur les composants suivants :

* GitHub pour la gestion du code source
* Une application Java construite avec Maven
* GitHub Actions pour l’intégration continue côté dépôt
* Jenkins pour l’orchestration du pipeline CI
* Slack pour l’envoi des notifications automatiques

## Technologies et outils utilisés

* Git et GitHub
* GitHub Actions
* Jenkins
* Java 17
* Maven
* Docker
* Slack (Incoming Webhooks)

## Structure du projet

```
Projet-DevOps-YasmineElBouzdaini
│
├── hello-devops
│   ├── pom.xml
│   └── src
│       ├── main
│       │   └── java
│       │       └── com
│       │           └── devops
│       │               └── App.java
│       └── test
│           └── java
│               └── com
│                   └── devops
│                       └── AppTest.java
│
├── .github
│   └── workflows
│       └── ci.yml
│
└── README.md
```

## Gestion du code source

Le code source est versionné avec Git et hébergé sur GitHub. Le projet est organisé autour de deux branches principales :

* **main** : contient la version stable de l’application
* **dev** : utilisée pour le développement et les nouvelles fonctionnalités

Les évolutions sont intégrées dans la branche principale via des Pull Requests, garantissant une validation du code avant chaque fusion.

## Intégration continue avec GitHub Actions

GitHub Actions permet d’automatiser le processus d’intégration continue lors des pushs et des Pull Requests.

### Fonctionnement du workflow

Le workflow défini dans le fichier `ci.yml` exécute les étapes suivantes :

* Récupération du code source
* Mise en place de l’environnement Java 17
* Compilation du projet avec Maven
* Exécution des tests unitaires
* Génération du fichier JAR

Chaque modification du code est ainsi automatiquement vérifiée et validée.

## Pipeline Jenkins

Un pipeline Jenkins a été configuré pour compléter la chaîne CI et centraliser les builds.

### Étapes du pipeline

Le pipeline Jenkins se compose des étapes suivantes :

* **Checkout** : récupération du code depuis GitHub
* **Build & Test** : compilation et exécution des tests avec Maven
* **Archive** : archivage de l’artefact généré

À l’issue de l’exécution, Jenkins produit un fichier JAR conservé comme artefact du build.

## Gestion des artefacts

L’artefact généré correspond au fichier JAR de l’application Java compilée. Celui-ci est automatiquement archivé par Jenkins et reste accessible depuis l’interface du job.

## Notifications Slack

Une intégration Slack a été mise en place afin de notifier automatiquement l’état du pipeline Jenkins. À chaque exécution, un message est envoyé dans un canal dédié indiquant le succès ou l’échec du build.

Ce mécanisme améliore la visibilité et le suivi en temps réel du pipeline.

## Résultats obtenus

* Mise en place complète d’une chaîne d’intégration continue
* Exécution automatique des builds et des tests
* Génération et archivage d’un artefact fonctionnel
* Notifications automatiques via Slack
* Traçabilité des modifications assurée par GitHub

## Améliorations possibles

Plusieurs pistes d’amélioration peuvent être envisagées :

* Ajout d’un processus de déploiement continu (CD)
* Utilisation de Docker Compose pour le déploiement
* Mise en place de tests plus avancés
* Renforcement de la sécurité de Jenkins et GitHub
* Ajout de métriques et de solutions de monitoring

## Conclusion

Ce mini-projet DevOps a permis de mettre en pratique les principes de l’intégration continue en combinant GitHub Actions et Jenkins. Il met en évidence l’importance de l’automatisation dans le développement logiciel et constitue une base solide pour des projets DevOps plus avancés.

