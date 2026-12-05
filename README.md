# 🎮 Casse-site — Le Musée de l’Humanité (2006–2045)

### Un jeu de casse-briques où les éléments d’un site web deviennent des briques à détruire !

---

## 🌍 Présentation du projet

**Casse-site** est un jeu de type *Breakout / casse-briques* dans lequel les briques traditionnelles sont remplacées par les éléments d'un véritable site web : textes, mots, boutons, menus, cartes et images.

Le joueur explore le **Musée de l’Humanité**, un musée interactif composé de 40 salles retraçant les événements marquants de 2006 à 2045.

Chaque salle représente une année et propose un contenu historique ou prospectif. Les événements postérieurs à 2026 sont imaginés.

L'objectif est simple : détruire tous les éléments de chaque salle à l'aide d'une balle et d'une raquette pour progresser jusqu'à la dernière année.

## ✨ Fonctionnalités principales

- **40 salles jouables :** une progression de 2006 à 2045.
- **Musée interactif :** chaque salle présente une année, un événement principal et des informations complémentaires.
- **Gameplay casse-briques :** les éléments du site web servent de briques.
- **Difficulté progressive :** la balle devient plus rapide au fil des salles et des blocs détruits.
- **Blocs résistants :** certaines cartes d'information et grandes images nécessitent deux impacts.
- **Système de score :** des points sont attribués selon les blocs détruits.
- **Système de vies :** le joueur commence avec trois vies et peut en gagner au cours de la partie.
- **Bonus et objets spéciaux :** différents objets apparaissent pendant le jeu.
- **Effets sonores et musique :** une ambiance sonore évolutive accompagne la progression.
- **Menu de pause :** reprendre, recommencer une salle, choisir une salle ou gérer le son.
- **Sélection des salles :** possibilité de choisir une salle de départ.
- **Interface responsive :** prise en charge des ordinateurs, tablettes et smartphones.
- **Commandes tactiles :** déplacement de la raquette avec le doigt.

## 🏛️ Le Musée de l’Humanité

Le jeu contient 40 salles réparties en quatre périodes :

| Salles | Période | Difficulté |
|---|---|---|
| 1 à 10 | 2006–2015 | 🟢 Tranquille |
| 11 à 20 | 2016–2025 | 🟡 Soutenue |
| 21 à 30 | 2026–2035 | 🟠 Rapide |
| 31 à 40 | 2036–2045 | 🔴 Très rapide |

Chaque salle présente :
- Une année et un titre thématique.
- Un événement principal.
- Deux cartes d'information complémentaires.
- Une illustration représentative.

## 🕹️ Règles et gameplay

### Objectif

Détruire toutes les briques visibles dans une salle pour accéder à la suivante, tout en évitant de perdre toutes ses vies.

### Difficulté progressive

- La vitesse initiale de la balle augmente à chaque nouvelle salle.
- La balle accélère légèrement après chaque bloc détruit, jusqu'à une vitesse maximale.
- La musique devient progressivement plus rapide et intense.
- Certaines briques nécessitent deux impacts avant d'être détruites.

### ❤️ Système de vies et de score

- 3 vies au début de la partie.
- Perdre une balle coûte une vie.
- Une vie supplémentaire est accordée toutes les 10 salles.
- Le maximum est de 5 vies.
- Bloc simple : 10 points.
- Bloc à deux impacts : 5 points au premier impact, puis 50 points à sa destruction.

### ⚡ Bonus disponibles

Certains blocs peuvent libérer des objets à récupérer avec la raquette.

| Bonus | Effet |
|---|---|
| 🔵 Double balle | Double le nombre de balles (maximum 8) |
| 🩷 Raquette allongée | Augmente la taille de la raquette pendant 12 secondes |
| 💣 Bombe rouge | Retire une vie |
| ❤️ Cœur | Ajoute une vie (maximum 5) |

## 🎮 Commandes

| Action | Commande |
|---|---|
| Déplacer la raquette | Souris, doigt ou flèches ← → |
| Lancer la balle | Clic, toucher ou Espace |
| Mettre en pause | Échap ou P |
| Choisir une salle | S |
| Activer / désactiver le son | M |

Le jeu propose également des boutons directement accessibles à l'écran.

## 🛠️ Technologies utilisées

- **HTML5** — Structure et organisation du jeu.
- **CSS3** — Interface, animations, mises en page et effets visuels.
- **JavaScript Vanilla** — Mécaniques de jeu, collisions, score, vies et interactions.
- **HTML5 Canvas** — Rendu graphique et animations de fond.
- **Web Audio API** — Gestion de l'ambiance sonore et de la musique.

Aucun framework JavaScript ni moteur de jeu externe n'est nécessaire.

## 🚀 Installation et lancement

### 1. Cloner le dépôt

```bash
git clone https://github.com/VOTRE-UTILISATEUR/VOTRE-REPO.git
```

### 2. Accéder au projet

```bash
cd VOTRE-REPO
```

### 3. Lancer le jeu

Ouvrir le fichier HTML principal dans un navigateur moderne.

Il est également possible d'utiliser l'extension **Live Server** de Visual Studio Code.

### 4. Jouer

Cliquer sur **Jouer**, choisir une salle de départ si nécessaire et commencer l'exploration du musée !

## 📁 Structure du projet

```text
Casse-site/
│
├── casse-site-final.html
└── README.md
```

Le jeu est autonome : sa structure HTML, ses styles CSS et sa logique JavaScript sont regroupés dans un seul fichier HTML.

## 🎯 Concept original

Casse-site transforme un site web en terrain de jeu.

Les textes deviennent des briques, les images deviennent des obstacles et les cartes d'information font partie du gameplay. Le joueur découvre ainsi l'histoire de l'humanité tout en relevant un défi d'adresse et de rapidité.

---

**Casse-site — 40 salles, 40 années, une seule mission : tout casser pour découvrir l'histoire !**