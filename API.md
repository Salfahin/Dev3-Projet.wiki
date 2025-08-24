# Résumé coaching 5.a

```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement
```

Un outil d'[intelligence artificielle](chatgpt.com) a été utilisé dans la rédaction de cette page. Il donné la structure globale de celle-ci et effectué des exemples de requête mais le reste a bien été fait mail.

## 1. Choix de conception pour l'API

## 2. Documentation de l'API

### a. Page d’accueil

**Ressource : Derniers ajouts**

Permet de récupérer les cinq derniers éléments ajoutés en base de données (configurations ou pièces selon la catégorie).

<u>Endpoint</u> : `GET /api/latest/:route`

<u>Paramètres</u> :

- `:route` → une des valeurs suivantes :
  
  - `configurations` (dernières configurations)
  
  - `processors`, `coolers`, `motherboards`, `memory`, `disks`, `video-cards`, `cases`, `case-fans`, `power-supplies`, `others`

<u>Exemple de requête :</u>

```
GET /api/latest/processors
```

<u>Exemple de réponse :</u>

```json
[
  {
    "id": 101,
    "type": 0,
    "name": "Ryzen 7 5800X",
    "manufacturer": "AMD",
    "price": 299.99,
    "specifications": {
      "cores": "8",
      "threads": "16",
      "frequency": "3.8 GHz"
    }
  }
]
```

### b. Configurations

**Ressource : Configurations complètes**

Permet de récupérer la liste de toutes les configurations disponibles.

<u>Endpoint :</u> `GET /api/configurations`

<u>Paramètres</u> : *(aucun)*

<u>Exemple de requête :</u>

```
GET /api/configurations
```

<u>Exemple de réponse :</u>

```json
[
  {
    "config_id": 1,
    "config_name": "Gaming PC 2025",
    "config_author": "Alice"
  }
]
```

---

### c. Pièces détachées

**Ressource : Liste des pièces par catégorie**

Permet de récupérer les pièces d’une catégorie donnée.

<u>Endpoint :</u> `GET /api/parts/:route`

<u>Paramètres :</u>

- `:route` → `processors`, `cpu_coolers`, `motherboards`, `memory`, `disks`, `video_cards`, `cases`, `case_fans`, `power_supplies`, `others`

<u>Exemple de requête :</u>

```
GET /api/parts/memory
```

<u>Exemple de réponse :</u>

```json
[
  {
    "id": 301,
    "type": 5,
    "name": "Corsair Vengeance 16GB",
    "manufacturer": "Corsair",
    "price": 79.99,
    "specifications": {
      "speed": "3200 MHz",
      "type": "DDR4"
    }
  }
]
```

**Ressource : Spécifications d’une pièce**

Permet de récupérer les spécifications détaillées d’une pièce via son nom.

<u>Endpoint :</u> `GET /api/specs/:partName`

<u>Paramètres :</u>

- `:partName` → nom exact de la pièce (encodé dans l’URL)

<u>Exemple de requête :</u>

```
GET /api/specs/Ryzen%207%205800X
```

<u>Exemple de réponse :</u>

```json
{
  "partName": "Ryzen 7 5800X",
  "specifications": {
    "cores": "8",
    "threads": "16",
    "frequency": "3.8 GHz"
  }
}
```

### d. Formulaires d’ajout

**Ressource : Ajouter une pièce**

Ajoute une nouvelle pièce dans la base.

<u>Endpoint :</u> `POST /api/add-part`

<u>Corps de la requête :</u>

```json
{
  "part_name": "RTX 4070",
  "part_manufacturer": "NVIDIA",
  "part_price": 649.99,
  "part_type": 2
}
```

<u>Exemple de réponse :</u>

```json
{
  "message": "Part added successfully",
  "part": {
    "part_id": 501,
    "part_name": "RTX 4070",
    "part_manufacturer": "NVIDIA",
    "part_price": 649.99,
    "part_type": 2
  }
}
```

**Ressource : Ajouter des spécifications à une pièce**

Associe une ou plusieurs spécifications à une pièce.

<u>Endpoint :</u> `POST /api/add-specifications`

<u>Corps de la requête :</u>

```json
{
  "part_id": 501,
  "specifications": [
    { "specification": "VRAM", "value": "12 GB" },
    { "specification": "Boost Clock", "value": "2.5 GHz" }
  ]
}
```

<u>Exemple de réponse :</u>

```json
{
  "success": true,
  "data": [
    {
      "part_id": 501,
      "part_specification": "VRAM",
      "part_specification_value": "12 GB"
    }
  ]
}
```

**Ressource : Ajouter une configuration**

Ajoute une configuration de PC.

<u>Endpoint :</u> `POST /api/add-config`

<u>Corps de la requête :</u>

```json
{
  "config_name": "Workstation 2025",
  "config_author": "Bob"
}
```

<u>Exemple de réponse :</u>

```json
{
  "message": "Configuration added successfully",
  "config": {
    "config_id": 42,
    "config_name": "Workstation 2025",
    "config_author": "Bob"
  }
}
```

**Ressource : Ajouter des pièces à une configuration**

Associe une liste de pièces à une configuration existante.

<u>Endpoint :</u> `POST /api/add-configparts`

<u>Corps de la requête :</u>

```json
{
  "config_id": 42,
  "parts": [
    { "value": 101 }, 
    { "value": 301 }
  ]
}
```

<u>Exemple de réponse :</u>

```json
{
  "success": true,
  "insertedParts": [
    { "config_id": 42, "config_part_id": 101 },
    { "config_id": 42, "config_part_id": 301 }
  ]
}
```

---

## e. Types de pièces

**Ressource : Liste des types de pièces**

Permet de récupérer les catégories/types de pièces.

<u>Endpoint :</u> `GET /api/part-types`

<u>Exemple de réponse :</u>

```json
[
  { "part_type": 0, "part_label": "CPU" },
  { "part_type": 1, "part_label": "CPU_cooler" },
  { "part_type": 2, "part_label": "GPU" }
]
```

**Ressource : Pièces par type (label)**

Permet de récupérer les pièces par libellé de type (ex. "CPU", "Memory").

<u>Endpoint :</u> `GET /api/parts-by-type/:type`

<u>Paramètres :</u>

- `:type` → libellé du type de pièce (ex. `"CPU"`)

<u>Exemple de requête :</u>

```
GET /api/parts-by-type/CPU
```

<u>Exemple de réponse :</u>

```json
{
  "partType": "CPU",
  "parts": [
    {
      "part_id": 101,
      "part_name": "Ryzen 5 5600X",
      "part_manufacturer": "AMD",
      "part_price": 229.99,
      "part_type": 0
    }
  ]
}
```

## 3. Outils utilisés pour développer et tester l'API

Pour tester l'API, l'application [Bruno](https://www.usebruno.com/) a été utilisée.