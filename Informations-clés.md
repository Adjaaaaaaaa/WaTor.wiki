

Wa-Tor est une simulation de dynamique de population inventée par A. K. Dewdney. Cette simulation se déroule sur une planète appelée Wa-Tor, qui est entièrement couverte d'eau et a la forme d'un torus (un anneau). Deux types d'entités peuplent cette planète : les requins et les poissons. Ces créatures interagissent selon des règles simples, générant des comportements complexes. Vous pouvez trouver plus d’informations sur la page wikipedia de Wa-Tor.
![image](https://github.com/user-attachments/assets/f179bc87-bd62-421a-ac34-5700cfb42bae)


Voici les **règles de la simulation** appliquées à chaque type d'entité (thon et requin) :
● Monde toroidal: La nature toroïdale de la planète Wa-Tor est essentielle pour éviter les "bords" dans la simulation. Cela signifie que les entités peuvent se déplacer librement sur la grille sans rencontrer de limites, reflétant la continuité d'un écosystème réel.
● Équilibre délicat: La dynamique entre les poissons et les requins est très sensible. Un petit changement dans les paramètres initiaux ou les règles peut entraîner des résultats très différents, allant de l'extinction des deux espèces à leur coexistence harmonieuse.
- **Chronon:** Un chronon est une unité de temps discrète dans la simulation. À chaque chronon, chaque poisson et requin sur la planète effectue une action : se déplacer, manger ou se reproduire.

- **Grille :** La simulation se déroule dans une grille bidimensionnelle, avec des cellules qui peuvent contenir soit un thon, un requin, ou être vides.
- **Évolution du temps (Chronons) :** À chaque **cycle** de simulation (un "chronon"), tous les thons et les requins agissent dans un ordre aléatoire, se déplacent, mangent ou se reproduisent. Le nombre de chronons est affiché à l'écran.
- **Victoire et extinction :** Le système continue jusqu'à ce que l'une des espèces (thon ou requin) disparaisse complètement, ou que la simulation soit manuellement arrêtée par l'utilisateur.

### Récapitulatif des actions dans un chronon :

1. **Mouvement :** Chaque thon et requin se déplace de manière aléatoire vers une case adjacente vide (parmi ses voisins directs : haut, bas, gauche, droite), mais les requins préfèrent se déplacer vers les thons s'ils en trouvent.
2. **Reproduction :** Les thons et les requins se reproduisent lorsqu'ils atteignent l'âge de reproduction.
3. **Alimentation (pour les requins uniquement) :** Les requins mangent les thons lorsqu'ils sont à côté de ceux-ci, augmentant ainsi leur énergie.
4. **Le requin a l'énergie initiale (représentée par SHARK_INITIAL_ENERGY)Chaque mouvement (ou action) fait diminuer cette énergie d'une unité, Si l'énergie d'un requin tombe à 0 avant de pouvoir manger un thon ou se reproduire, il meurt et est retiré de la simulation.

### Détails supplémentaires :

- **Les thons** n'ont pas besoin de manger et se concentrent uniquement sur la reproduction et le mouvement.
- **Les requins** dépendent de l'énergie qu'ils gagnent en mangeant des thons pour survivre. S'ils ne mangent pas, leur énergie diminue progressivement, et ils meurent si cette énergie atteint zéro.

### Conclusion :

La simulation modélise un **système écologique simple** où les interactions entre proies et prédateurs sont observées sur une grille. Les thons se déplacent et se reproduisent, tandis que les requins chassent les thons pour se nourrir, se reproduire et survivre.
**Victoire et extinction** : Le système continue jusqu'à ce que l'une des espèces (thon ou requin) disparaisse complètement, ou que la simulation soit manuellement arrêtée par l'utilisateur.