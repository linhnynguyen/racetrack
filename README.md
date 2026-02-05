# 🏎️ Race Track - Projet de Licence 1 (L1)

**Race Track** (ou Vector Race) est une simulation informatique d'un jeu de course automobile stratégique, réalisée en **mai 2024** durant ma première année de licence. Ce projet met l'accent sur la gestion de l'inertie et des vecteurs de vitesse.

## 👤 Auteures
* **Inès Benhamida**
* **Linhny Nguyen**

## 🎮 Concept du Jeu
Le but est de franchir la ligne d'arrivée le plus rapidement possible. Contrairement à un jeu de course classique :
* **Inertie** : La position future de la voiture dépend de son vecteur de vitesse actuel.
* **Stratégie** : À chaque tour, le joueur doit choisir une accélération qui modifiera sa trajectoire pour négocier les virages sans percuter les obstacles (#).

## 🛠️ Points Techniques (L1)
Ce projet de fin de première année a permis de valider les compétences suivantes :
* **Programmation Python** : Utilisation de listes, tuples et dictionnaires pour gérer l'état du jeu.
* **Algorithmique** : Développement d'un **solveur** capable de calculer la trajectoire optimale vers l'arrivée.
* **Interface Graphique** : Utilisation du module `fltk` pour créer une interface interactive (menus, sélection de circuits, rendu de la course).
* **Gestion de fichiers** : Lecture de circuits à partir de fichiers texte ou conversion de fichiers images (PNG) en matrices de jeu via la bibliothèque PIL.

## 📂 Structure du projet
* `main.py` : Script principal gérant la boucle de jeu et les événements.
* `fonctions.py` : Regroupe toute la logique de calcul (vitesse, collisions, solveur).
* `fltk.py` : Bibliothèque graphique nécessaire à l'affichage.
* `RAPPORT_ZIACH_BENHAMIDA.pdf` : Rapport détaillé expliquant la conception et les algorithmes utilisés.

## 💻 Installation et Lancement
1. Assurez-vous d'avoir Python 3 installé.
2. Lancez le jeu avec la commande :
   ```bash
   python3 main.py
