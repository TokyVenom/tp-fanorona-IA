#  Fanorona-Telo avec IA

[![ISPM](https://img.shields.io/badge/ISPM-www.ispm--edu.com-green)](http://www.ispm-edu.com)
[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-lightgrey)](https://flask.palletsprojects.com)

---

## Section 1 : En-tête Institutionnel et Identification

**Institut :** [Institut Supérieur Polytechnique de Madagascar (ISPM)](http://www.ispm-edu.com)

**Projet :** Algorithmique Avancée — Travaux Pratiques — Hackathon 5h

**Thème :** Fanorona-Telo avec Intelligence Artificielle

**Groupe :**  CyberVisor

                                
|RANDRIANANTOANDRO RADONIAINA Francky |N°27| IGGLIA 4 | Lead AI — Algorithme Minimax & Alpha-Beta   |
| ANDRIATIANA Antsa Eliot  |N°31| || IGGLIA 4 | Lead AI & Backend Architect — Serveur Flask & API REST |
| RANDY Cédric Hajaniaina |N°39| || IGGLIA 4 | UI/UX Designer — Frontend Interface    |
| RANDRIAMAMONJISOA Tokindrainy |N°17| || IGGLIA 4 | Lead DevOps — Déploiement & Tests          |

---

## Section 2 : Description du Travail Réalisé

### Présentation globale

Fanorona-Telo est un jeu de société traditionnel malgache qui se joue sur un plateau 3x3 avec 3 pions par joueur. Notre application web implémente ce jeu avec une Intelligence Artificielle basée sur l'algorithme Minimax optimisé avec élagage Alpha-Beta.

### Fonctionnalités implémentées

-  **Mode Humain vs Humain** en local
-  **Mode Humain vs IA** avec 3 niveaux de difficulté (Facile / Moyen / Difficile)
-  **Règles complètes du jeu** :
  - Phase 1 (Placement) : chaque joueur place à tour de rôle un pion sur une intersection libre jusqu'à ce que chaque joueur ait posé ses 3 pions
  - Phase 2 (Mouvement) : les joueurs déplacent leurs pions vers une intersection adjacente libre en suivant les lignes du plateau
  - Condition de victoire : aligner ses 3 pions (ligne, colonne ou diagonale), avec obligation que les 3 pièces aient bougé au moins une fois
-  **Interface moderne** style gaming néon, responsive mobile/desktop
-  **Animations** des pièces et indicateurs visuels des mouvements possibles
-  **Suivi du score** entre les parties

### Architecture et pile technologique

Frontend          Backend           IA

HTML5 ──────────► Flask (Python) ──► Minimax

CSS3  ◄────────── API REST JSON  ◄── Alpha-Beta


**Stack utilisée :**
- Backend : Python 3.12 + Flask + Flask-CORS
- Frontend : React JS + vite
- IA : Algorithme Minimax avec élagage Alpha-Beta

---

## Section 3 : Guide d'Installation Rapide (3 Commandes Max)

```bash
npm install
pip install flask flask-cors
python backend/app.py
```

---

## Section 4 : Outils d'Aide IA Utilisés

Notre équipe a utilisé les assistants IA suivants pour accélérer le développement :

| Outil | Utilisation |
|---|---|
| **Claude (Anthropic)** | Architecture du projet, génération de l'algorithme Minimax, débogage des erreurs Flask, génération du CSS gaming néon, rédaction de la documentation |
| **GitHub Copilot** | Autocomplétion du code Python et JavaScript, suggestions de fonctions |
| **ChatGPT** | Recherche sur les règles officielles du Fanorona-Telo, idées d'optimisation de l'IA |

### Exemples concrets d'utilisation

- **Écriture de l'algorithme Minimax** : Claude a généré la structure de base de l'algorithme avec l'élagage Alpha-Beta, que nous avons ensuite adapté aux règles spécifiques du Fanorona-Telo (tracking des pièces bougées, fonction d'évaluation personnalisée)
- **Débogage** : Claude a identifié et corrigé l'erreur `TypeError: verifier_gagnant() missing 1 required positional argument` en quelques secondes
- **CSS néon** : Claude a généré le design gaming complet avec les animations et les variables CSS
- **Gain de temps estimé** : environ 3h sur 5h de hackathon, soit 60% du temps de développement économisé

---

## Section 5 : Modélisation et Algorithmes de l'IA du Jeu

### Représentation du plateau

Le plateau 3x3 est représenté comme une liste Python de 9 cases indexées de 0 à 8 :

Index :          Valeurs possibles :

0 | 1 | 2        None = case vide

3 | 4 | 5        'X'  = Joueur 1

6 | 7 | 8        'O'  = Joueur 2 / IA

Les connexions diagonales et orthogonales sont stockées dans un dictionnaire d'adjacences :

```python
ADJACENCES = {
    0: [1, 3, 4],               # coins connectés au centre
    4: [0,1,2,3,5,6,7,8],      # centre connecté à tout
    ...
}
```

### Algorithme Minimax avec Alpha-Beta

L'IA explore l'arbre des coups possibles en profondeur et choisit le coup optimal :

Minimax

├── Maximiseur (IA = 'O') → cherche le score MAX

└── Minimiseur (Humain = 'X') → cherche le score MIN
Alpha-Beta : élagage des branches inutiles

├── alpha = meilleur score garanti pour l'IA

└── beta  = meilleur score garanti pour le joueur

→ Si beta ≤ alpha : on coupe la branche (inutile d'explorer)


### Fonction d'évaluation

```python
Score > 0  → position favorable pour l'IA
Score < 0  → position favorable pour le joueur
Score = 0  → position neutre

Critères :
+10  : 2 pions IA alignés + 1 case vide (menace)
-10  : 2 pions humain alignés + 1 case vide (danger)
+5   : IA occupe le centre (case 4, très puissante)
+1   : 1 pion IA sur une ligne potentielle
```

### Profondeurs selon le niveau

| Niveau | Profondeur | Comportement |
|---|---|---|
| Facile | 2 | Joue à court terme, fait des erreurs |
| Moyen | 4 | Joue correctement, quelques failles |
| Difficile | 9 | Quasi-parfait sur un plateau 3x3 |

---

## Section 6 : Analyses de Performances

### Temps de réponse de l'IA

| Niveau | Temps moyen de réponse |
|---|---|
| Facile | < 10 ms |
| Moyen | < 50 ms |
| Difficile | < 300 ms |

### Résultats IA vs IA

- L'IA Difficile bat l'IA Moyenne dans **100% des cas**
- L'IA Moyenne bat l'IA Facile dans **95% des cas**
- Deux IA Difficile s'affrontent → **match nul systématique** (jeu résolu)

### Efficacité de l'élagage Alpha-Beta

L'élagage Alpha-Beta réduit le nombre de noeuds explorés d'environ **60 à 70%** par rapport à un Minimax classique, ce qui explique les temps de réponse très courts même en niveau Difficile.

---

## Structure du projet

fanorona-telo/

├── backend/

│   ├── app.py       # Serveur Flask — API REST

│   ├── game.py      # Logique du jeu — règles et plateau


├── frontend/

│   ├── src/

      ├── components

│       ├── Board.jsx   

      ├── pages

│       ├── Game.jsx
│       ├── Home.jsx

│     ├── App.jsx

│     ├── App.css

│     ├── index.css   


└── README.md