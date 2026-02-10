# Journal de verification - TP mardi w03

## Mission A - Diagnostic

### Cas 1
- Symptome:apparition d’un scroll horizontal, contenu qui dépasse l’écran
- Hypothese:des largeurs fixes trop grandes (width: 1100px, 1140px, 1400px, 62rem) dépassent le viewport
- Test:réduire/remplacer certaines width par max-width et vérifier la disparition du scroll
- Resultat:

### Cas 2
- Symptome:la zone principale et la side-card ne s’alignent pas correctement, comportement instable
- Hypothese:.main-card et .side-card sont en display: inline, ce qui casse la logique de blocs
- Test:passer progressivement à un display plus adapté (sans flex) et observer l’alignement
- Resultat:

### Cas 3
- Symptome:le texte du label est toujours au-dessus de la valeur, même quand ce n’est pas souhaité
- Hypothese:.meta-label { display: block; } force le retour à la ligne
- Test:tester un display: inline pour vérifier l’alignement label / valeur
- Resultat:

### Cas 4
- Symptome:chaque badge est sur une ligne, visuellement lourd
- Hypothese:.badge { display: block; width: 14rem; } empêche l’alignement côte à côte
- Test:tester inline-block pour permettre l’alignement horizontal tout en gardant padding et largeur
- Resultat:

## Mission B - Stabilisation largeur/layout

### Correction 1
- Contexte:scroll horizontal visible en desktop et mobile
- Changement CSS:remplacement des width fixes par width: 100% + max-width
- Verification mobile:ok
- Verification desktop:ok

### Correction 2
- Contexte:la zone principale se comporte de manière instable


- Changement CSS:passage en display: block avec width: 100% et max-width
- Verification mobile:ok
- Verification desktop:ok

### Correction 3
- Contexte:l’image dépasse son conteneur et provoque un débordement
- Changement CSS:largeur fluide avec width: 100% et max-width: 100%
- Verification mobile:ok
- Verification desktop:ok

## Mission C - Atelier display

### Cas C1 - `none -> block`
- Selecteur:display
- Valeur initiale:none
- Valeur finale:block
- Pourquoi ce changement:une aide utilisateur doit être visible
- Verification:message d’aide affiché et lisible

### Cas C2 - `inline -> block`
- Selecteur:display
- Valeur initiale:inline
- Valeur finale:block
- Pourquoi ce changement:un contenu structurant doit être un bloc
- Verification:les cartes s’affichent correctement en colonne

### Cas C3 - `block -> inline`
- Selecteur:display
- Valeur initiale:block
- Valeur finale:inline
- Pourquoi ce changement:meilleure lisibilité des métadonnées
- Verification:label et valeur sur la même ligne

### Cas C4 - `block -> inline-block`
- Selecteur:display
- Valeur initiale:block
- Valeur finale:inline-block
- Pourquoi ce changement:inline-block permet un layout compact sans flex
- Verification:badges côte à côte, padding conservé

## Mission D - Responsive minimal (768px)

- Media query ajoutee (copie courte):@media (max-width: 768px)
- Selecteurs ajustes:.page-shell, .main-card, .side-card, .topbar, .site-footer
- Pourquoi ces choix:Ces sélecteurs concentrent les problèmes de largeur, de marges et de lisibilité sur mobile.
Les ajuster permet d’améliorer l’affichage sans impacter la structure desktop.
- Resultat mobile:OK
- Resultat desktop:OK

## Preuve avant/apres

- Type de preuve (capture ou description reproductible):Description reproductible via redimensionnement du navigateur.
- Avant:Apparition d’un scroll horizontal, image débordante, blocs trop larges sur mobile.
- Apres:Aucun scroll horizontal, image contenue, lecture fluide de haut en bas.
- Comment reproduire:
Ouvrir la page en desktop
Réduire la largeur de la fenêtre sous 768px
Observer l’absence de débordement et l’empilement des blocs

## Synthese

- Correction la plus utile:Remplacement des largeurs fixes par des largeurs fluides avec max-width.
- Regression evitee:Aucune dégradation du rendu desktop lors de l’ajout du responsive mobile.
- Point a consolider:Tester plus finement les espacements verticaux intermédiaires (tablette).
