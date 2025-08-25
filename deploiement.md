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

Un serveur VPS a été loué afin d'héberger notre site web chez le fournisseur DigitalOcean. OVHcloud ou encore HETZNER avaient été envisagés, or ce premier était en rupture de stock tandis que le second était très invasif en terme de demande de soumission d'informations personnelles et bancaires.

Le service ne dispose malheureusement pas encore de nom de domaine ou de connexion chiffrée par manque d'expertise.

Les spécifications du serveur sont les suivantes :

```text
❯ fastfetch
        _,met$$$$$gg.          main@debian-s-1vcpu-512mb-10gb-ams3-01
     ,g$$$$$$$$$$$$$$$P.       --------------------------------------
   ,g$$P""       """Y$$.".     OS: Debian GNU/Linux 12 (bookworm) x86_64
  ,$$P'              `$$$.     Host: Droplet (20171212)
',$$P       ,ggs.     `$$b:    Kernel: Linux 6.1.0-26-amd64
`d$$'     ,$P"'   .    $$$     Uptime: 6 hours, 49 mins
 $$P      d$'     ,    $$P     Packages: 462 (dpkg)
 $$:      $$.   -    ,d$$'     Shell: bash 5.2.15
 $$;      Y$b._   _,d$P'       Display (QEMU Monitor): 1024x768 @ 75 Hz in 13"
 Y$$.    `.`"Y$$$$P"'          Terminal: /dev/pts/0
 `$$b      "-.__               CPU: DO-Regular @ 2.49 GHz
  `Y$$b                        GPU: RedHat Virtio 1.0 GPU
   `Y$$.                       Memory: 398.67 MiB / 960.70 MiB (41%)
     `$$b.                     Swap: 62.51 MiB / 3.00 GiB (2%)
       `Y$$b.                  Disk (/): 8.06 GiB / 9.68 GiB (83%) - ext4
         `"Y$b._               Local IP (eth0): 188.166.38.93/18
             `""""             Locale: C.UTF-8
```

**Backend**

L'API est disponible à l'adresse IP suivante : [http://188.166.38.93:3001/](http://188.166.38.93:3001).

**Frontend**

Le frontend est quant à lui disponible à l'adresse : [http://188.166.38.93:8080/](http://188.166.38.93:8080).

## 3. Technique de déploiement

> [Schéma + explication de la méthodologie de déploiement du code sur le serveur. Quand le code est-il déployé/mis à jour? Quelles sont les étapes? Les outils utilisés? Avez-vous mis de l'automatisation en place? ]

Une infrastructure Docker est mise en place pour le déploiement. Il y a un Dockerfile pour le frontend et backend, et à la source du projet, un docker-compose qu'il suffit d'exécuter pour lancer le projet.

Le serveur puise en fait ses fichiers avec un git pull sur le repository et déssert la branche main. Petite note pour le frontend : Un répertoire build/ s'y trouve et est simplement désservi par le serveur plutôt que d'être construit par lui-même. En effet, nous avions tenté de faire en sorte que le serveur construise de A à Z le backend ainsi que le frontend, or son manque de ressources ne nous a pas permi de le faire.

## 4. Automatisation (CI/CD)

Aucune automatisation n'a été mise en place, il faut faire un git clone. Cependant, des GitHub Actions pourraient être mises en place.