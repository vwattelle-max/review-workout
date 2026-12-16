# Review Workout

Deux skills Claude qui transforment la relecture d'une PR (`review-workout`) ou d'un document (`doc-workout`) en séance d'entraînement : Claude prépare, rythme et challenge, l'humain relit et décide.

## Comment ça marche

Une séance de ~20 minutes, comme un programme de fitness :

1. **Échauffement** : carte des fichiers triés par risque (🟥 🟧 🟩).
2. **Niveaux** : la PR découpée en blocs de 300 lignes maximum, du plus risqué au plus calme.
3. Pour chaque niveau : un **pari** avant de lire, la lecture, puis un **duel** avec les remarques de Claude.
4. **Bilan** : point fort du jour, micro-leçon tirée de la PR, remarques prêtes à copier.

Pour ne pas lasser : Claude **invente de nouvelles approches** à partir de recettes (contrainte + angle + récompense, ex. « 7 minutes chrono, en attaquant »), garde l'historique pour ne pas se répéter, et l'équipe peut conserver ses approches favorites dans `.review-workout/approches.md`.

Aussi : formats sans jeu (guidé, explique-moi, checklist), **mode coup de mou**, commande **« relance »**, saisons à thème, suivi de progression personnel.

## Exemples de demandes

- « Relis cette PR en mode jeu »
- « Séance de relecture sur ce diff, format guidé »
- « Coup de mou, aide-moi à relire cette PR »
- « Relis ce document en mode jeu » (spec, procédure, ADR, compte rendu)
- « Surprends-moi » ou « relance » pour une approche inédite

## Installation

```bash
claude plugin marketplace add vwattelle-max/review-workout
claude plugin install review-workout@review-workout-marketplace
```

Sans marketplace : copier les dossiers `plugin/skills/review-workout/` et `plugin/skills/doc-workout/` dans `~/.claude/skills/`.

## Principes

- Claude ne modifie jamais le code relu et ne cache jamais un vrai problème au-delà du niveau en cours.
- Les points servent au relecteur seul : pas de classement, pas d'évaluation.
- « mode normal » rend une revue classique à tout moment.

## Licence

MIT, voir [LICENSE](LICENSE).
