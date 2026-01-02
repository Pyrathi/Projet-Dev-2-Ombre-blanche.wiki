# Page principale du projet


---

## Infos

### Membres du groupe
- *Étudiant 1 — Gokalp Daniel* 
- *Étudiant 2 — Haulet Nicolas*  
- *Étudiant 3 — Lambert Théo* 
- *Étudiant 4 — Carlier Néo*

### Sujet du groupe
> *Créer un jeu de choix offrant la possibilité de jouer plusieurs fois sans avoir exactement la même aventure.*
 
---

## Validations individuelles

- *[Validation Étudiant 1 – Gokalp Daniel](./Validation_GokalpDaniel.md)*
- *[Validation Étudiant 2 – Haulet Nicolas](./Validation_HauletNicolas.md)*
- *[Validation Étudiant 3 – Lambert Théo](./Validation_LambertThéo.md)*
- *[Validation Étudiant 4 – Carlier Néo](./Validation_CarlierNéo.md)*

---

## Projet

### 1. Rédiger un cahier des charges fonctionnel

#### 1.1 Cahier des Charges

[Lien vers le cahier des charges](https://docs.google.com/document/d/1wkILt30o1xVZbnqZiWRELCHc0eakOSkcfiNRxKSpdpg/edit?usp=sharing)

#### Fournir le texte de la conversation réalisée avec le chatbot !

→ *[Échange avec le bot](https://chatgpt.com/share/690ccf81-b614-8003-bfda-f161f4cd7ec3)*  
→ *[Échange avec le bot](https://chatgpt.com/share/690ccce5-b7cc-8004-839a-3398e7847e4d)*


---

### 2. Concevoir et modéliser une solution sur base d’un cahier des charges

#### 2.1 Diagrammes de classes



→ *[Image du diagramme UML](https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/blob/main/UML/uml.png)*

Le diagramme de classes comporte une classe principale (Jeu) qui contient déjà deux mondes (romance et prehistoire) en méthode alors que les monde futuriste et médiévale se trouvent dans deux autres classes. Les classes utilisent une interface (soit en console, soit TK). Les exceptions (user defined) sont aussi présentes. Note: toutes les méthodes ne sont pas affichées par souci de clarté.

#### 2.2 EPIC / User stories

→ *[Epic / User stories](https://github.com/Pyrathi/Projet-Dev-2-Ombre-blanche/blob/main/Epic_User.txt)*

#### 2.3 Application obtenue

Le résultat final correspond aux attentes avec un jeu interactif qui fonctionne avec 4 mondes en parallèle et deux interfaces.

---

### 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques

Coding fait selon les notions vues au cours théorique

#### 3.2 IDE et Linter

Utilisation de VS Code comme IDE.

#### 3.3 MVP

Pour le Minimum Viable Product, l'interface console et un premier monde ont été développés afin de valider l'approche et d'obtenir un code qui fonctionne sur un premier monde. Ensuite, nous avons pu ajouter les autres mondes et développer l'interface graphique

#### 3.4 Interface console

Le jeu sépare la logique narrative de l’affichage en utilisant des interfaces interchangeables (console ou Tkinter) qui communiquent avec le moteur du jeu via des callbacks. La structure Python repose sur des classes séparées pour le jeu et les interfaces, avec des méthodes communes permettant de changer d’interface sans modifier la logique du jeu. Cette organisation permet d’ajouter facilement de nouvelles interfaces (par exemple web ou mobile) sans modifier la logique du jeu

L’interface console affiche le texte du jeu dans le terminal et récupère les choix du joueur via l’entrée clavier, sans éléments graphiques.
L’interface console est implémentée avec des entrées clavier (input) et des affichages texte (print), transmettant les choix du joueur au jeu via des fonctions de rappel (callbacks)

Le choix de l'interface se fait tout au début:

```bash
Choisissez le mode de jeu :
1) Terminal
2) Interface graphique (Tkinter)
>
```

#### 3.5 Cohérence

#### 3.6 Interface GUI

L’interface graphique utilise Tkinter pour afficher l’histoire dans une fenêtre immersive, gérer les entrées utilisateur et adapter dynamiquement les éléments visuels selon le monde du jeu.

Le code de l’interface graphique est implémenté en Tkinter à l’aide de widgets (canvas, entry, button, progressbar) et de callbacks reliant les actions de l’utilisateur à la logique du jeu

#### 3.7 Fichiers

Le projet consiste en 

- fichier  principal main.py avec  interfaces, classe Jeu et mondes romance et préhistoire
- fichiers  mediéval et futuristes  (mondes)
- fichier Readme.md

#### 3.8 Qualité

---

### 4. Valider le code produit

#### 4.1 Testing

Différents tests ont été réalisés, 

- tests unitaires dans chaque monde par chaque créateur
- "parcours" test à travers chaque histoire jusqu'à une fin. Dans certains mondes, possibilités de parcourir chaque noeud de l'histoire.
- tests aussi réalisés dans chaque interface.
---

### 5. Comprendre et participer à l’organisation d’un projet informatique

#### 5.1 Projet

1. *Analyse*  

Compréhension du problème, discussion avec le chatbot,  discussion entre développeurs.

Décision sur le thème du jeu, le choix des mondes

2. *Planning*  

Organisation des rôles, des mondes, interfaces. Réalisation des epic stories

3. *Design*  

Mise en place du diagramme UML en version 1.0.  Révision du diagramme en cours de route pour adapter avec les créations de nouveaux attributs, nouvelles méthodes, classes d'exceptions.

4. *Développement*  

Les interfaces (terminal puis graphique) ont d'abord été crées ainsi que la classe Jeu et ses méthodes.
La création des différents monde a pu se faire assez aisément et de manière indépendantes via les sous classes de monde

5. *Testing*  

Unit tests pour chaque monde ainsi que des tests/parcours aléatoires au travers de chacun des mondes et au travers des deux interfaces.

6. *Déploiement*  

Une fois testé le programme main a pu être utilisé en production pour le jeu

7. *Maintenance*  

Le design et le diagramme UML permettent un jeu évolutif via l'ajout de nouveau monde  et interface relativement facilement (cad nouvelle classe) 

Si  certains bugs ont été détectés, ils ont été corrigés et les tests refaits pour s'assurer qu'aucune conséquence dommageable suite au changement se produise.

8. *Évaluation*

En attente du retour client. 


---

*Dernière mise à jour : 9/11/25*

