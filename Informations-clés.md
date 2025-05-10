# 🌊 Simulation **Wa-Tor**

La simulation **Wa-Tor** (inspirée du modèle de simulation de la biologie des populations) représente un écosystème composé de deux types d'êtres vivants : les **thons** (ou *tuna*) et les **requins** (ou *sharks*).  
L'objectif de cette simulation est d'observer l'interaction entre ces deux espèces : comment elles se déplacent, se reproduisent et interagissent dans un environnement toroïdal.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4aa26298-9bdf-4252-8bf6-74f4944b9cd1" alt="Simulation Wa-Tor" width="400"/>
</p>

---

## 🧬 Règles de la simulation

### 🔁 **Comportement global**

- **Monde toroïdal** : la planète Wa-Tor est circulaire ; les bords de la grille sont connectés (haut/bas et gauche/droite). Cela évite les effets de bord et simule un monde continu.
- **Taille du monde** : la taille de la grille (largeur et hauteur) doit être suffisamment grande pour permettre l’évolution naturelle des populations.
- **Équilibre délicat** : un petit changement de paramètre peut provoquer l’extinction d’une espèce ou au contraire une cohabitation stable.

---

### 🕒 **Évolution du temps : les *chronons***

À chaque **cycle de simulation** (appelé *chronon*) :

1. Tous les thons et requins agissent dans un **ordre aléatoire**.
2. Chaque entité peut :
   - se déplacer,
   - se reproduire,
   - (requin uniquement) manger.

La simulation continue jusqu’à :
- l’extinction d’une espèce (thon ou requin),
- ou l’arrêt manuel par l’utilisateur.

---

## 🔁 **Cycle d’un chronon**

| Étape | Description |
|-------|-------------|
| 1. **Mouvement** | Déplacement aléatoire. Les requins priorisent les cases contenant des thons. |
| 2. **Reproduction** | Chaque entité peut se reproduire après un certain nombre de chronons. |
| 3. **Alimentation** *(requins uniquement)* | Si un requin mange un thon, il gagne de l’énergie. Sinon, son énergie diminue. |

---

## 🐟 Thons

- Se déplacent aléatoirement.
- Se reproduisent après `TUNA_REPRODUCTION_TIME` chronons.
- **Ne mangent pas**, ne meurent que de vieillesse (si vieillesse activée).

## 🦈 Requins

- Se déplacent aléatoirement, mais cherchent les thons.
- Se reproduisent après `SHARK_REPRODUCTION_TIME` chronons.
- **Doivent manger des thons** pour survivre.
- Perdent de l’énergie à chaque chronon.
- Gagnent de l’énergie en mangeant (`SHARK_ENERGY_GAIN`).
- Meurent si leur énergie tombe à zéro.

---

## ⚙️ Paramètres de configuration

| Paramètre | Description |
|----------|-------------|
| `WIDTH` | Largeur de la grille |
| `HEIGHT` | Hauteur de la grille |
| `NB_TUNA` | Nombre initial de thons |
| `NB_SHARK` | Nombre initial de requins |
| `TUNA_REPRODUCTION_TIME` | Temps de reproduction d’un thon |
| `SHARK_REPRODUCTION_TIME` | Temps de reproduction d’un requin |
| `SHARK_INITIAL_ENERGY` | Énergie de départ d’un requin |
| `SHARK_ENERGY_GAIN` | Énergie gagnée lorsqu’un requin mange un thon |

---

## ✅ Conclusion

Cette simulation modélise un **système écologique simple** basé sur les interactions entre **prédateurs (requins)** et **proies (thons)**.  
Les résultats peuvent varier fortement selon les **paramètres choisis**, illustrant la **fragilité des écosystèmes naturels**.

---
