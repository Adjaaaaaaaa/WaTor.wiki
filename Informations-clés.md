# 🌊 Simulation **Wa-Tor**

La simulation **Wa-Tor** (inspirée du modèle de simulation de la biologie des populations) représente un écosystème composé de deux types d'êtres vivants : les **thons** (ou **tuna**) et les **requins** (ou **sharks**). L'objectif de cette simulation est de suivre l'interaction entre ces deux espèces, en observant comment elles se déplacent, se reproduisent et interagissent dans un environnement toroïdal.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4aa26298-9bdf-4252-8bf6-74f4944b9cd1" alt="Wa-Tor Simulation" width="400" />
</p>

---

## 🧾 Règles de la simulation

### ⚙️ **Comportement global :**

- Monde toroïdal : la nature toroïdale de la planète Wa-Tor est essentielle pour éviter les "bords" dans la simulation. Cela signifie que les entités peuvent se déplacer librement sur la grille sans rencontrer de limites, reflétant la continuité d'un écosystème réel.

- ⏱️ **Évolution du temps (chronons)** : à chaque **cycle** de simulation (un "chronon"), tous les thons et les requins effectuent une action : se déplacer, manger (pour les requins uniquement) ou se reproduire.


---

## 🔁 Récapitulatif des actions dans un chronon

1. **Mouvement** : chaque thon et requin se déplace de manière aléatoire vers une case adjacente (parmi ses voisins directs : haut, bas, gauche, droite). 
2. **Reproduction** : les thons et les requins se reproduisent lorsqu'ils atteignent l'âge de reproduction.
3. **Alimentation** *(pour les requins uniquement)* : les requins mangent les thons lorsqu'ils sont à côté de ceux-ci, augmentant ainsi leur énergie.

---

## 🐟 Thons

- N'ont pas besoin de manger.
- Se concentrent uniquement sur la reproduction et le mouvement.
- Préfèrent se déplacer vers une case vide.

## 🦈 Requins
- Les requins préfèrent se déplacer vers les thons s'ils en trouvent
- Ils gagnent de l'énergie en mangeant des thons.
- Les requins ont une énergie initiale. 
- Perdent de l’énergie à chaque chronon.
- Ils meurent si cette énergie atteint zéro.


---

## ⚙️ Paramètres de configuration
La dynamique entre les thons et les requins est très sensible. Un petit changement dans les paramètres initiaux ou les règles peut entraîner des résultats très différents, allant de l'extinction des deux espèces à leur coexistence harmonieuse.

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

La simulation modélise un **système écologique simple** où les interactions entre proies et prédateurs sont observées sur une grille. Les thons se déplacent et se reproduisent, tandis que les requins chassent les thons pour se nourrir, se reproduire et survivre.
