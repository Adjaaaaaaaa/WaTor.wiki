

La simulation **Wa-Tor** (ou **World of Water**, inspirée du modèle de simulation de la biologie des populations) représente un écosystème composé de deux types d'êtres vivants : les **thon** (ou **tuna**) et les **requins** (ou **sharks**). L'objectif de cette simulation est de suivre l'interaction entre ces deux espèces, en observant comment elles se déplacent, se reproduisent et interagissent dans un environnement clos.

Voici les **règles de la simulation** appliquées à chaque type d'entité (thon et requin) :



### 3. **Comportement Global :**

- **Grille :** La simulation se déroule dans une grille bidimensionnelle (30x30 dans le code), avec des cellules qui peuvent contenir soit un thon, un requin, ou être vides.
- **Évolution du temps (Chronons) :** À chaque **cycle** de simulation (un "chronon"), tous les thons et les requins agissent dans un ordre aléatoire, se déplacent, mangent ou se reproduisent. Le nombre de chronons est affiché à l'écran.
- **Victoire et extinction :** Le système continue jusqu'à ce que l'une des espèces (thon ou requin) disparaisse complètement, ou que la simulation soit manuellement arrêtée par l'utilisateur.

### Récapitulatif des actions dans un chronon :

1. **Mouvement :** Chaque thon et requin se déplace de manière aléatoire, mais les requins préfèrent se déplacer vers les thons s'ils en trouvent.
2. **Reproduction :** Les thons et les requins se reproduisent lorsqu'ils atteignent l'âge de reproduction.
3. **Alimentation (pour les requins uniquement) :** Les requins mangent les thons lorsqu'ils sont à côté de ceux-ci, augmentant ainsi leur énergie.

### Détails supplémentaires :

- **Les thons** n'ont pas besoin de manger et se concentrent uniquement sur la reproduction et le mouvement.
- **Les requins** dépendent de l'énergie qu'ils gagnent en mangeant des thons pour survivre. S'ils ne mangent pas, leur énergie diminue progressivement, et ils meurent si cette énergie atteint zéro.

### Conclusion :

La simulation modélise un **système écologique simple** où les interactions entre proies et prédateurs sont observées sur une grille. Les thons se déplacent et se reproduisent, tandis que les requins chassent les thons pour se nourrir, se reproduire et survivre.