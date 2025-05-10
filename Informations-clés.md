La simulation **Wa-Tor** (ou **World of Water**, inspirée du modèle de simulation de la biologie des populations) représente un écosystème composé de deux types d'êtres vivants : les **thon** (ou **tuna**) et les **requins** (ou **sharks**). L'objectif de cette simulation est de suivre l'interaction entre ces deux espèces, en observant comment elles se déplacent, se reproduisent et interagissent dans un environnement toroïdal.
![image](https://github.com/user-attachments/assets/4aa26298-9bdf-4252-8bf6-74f4944b9cd1)


Voici les **règles de la simulation** appliquées à chaque type d'entité (thon et requin) :

### 1. **Le Thon (Tuna) :**

Les thons sont des **herbivores** ou des **proies** dans cette simulation. Ils ont plusieurs caractéristiques :

- **Mouvement :**
    - Un thon se déplace de manière aléatoire vers une case adjacente vide (parmi ses voisins directs : haut, bas, gauche, droite).
- **Reproduction :**
    - Les thons se reproduisent lorsque leur "temps de reproduction" est écoulé (le nombre de pas de temps avant la reproduction). Ce temps est défini par la constante `TUNA_REPRODUCTION_TIME` (ici, 8 cycles de simulation).
    - Lorsqu'un thon atteint cet âge, il se reproduit en **créant un nouvel individu** à sa position initiale.
    - Après la reproduction, l'âge du thon est remis à zéro, et il continue sa vie normalement.
- **Alimentation :**
    - Les thons ne mangent pas dans cette simulation. Leur seul but est de se déplacer et se reproduire.

### 2. **Le Requin (Shark) :**

Les requins sont des **prédateurs** dans cette simulation. Ils ont des comportements plus complexes que les thons :

- **Mouvement :**
    - Un requin se déplace également vers une case adjacente vide (comme le thon) si aucune proie n'est à proximité.
    - Le mouvement est donc aléatoire, mais un requin préfère se déplacer vers une case contenant un thon si une telle case est disponible.
- **Alimentation :**
    - Les requins sont carnivores et se nourrissent des thons. Lorsqu'un requin se trouve à côté d'un thon (dans un des 4 voisins directs), il le **mange**. Cela signifie que le thon est supprimé de la grille et que l'énergie du requin est augmentée (par la constante `SHARK_ENERGY_GAIN`, ici 7).
    - Si un requin n'a pas de thon à manger, il se déplace vers une case vide à côté de lui.
- **Reproduction :**
    - Comme les thons, les requins se reproduisent également une fois qu'ils ont atteint leur âge de reproduction (défini par `SHARK_REPRODUCTION_TIME`, ici 12 cycles de simulation).
    - Après avoir mangé et s'être déplacé, si le requin a survécu et a atteint l'âge de reproduction, il se **reproduit**, créant un nouvel individu à sa position.
    - Le requin nouvellement créé a de l'énergie initiale (représentée par `SHARK_INITIAL_ENERGY`), et l'énergie du requin reproducteur est remise à son niveau initial.
- **Énergie et Mort :**
    - Un requin commence avec un certain niveau d'énergie (défini par `SHARK_INITIAL_ENERGY`).
    - Chaque mouvement (ou action) fait diminuer cette énergie d'une unité (réduction de 1).
    - Si l'énergie d'un requin tombe à **0** avant de pouvoir manger un thon ou se reproduire, il meurt et est retiré de la simulation.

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