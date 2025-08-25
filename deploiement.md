# Résumé coaching 6.a

```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

> [Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Nous comptions initialement utiliser un VPS et tout faire à la main. Nous sommes arrivés jusqu'à l'étape où il fallait activer du HTTPS et acheter un nom de domaine. L'API fonctionnait ainsi que le frontend mais que en HTTP  via une adresse IP statique.

Un autre problème rencontré est que le VPS que nous avions pris manquait de RAM malgré ses 4GB. Effectivement, notre projet est actuellement fait de sorte à ce que le repository soit téléchargé sur le serveur, le .env injecté dans le backend et enfin une commande `docker compose up` lance le tout en faisant un build. Or, le frontend plantait constamment à sa construction du manque de ressources.

Nous avons envisagé d'avoir recours à des services qui facilitent ce genre de déploiement, comme Render, Vercel, Fly.io. Plusieurs d'entre eux ont été testés mais il y en a beaucoup qui ont posé de sérieurs problèmes de fiabilité et qui surtout nous demandaient des informations personnelles ainsi que bancaires donc nous (par nous j'entends ici Julien Willems) avons estimé que ça devenait vraiment limite pour un projet qui dans un mois serait à la poubelle et purement à des fins académiques.

## 3. Technique de déploiement

> [Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

Une infrastructure Docker est mise en place pour le déploiement. Il y a un Dockerfile pour le frontend et backend, et à la source du projet, un docker-compose qu'il suffit d'exécuter pour lancer le projet.

## 4. Automatisation (CI/CD)

Aucun automatisation n'a été mise en place, il faut faire un git clone. Cependant, des GitHub Actions pourraient être mises en place.
