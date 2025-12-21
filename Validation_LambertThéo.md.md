# Validation individuelle

---

## Nom de l’étudiant
*Lambert Théo*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

- Contribution directe au point 10 du cahier des charges, ainsi que la relecture et la correction du document afin d’ajouter les détails éventuels manquants et d' assurer la cohérence et la clarté du cahier des charges pour l’ensemble du projet

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/96c12f087bc42782394d7622bc1bdca9251fe1e3

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/71b7b285a7c1e262741d11969f35e4bd643c5c57

- Participation à l’élaboration du diagramme ainsi qu’à la rédaction et à l’organisation des Epic User Stories (monde futuriste, voir lien), en contribuant à structurer les fonctionnalités et à clarifier les interactions pour une meilleure compréhension du projet.

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
* V1 (monde futuriste) https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/ac467136ae2cb0dbed95846354b7cae1506ad770
  et correction d'erreurs

---> Avancement Monde Futuriste + Création du fichier perso https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/a6c22ef29b301afb055c5c9f9da2f811962002e5

---> Avancement Monde futuriste https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/72aa986e92a14ac8f2b21a52020f05c5e5208e15

1) création de la classe MondeFuturiste : 2ieme lien fichier Monde Perso,  futuriste.py   line 8
2) Instanciation :  2ieme lien fichier Monde Perso,  main.py  line 242

### 4. Séance 2 — @property

1er non fonctionnel(pas encore utilisé) https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/d21d8d989e628eac4508e9dade418270d2531c43 

2eme fonctionnel (utilisé) https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/f8f8bb1a6e26e48b210a96c83af40e065a315d1e

- Dans le jeu, le joueur possède une clé de décryptage, représentée par un attribut privé _cledecrypt.
Un getter permet de la lire, et un setter permet de la modifier de manière sécurisée au cours du jeu, avec vérification de la validité de la valeur (0 ou 1).

     - 1er lien:  getter via property lines 100-104 suivi du setter lines 105-110  (non fonctionnel)
     - 2eme lien  setter  : correction line 98

### 5. Séance 2 — Containers


https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/72aa986e92a14ac8f2b21a52020f05c5e5208e15 

- Création d’une liste permettant de stocker l’historique de progression du joueur, en enregistrant les différentes étapes ou scènes qu’il a traversées dans l’histoire.

   - création liste vide :  futuriste.py line 26


### 6. Séance 2 — Exception

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/d21d8d989e628eac4508e9dade418270d2531c43

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/72aa986e92a14ac8f2b21a52020f05c5e5208e15 (Nouvelle exception)

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/3073c67ff63ea53315500b27fe1c0e1f82359a7c  (ajout raise)

- Ajout d’une exception pour la clé de décryptage, qui ne peut prendre que les valeurs 0 ou 1. Une ErreurCle est levée si une autre valeur est fournie.
    - Définition:: 1er lien : lines  26-28 
    - Lancer: 1er lien  : line 110 
    - Attraper:  3ieme lien  : line 357-361  (dans le deuxieme lien, j'attrape aussi une exception déja definie  ValueError)


### 7. Séance 2 — Avancé

Lambda, Générateur & Décorateur https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/72aa986e92a14ac8f2b21a52020f05c5e5208e15 (3/3)

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/7c6a9552ea6bfb75e6378905319711af84312050  (mise à jour décorateur pour interface graphique)

A) lambda

- Création d’une méthode (sous forme de lambda) qui ajoute l’étape de jeu en cours dans la liste historique du joueur :
     -  futuriste.py  line 30  (utilisée à chaque étape)

B) Décorateurs

- objectif: Affichage adaptatif : Permet que le texte narratif s’affiche progressivement, caractère par caractère, pour donner l’impression que le maître du jeu tape le texte, rendant l’expérience plus immersive et interactive.
     -  futuriste.py : line 35 - 61

C) générateur

- Objectif : Lorsqu’un joueur atteint l’étape 2D, un générateur est utilisé pour fournir et afficher les choix possibles pour l’étape suivante, permettant de parcourir ces options de manière séquentielle et efficace (re définition dynamique)
     -  futuriste.py : line 87-88 , application line 396

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

Spécifications & Tests unitaires pour monde futuriste

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/3073c67ff63ea53315500b27fe1c0e1f82359a7c

https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/commit/2ca5b210fb754e791976db61525c4dfab513af9a

1) Spécification de la méthode fut0  et de la méthode choixfut0

- fut 0  : lien 1   lines 106-124

- choixfut0 : line 1 lines 148-167


2) Test

   2.1) Jeux de test

 Fonction : `ajouter_historique(x)`

| N° | PRE  | Entrée | Action | Résultat attendu |
|----|---------------|--------|--------|------------------|
| 1  | Historique vide | `"1A"` | Appel de `ajouter_historique("1A")` | Historique = `["1A"]`, taille = 1 |

---

 Fonction : `fut2a()`

| N° | PRE | Entrée | Action | Résultat attendu |
|----|---------------|--------|--------|------------------|
| 2  | Historique vide | Aucune | Appel de `fut2a()` | `"2A"` ajouté à l’historique |

   2.2) implémentation  =>  lien 2 fichier test_futuriste.py


## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

- Participation active aux discussions de groupe sur le thème : élaboration du cahier des charges, échanges sur le chatbot et réalisation d'une partie des diagrammes.

- Initialisation et développement du wiki du projet.

- Conception et implémentation complète du monde futuriste :

   - rédaction de l’histoire

   - planification des étapes sur papier

   - implémentation des scènes

    - hiérarchisation des étapes de l’étape 0 aux étapes finales

- Contribution à la création du mindmap pour la partie futuriste du projet.

---

### 10. Séance 3 — Git

- 11 Commits

- Chaque commit est généralement nommé en fonction de son contenu, afin de faciliter le suivi des modifications et la compréhension de l’historique du projet

---

## Bonus

- Mind Map partie Futuriste https://gitmind.com/app/docs/fbqcy8wg
- Choix aléatoire : implémentation d’un choix qui apparaît de manière aléatoire pour varier le déroulement du jeu (import random).
- Décorateur – Affichage lent : implémentation de l’affichage progressif du texte narratif, caractère par caractère, donnant l’impression que le maître du jeu tape au clavier. Cette approche rend la narration plus immersive et interactive. Bien que le concept reste simple, le code combine gestion de l’affichage en mode console et graphique, ainsi que synchronisation du texte avec l’interface, ce qui en fait une fonctionnalité d’une complexité intermédiaire (réalisé avec aide IA générative).



---

*Dernière mise à jour : [date]*
