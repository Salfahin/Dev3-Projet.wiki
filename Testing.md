# Résumé coaching 8

```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)
```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

Pour chaque fonctionnalité du site, définir quelles sont les routes d'API qui seront sollicitées. Un test qui sera tout le temps effectué est le test de fonctionnement, soit déterminter si l'API retourne bien le code 200. Ensuite, comme une fonctionnalité attend toujours des résultats ayant une certaine structure ainsi que certains données, il faut assurer et vérifier que celles-ci sont retournées par l'API.

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan


l'outil de test : Jest inclus dans CRA. Commande : "pnpm react-scripts test --watchAll=fallse"


le nombre de test : 10 tests fait sur les pages basket et checkout


le code coverage : utilisation du code coverage inclus dans react via test -- --coverage. 

Commande utilisée : "pnpm test -- --coverage --watchAll=false"

<img width="697" height="361" alt="image" src="https://github.com/user-attachments/assets/8fc58429-309f-411a-bc43-0c48264a53d2" />


les tableaux input/output utilisés pour construire les tests : 


il s'agit de petits tableau de quelques valeurs utilisés pour tester les fonctionnalités (notamment panier). Ici ils doivent être forcer dans le localStorage au moment des test. On le clear en début de test et on utilise panierFake pour toutes fonctionnalités panier.

<img width="697" height="97" alt="image" src="https://github.com/user-attachments/assets/975351b1-b805-40a8-be4b-28f76d6254d4" />

ceci n'est qu'un exemple pour expliquer la logique

[Le lien vers le code des tests en question](https://github.com/Salfahin/Dev3-Projet/tree/main/Frontend/src/__tests__)

[Le lien vers le code des mocks utilisés](https://github.com/Salfahin/Dev3-Projet/tree/main/Frontend/src/__mocks__) et [ceci](https://github.com/Salfahin/Dev3-Projet/blob/main/Frontend/jest.setup.js)

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan

> [Idem]

Les tests d'API ont été réalisés par Bruno mais aussi par l'utilisation régulière du frontend. Nous devons aussi être honnête sur le fait que ChatGPT a été beaucoup sollicité pour la rédaction de ces tests unitaires étant donné la rapidité avec laquelle est écrit le code mais aussi car c'est un cas d'utilisation où une intelligence artificielle peut être justifiée.

Chaque route de l'API a été enregistrée dans Bruno (de sorte à ne pas devoir constamment tester la réponse via un navigateur) mais aussi pour assurer que les réponses API contenaient bien les données nécessaires pour la/les fonctionnalités qui l'invoqueraient.

Il est à noter que les routes ayant été principalement testés sont les requêtes GET. Dans notre projet, il y a certaines requêtes POST mais ces dernières étaient testées par essai-erreur, soit on envoyait des données à cette route et ensuite on regardait sur Supabase si elles étaient correctement enregistrées.

Dans le dossier `Backend/` sur le repository, il y a un répetoire nommé `Bruno/`. Le mieux est donc d'installer l'application, d'ajouter la collection de tests présente dans ce répertoire pour analyser ce qui a été mis en place mais les fichiers en .bru peuvent être ouverts avec un éditeur de texte classique, et les tests effectués (du moins leur code) peuvent y être consultés.

Les tests réalisés ont été là surtout pour vérifier des choses génériques (des prix de produits qui ne sont pas négatifs, par exemple) mais avant tout pour assurer que la route retournait les données dont la fonctionnalité de frontend avait besoin pour ne pas planter.

Aucune automatisation n'a été mise en place, tout a été réalisé à la main par Bruno mais aussi par utilisation régulière du frontend.

Globalement, certains tests se ressemblent beaucoup mais lorsque des filtres auraient été mis en place sur le site pour trier des produits par type, les tests auraient d'office inclus du code qui assure que les produits soumis par l'API contiennent les informations nécessaires pour bien faire fonctionner les filtres.

## 2.3 Tests end-to-end : Bilan

> [Idem] 

Aucune automatisation n'a été mise en place pour les tests e2e non plus. Toutes les vérifications ont finalement été faites en utilisant le site comme le ferait un utilisateur.

Il a été aussi demandé à certaines personnes dans notre entourage de tester le site web de leur côté et de nous faire des rapports de problèmes éventuels qu'il rencontreraient avec les fonctionnalités que nous estimions terminées (donc si un testeur rapport que les comptes utilisateurs ne fonctionnent pas, étant donné que leur implantation n'a pas été complétée, ce ne sera pas considéré comme un test valide).

# 3. Rapport de test et interprétation

# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Etudiant 1 - Julien Willems

> _[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_
> 
> _[Lien vers le code de test produit par l'étudiant]_
> 
> _[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_

(Note : Au début je ne savais pas trop bien ce qu'étaient les tests ni à quoi ils servaient. Je me doutais que c'était pour tester mais j'étais loin de me douter que c'était aussi pratique car je faisais tout "manuellement", donc pour les routes dont j'avais besoin je me contentais de regarder le JSON renvoyé et voir s'il contenait ce qu'il fallait puis s'il faisait pas planter la fonctionnalité frontend concernée.)

## 4.2 Etudiant 2 - Quentin Henrard
Les test produits pour mon us perso sont principalement des test unitaire et du code-coverage. Il s'agit de ce qui est documenté plus haut, c'est a dire les test effectués sur les pages basket et checkout. Le lien ce trouve donc plus haut. j'ai réalisé une dizaine de test sur l'ensemble des fonctions des deux pages. On utilise des mocks pour simuler les contextes réel de travail, sans quoi les test ne peuvent pas travailler. Ils sont trouvables dans les fichiers de config de jest et dans le dossier src/__mocks__ .
