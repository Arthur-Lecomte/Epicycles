# Ritournelle

Démo pour [arthurlecomte.fr](https://arthurlecomte.fr) : on dessine une
forme d'un seul trait, et une chaîne de cercles en rotation — des
épicycles pilotés par une transformée de Fourier discrète — la redessine
en boucle. Un curseur règle le nombre de cercles pour voir
l'approximation s'affiner ; quatre formes d'exemple (croche, étoile,
cœur, éclair) pour ceux qui ne veulent pas dessiner.

## Développer

```sh
npm ci
npm run dev       # serveur de développement
npm run build     # fichiers finaux dans dist/
npm run preview   # sert le build pour vérification
```

## Fonctionnement (bref)

- Le trait (ou la forme d'exemple) est rééchantillonné en 512 points
  réguliers le long de la boucle fermée, puis décomposé par DFT ; les
  coefficients sont triés par amplitude décroissante, le terme de
  fréquence nulle sert d'offset fixe.
- Le curseur « Cercles » (1 à 200) garde les N plus gros coefficients ;
  le tracé reconstruit est précalculé à chaque changement, l'animation
  ne fait que le parcourir.
- Toute la géométrie vit dans un espace normalisé (origine au centre,
  unité = min(largeur, hauteur)) : un redimensionnement ne recalcule
  rien, il ne change que la transformation d'affichage.

## Choix par défaut (faute d'exigence précise)

- Vitesse : un tour en 24 s à 2 s (échelle logarithmique), ≈ 7 s par
  défaut ; curseur masqué sous `prefers-reduced-motion`.
- Un trait trop court pour être une forme (< 8 points ou boîte englobante
  minuscule) est ignoré et l'animation précédente reprend.
- Au chargement, l'exemple « Croche » est affiché pour que la démo ne
  soit jamais vide.

## Rendu et repos

- La scène est animée par nature ; l'animation est coupée quand l'onglet
  est caché, quand le canvas sort de l'écran, et sous
  `prefers-reduced-motion` (la forme reconstruite est alors affichée
  complète, statique). Dans ces états de repos : zéro redessin.
- Pas de `localStorage`, pas de cookie, aucune requête externe.

## Licences des assets

Aucun asset externe : les formes d'exemple sont générées par le code,
les polices sont celles du système. Tout le contenu est fait maison.

## Règles portfolio (rappel)

- Aucune requête vers un autre domaine ; chemins relatifs
  (`base: './'` dans `vite.config.js` — ne pas retirer) ; garder le lien
  « Retour à la fiche du projet » (slug ajusté à l'intégration).

## Intégrer au portfolio

Projet terminé → ouvrir Claude Code dans le repo du portfolio et lancer
`/nouveau-projet <chemin de ce projet>`. La fiche est créée en
brouillon ; la publication reste une décision manuelle.
