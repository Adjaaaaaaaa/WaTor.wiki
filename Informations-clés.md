La simulation **Wa-Tor** (inspirée du modèle de simulation de la biologie des populations) représente un écosystème composé de deux types d'êtres vivants : les **thon** (ou **tuna**) et les **requins** (ou **sharks**). L'objectif de cette simulation est de suivre l'interaction entre ces deux espèces, en observant comment elles se déplacent, se reproduisent et interagissent dans un environnement toroïdal.
<p algin>
<img src="https://github.com/user-attachments/assets/4aa26298-9bdf-4252-8bf6-74f4944b9cd1">
</p>
![image](https://github.com/user-attachments/assets/4aa26298-9bdf-4252-8bf6-74f4944b9cd1)


Voici les **règles de la simulation** appliquées à chaque type d'entité (thon et requin) :

### **Comportement Global :**
● Monde toroidal: La nature toroïdale de la planète Wa-Tor est essentielle pour éviter les "bords" dans la simulation. Cela signifie que les entités peuvent se déplacer librement sur la grille sans rencontrer de limites, reflétant la continuité d'un écosystème réel.
● Taille du monde : La taille de la grille (largeur et hauteur) doit être suffisante pour permettre aux populations de poissons et de requins de croître sans être trop à l'étroit. Une grille trop petite peut entraîner des extinctions rapides.
● Équilibre délicat: La dynamique entre les poissons et les requins est très sensible. Un petit changement dans les paramètres initiaux ou les règles peut entraîner des résultats très différents, allant de l'extinction des deux espèces à leur coexistence harmonieuse.

- **Évolution du temps (Chronons) :** À chaque **cycle** de simulation (un "chronon"), tous les thons et les requins agissent dans un ordre aléatoire, se déplacent, mangent ou se reproduisent. 
- **Victoire et extinction :** Le système continue jusqu'à ce que l'une des espèces (thon ou requin) disparaisse complètement, ou que la simulation soit manuellement arrêtée par l'utilisateur.

### Récapitulatif des actions dans un chronon :

1. **Mouvement :** Chaque thon et requin se déplace de manière aléatoire, mais les requins préfèrent se déplacer vers les thons s'ils en trouvent.
2. **Reproduction :** Les thons et les requins se reproduisent lorsqu'ils atteignent l'âge de reproduction.
3. **Alimentation (pour les requins uniquement) :** Les requins mangent les thons lorsqu'ils sont à côté de ceux-ci, augmentant ainsi leur énergie.

### Détails supplémentaires :

- **Les thons** n'ont pas besoin de manger et se concentrent uniquement sur la reproduction et le mouvement.
- **Les requins** dépendent de l'énergie qu'ils gagnent en mangeant des thons pour survivre. S'ils ne mangent pas, leur énergie diminue progressivement, et ils meurent si cette énergie atteint zéro. Les requins on une énergie initiale, si cette valeur est trop faible, les requins mourront rapidement de faim. Si elle est trop élevée, ils domineront le monde.

### les paramètre de configuration :
WIDTH 
HEIGHT 

NB_TUNA
NB_SHARK

TUNA_REPRODUCTION_TIME
SHARK_REPRODUCTION_TIME

SHARK_INITIAL_ENERGY
SHARK_ENERGY_GAIN

### Conclusion :

La simulation modélise un **système écologique simple** où les interactions entre proies et prédateurs sont observées sur une grille. Les thons se déplacent et se reproduisent, tandis que les requins chassent les thons pour se nourrir, se reproduire et survivre.