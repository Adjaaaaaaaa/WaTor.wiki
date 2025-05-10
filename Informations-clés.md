# 🌊 Simulation **Wa-Tor**

La simulation **Wa-Tor** (inspirée du modèle de simulation de la biologie des populations) représente un écosystème composé de deux types d'êtres vivants : les **thons** (ou **tuna**) et les **requins** (ou **sharks**). L'objectif de cette simulation est de suivre l'interaction entre ces deux espèces, en observant comment elles se déplacent, se reproduisent et interagissent dans un environnement toroïdal.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4aa26298-9bdf-4252-8bf6-74f4944b9cd1" alt="Wa-Tor Simulation" width="400" />
</p>

---

## 🧾 Règles de la simulation

### ⚙️ **Comportement global :**

- Monde toroïdal : la nature toroïdale de la planète Wa-Tor est essentielle pour éviter les "bords" dans la simulation. Cela signifie que les entités peuvent se déplacer librement sur la grille sans rencontrer de limites, reflétant la continuité d'un écosystème réel.
- Taille du monde : la taille de la grille (largeur et hauteur) doit être suffisante pour permettre aux populations de poissons et de requins de croître sans être trop à l'étroit. Une grille trop petite peut entraîner des extinctions rapides.
- Équilibre délicat : la dynamique entre les poissons et les requins est très sensible. Un petit changement dans les paramètres initiaux ou les règles peut entraîner des résultats très différents, allant de l'extinction des deux espèces à leur coexistence harmonieuse.

- ⏱️ **Évolution du temps (chronons)** : à chaque **cycle** de simulation (un "chronon"), tous les thons et les requins agissent dans un ordre aléatoire, se déplacent, mangent ou se reproduisent.
- ❌ **Victoire et extinction** : le système continue jusqu'à ce que l'une des espèces (thon ou requin) disparaisse complètement, ou que la simulation soit manuellement arrêtée par l'utilisateur.

---

## 🔁 Récapitulatif des actions dans un chronon

1. **Mouvement** : chaque thon et requin se déplace de manière aléatoire, mais les requins préfèrent se déplacer vers les thons s'ils en trouvent.
2. **Reproduction** : les thons et les requins se reproduisent lorsqu'ils atteignent l'âge de reproduction.
3. **Alimentation** *(pour les requins uniquement)* : les requins mangent les thons lorsqu'ils sont à côté de ceux-ci, augmentant ainsi leur énergie.

---

## 🐟 Thons

- N'ont pas besoin de manger.
- Se concentrent uniquement sur la reproduction et le mouvement.

## 🦈 Requins

- Dépendent de l'énergie gagnée en mangeant des thons pour survivre.
- Si les requins ne mangent pas, leur énergie diminue progressivement.
- Ils meurent si cette énergie atteint zéro.
- Les requins ont une énergie initiale. Si cette valeur est trop faible, ils mourront rapidement de faim. Si elle est trop élevée, ils domineront le monde.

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

La simulation modélise un **système écologique simple** où les interactions entre proies et prédateurs sont observées sur une grille. Les thons se déplacent et se reproduisent, tandis que les requins chassent les thons pour se nourrir, se reproduire et survivre.
