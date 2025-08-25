# Résumé coaching 3

```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

> Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend

```
Backend
├── dist
│   ├── index.js
│   ├── lib
│   │   └── supabaseClient.js
│   ├── queries
│   │   └── fetchParts.js
│   └── types
│       └── part.js
├── pnpm-lock.yaml
├── src
│   ├── index.ts
│   ├── lib
│   │   └── supabaseClient.ts
│   ├── queries
│   │   ├── fetchConfigs.ts
│   │   ├── fetchLatest.ts
│   │   ├── fetchParts.ts
│   │   ├── FetchSpecs.ts
│   │   └── README.md
│   └── types
│       ├── configuration.ts
│       ├── part.ts
│       └── product.ts
└── tsconfig.json
```

## 1.2 Diagramme de classes UML

> [Diagramme de classes] 
> [Explication textuelle du diagramme de classes]

# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

> [Schémas EA / Relationnel de la DB]
> [Texte expliquant les diagrammes et justifiant les choix de conception]

La base données a actuellement cette structure-ci :

<img width="1098" height="766" alt="image" src="https://github.com/user-attachments/assets/7fa1fcd0-3d90-48d6-97c3-e8460c3bc0a8" />

### Partie "parts"

#### parts

Cette table-ci comprend toutes les pièces présentes sur le catalogue du site.

| Colonne             | Description                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `part_id`           | L'identifiant unique de la pièce                                                                                                          |
| `part_type`         | Le type de la pièce, représenté par un nombre unique. (Voir table `parts_types` pour retrouver quel nombre équivaut à quel type de pièce) |
| `part_price`        | Le prix d'achat de la pièce                                                                                                               |
| `part_manufacturer` | Le nom du fabricant de la pièce                                                                                                           |
| `part_name`         | Le nom de la pièce                                                                                                                        |

Illustration :

<img width="926" height="136" alt="image" src="https://github.com/user-attachments/assets/c2481543-2fc6-4c0d-b1c9-dea186e78970" />

#### parts_types

Cette table s'occupe d'indiquer le numéro représentant chaque type de pièce.  

| Colonne      | Description                             |
| ------------ | --------------------------------------- |
| `part_type`  | Le numéro indiquant le type d'une pièce |
| `part_label` | Le type d'une pièce en français         |

Illustration :

<img width="371" height="135" alt="image" src="https://github.com/user-attachments/assets/6d7037d3-1f31-43e8-8407-66ffb19a8ff8" />

#### parts_specifications

Cette table contient, pour chaque pièce du catalogue, toutes ses spécifications.

| Colonne                    | Description                                    |
| -------------------------- | ---------------------------------------------- |
| `part_id`                  | L'identifiant unique de la pièce concernée     |
| `part_specification`       | La spécification relative à la pièce concernée |
| `part_specification_value` | La "valeur" de la spécification de la pièce    |

Illustration :

<img width="653" height="137" alt="image" src="https://github.com/user-attachments/assets/18eef289-a51d-45da-8897-04738c0711c9" />

#### compatibilities

Cette table a pour rôle d'expliciter toutes les règles de compatibilité entre différentes pièces.

| Colonne       | Description                                                              |
| ------------- | ------------------------------------------------------------------------ |
| `rule_id`     | L'identifiant unique de la règle                                         |
| `part_type_A` | Le type de la pièce A concernée par la règle                             |
| `property_A`  | La propriété (ou spécification) de la pièce A qui est sujette à la règle |
| `value_A`     | La valeur de la propriété de la pièce A                                  |
| `part_type_B` | Le type de la pièce B concernée par la règle                             |
| `property_B`  | La propriété (ou spécification) de la pièce B qui est sujette à la règle |
| `value_B`     | La valeur de la propriété de la pièce B                                  |

Illustration :

> Rajouter une illustration une fois que la table aura au moins trois lignes de contenu

Explication :

| `rule_id` | `part_type_A`       | `property_A`        | `value_A`       | `part_type_B`                     | `property_B`        | `value_B`       |
| --------- | ------------------- | ------------------- | --------------- | --------------------------------- | ------------------- | --------------- |
| 1         | Les **carte-mères** | ayant un **socket** | de type **AM4** | sont compatibles avec les **CPU** | ayant un **socket** | de type **AM4** |

### Partie "configurations"

#### configurations

Cette table se contente de lister l'ensemble des configurations prè-faites du catalogue du site ainsi que leur nom.

> Note pour ici : On va probablement rajouter d'autres colonnes comme une colonne pour le prix ou encore l'auteur.

| Colonne       | Description                              |
| ------------- | ---------------------------------------- |
| `config_id`   | L'identifiant unique de la configuration |
| `config_name` | Le nom de la configuration               |

Illustration :

> Rajouter une illustration une fois que la table aura au moins trois lignes de contenu

#### configurations_parts

Cette table référence, pour chaque configuration, les pièces qu'elle utilise.

| Colonne          | Description                                          |
| ---------------- | ---------------------------------------------------- |
| `config_id`      | L'identifiant unique de la configuration             |
| `config_part_id` | L'identifiant unique d'une des pièce qu'elle utilise |

Illustration :

> Rajouter une illustration une fois que la table aura au moins trois lignes de contenu

### Partie "users"

> Si on compte ajouter des comptes utilisateurs, il faudra documenter ici

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

> [Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]\

```
Frontend
├── build
│   ├── asset-manifest.json
│   ├── favicon.ico
│   ├── index.html
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   ├── robots.txt
│   └── static
│       ├── css
│       │   ├── main.71a5d2d8.css
│       │   └── main.71a5d2d8.css.map
│       └── js
│           ├── main.0f1e0870.js
│           ├── main.0f1e0870.js.LICENSE.txt
│           └── main.0f1e0870.js.map
├── package.json
├── pnpm-lock.yaml
├── postcss.config.js
├── public
│   ├── favicon.ico
│   ├── index.html
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   └── robots.txt
├── README.md
├── src
│   ├── App.js
│   ├── components
│   │   ├── home_page
│   │   │   ├── HomeSections.jsx
│   │   │   ├── LatestConfigurationsGrid.jsx
│   │   │   ├── LatestPartsGrid.tsx
│   │   │   └── LatestSection.tsx
│   │   ├── Navbar.jsx
│   │   ├── parts_pages
│   │   │   └── PartGrid.jsx
│   │   ├── README.md
│   │   └── Submission_Page
│   │       ├── Configurations_Tab
│   │       │   ├── ConfigForm.jsx
│   │       │   ├── ConfigPartsForm.jsx
│   │       │   └── ConfigSubmissionForm.jsx
│   │       ├── Parts_Tab
│   │       │   ├── PartForm.jsx
│   │       │   ├── PartSpecificationsForm.jsx
│   │       │   └── PartSubmissionForm.jsx
│   │       └── SubmissionForm.jsx
│   ├── Global.css
│   ├── index.css
│   ├── index.js
│   ├── pages
│   │   ├── AboutPage.jsx
│   │   ├── basket.jsx
│   │   ├── CaseFans.jsx
│   │   ├── Cases.jsx
│   │   ├── Checkout.jsx
│   │   ├── Configurations.jsx
│   │   ├── Coolers.jsx
│   │   ├── Disks.jsx
│   │   ├── HomePage.jsx
│   │   ├── Memory.jsx
│   │   ├── Motherboard.jsx
│   │   ├── Others.jsx
│   │   ├── PowerSupplies.jsx
│   │   ├── ProcessorPage.jsx
│   │   ├── ProfilePage.jsx
│   │   ├── Submission.jsx
│   │   └── VideoCards.jsx
│   └── types
│       ├── Configurations.jsx
│       ├── Parts.jsx
│       └── README.md
└── tailwind.config.js
```

## 3.2 Apparence

> [Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

La page d'accueil :
<img width="1867" height="1088" alt="image" src="https://github.com/user-attachments/assets/e3290faa-ddd7-4d66-8283-0fcdf5b87c0c" />

Une page parmi d'autres pour achat de composants :
<img width="1867" height="1088" alt="image" src="https://github.com/user-attachments/assets/8fd17e7e-17aa-418f-92ff-7a072cdba22c" />

La page du panier d'achat :
<img width="1867" height="1088" alt="image" src="https://github.com/user-attachments/assets/0d2320f4-fea2-475b-9d11-acd311c4f25c" />

La page pour soumettre des produits sur le site :
<img width="1867" height="1088" alt="image" src="https://github.com/user-attachments/assets/e368781d-4718-4600-8b67-b8e77b2165a9" />
