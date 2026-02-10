# Missions - TP mardi (niveau 1 guide)

## Regles

- Modifier uniquement `styles.css`.
- Ne pas modifier `index.html`.
- Pas de `flex`.
- Une seule media query: `@media (max-width: 768px)`.
- Une regle a la fois, puis verification immediate.

## Mission A - Diagnostic (30 min)

Objectif: comprendre avant d'agir.

1. Ouvrir la page en desktop, puis en mobile.
2. Noter au moins 4 symptomes visuels.
3. Associer une hypothese CSS a chaque symptome.
4. Ecrire les tests prevus dans `journal-template.md`.

Verification mission A:
- 4 lignes completes `symptome -> hypothese -> test`.

## Mission B - Stabiliser les largeurs (35 min)

Objectif: supprimer les debordements sans casser le desktop.

Corrections minimales attendues:
1. page globale lisible sans scroll horizontal mobile,
2. bloc principal stable en largeur variable,
3. image contenue dans son parent,
4. side card exploitable en desktop.

Verification mission B:
- plus de debordement horizontal mobile,
- rendu desktop stable.

## Mission C - Atelier display obligatoire (40 min)

Objectif: manipuler les 4 valeurs imposees.

### C1 - `none -> block`
- Rendre visible un bloc d'aide utile.

### C2 - `inline -> block`
- Corriger un bloc de contenu qui ne respecte pas l'empilement attendu.

### C3 - `block -> inline`
- Corriger un label qui force un retour ligne non voulu.

### C4 - `block -> inline-block`
- Aligner des badges cote a cote en gardant leur padding/largeur.

Verification mission C:
- les 4 transformations sont visibles et justifiees dans le journal.

## Mission D - Responsive minimal (35 min)

Objectif: ajouter un override mobile court et propre.

1. Ajouter une seule media query `@media (max-width: 768px)`.
2. Cibler les zones prioritaires: conteneur, colonnes, paddings.
3. Conserver la lisibilite desktop.

Verification mission D:
- mobile lisible,
- desktop non degrade,
- une seule media query.

## Mission E - Finalisation (20 min)

1. Completer `journal-template.md`.
2. Noter une preuve avant/apres.
3. Remplir `../grille-auto-correction.md`.
