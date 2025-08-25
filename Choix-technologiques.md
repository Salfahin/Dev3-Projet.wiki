# Résumé coaching 2c

```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**Supabase**

Utilisé comme base de données. Initialement, nous avions l'intention de l'utiliser aussi pour faire tout ce qui est API etc. Son approche tout-en-un nous avait intéressée pour nous simplifier la tâche, or nous avons finalement fini par faire nos routes avec ExpressJS, donc Supabase ne sert alors que comme base de données.

Il s'avère que l'utilisation de Supabase, même en tant que base de données, n'était pas le meilleur choix car le client Supabase utilisé dans le backend par ExpressJS utilise une sorte de SQL "Javascriptisé" un peu limitant dans certains cas. Il aurait été plus facile d'utiliser un service dont le client accepte des requêtes SQL "crues".

**ExpressJS**

ExpressJS est utilisé pour définir nos routes d'API. Nous utilisions initialement Next.JS or nous nous sommes rendus compte que ce framework n'était pas le plus adapté pour répondre aux exigences du projet car il se passait d'une API. ExpressJS nous a été recommandé par un tiers travaillant activement sur des projets web et il s'avère que cela répond parfaitement à notre besoin, tout en étant relativement simple à utiliser.

# 2. Frontend

**React**

Nous avons déjà quelques notions dans React mais il s'avère que la possiblité d'utiliser des composants que l'on peut importer où l'on veut s'avère particulièrement pratique sur notre projet, où beaucoup d'éléments de l'UI se répètent.

Initialement, Next.JS fut utilisé mais sa façon de fonctionner ne convenait pas car c'est un framework qui génère la plupart des éléments côté serveur plutôt que côté client.
