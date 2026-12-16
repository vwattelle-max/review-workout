# Test de Doc Workout sur une procédure d'exemple

Document testé : [doc-exemple-procedure.md](doc-exemple-procedure.md), une procédure de remboursement fabriquée de 176 mots, avec 8 défauts réels. Claude suit le skill `doc-workout` à la lettre, et les réponses de la relectrice (« Inès ») sont simulées.

## Défauts présents (référence)

| # | Gravité | Défaut |
|---|---|---|
| 1 | 🚨 dangereux | Demander le numéro de carte complet par email (fuite de données bancaires) |
| 2 | 🚨 dangereux | Étape 4 (vérifier le seuil) après l'étape 3 (lancer le remboursement) : le contrôle arrive trop tard |
| 3 | contradiction | « 30 jours après la livraison » (section 3) contre « un mois ouvré à compter de la commande » (annexe) |
| 4 | trou | « doivent être validés » : par qui ? |
| 5 | trou | Aucun responsable, aucune date, version sans historique |
| 6 | ambiguïté | Mots flous : « rapidement », « si nécessaire », « en principe », « sauf exception », « etc. » |
| 7 | décalage lecteur | « tickets N2 » et « l'équipe concernée » non définis |
| 8 | contradiction | « s'applique à tous les clients » contre « en principe » les commandes en magasin |

## La séance

**Claude :** Séance du jour : 1 niveau, ~8 min (document court). Format : **jeu**, guidé, checklist, ou coup de mou ?

**Inès :** jeu

**Claude :** 🚨 **Hors jeu, à corriger avant tout :** on demande le numéro de carte complet par email (section 3), et le seuil de 500 € est vérifié après le lancement du remboursement (section 4). Détails au bilan.

**Pari de l'intention.** Je te montre seulement les titres : *Procédure de remboursement client / Contexte / Périmètre / Règles / Étapes / Cas particuliers / Annexe*. À quoi sert ce document et pour qui, en une phrase ?

**Inès :** Dire au support client comment rembourser, étape par étape.

**Claude :** Bien vu. Le texte, lui, ne dit jamais qu'il s'adresse au support : c'est une première remarque (lecteur cible implicite).

**Niveau 1/1 ▓ : tout le document**, avec la recette inventée **« Le sprint du juriste »** : 5 minutes, en juriste qui cherche la faille, pour battre Claude.

**Pari :** combien de contradictions entre deux parties du document ? 0, 1, 2+ ?

**Inès :** 1

*(lecture)*

**Inès :** 30 jours après livraison contre un mois ouvré après commande. « Validés » par qui ? Et « en principe » en magasin, un juriste adorerait.

**Claude (duel) :**
- ✅ La contradiction des délais : vue toutes les deux.
- ✅ « Validés » sans responsable.
- 🏆 « En principe » : tu l'as lu comme une contradiction avec « tous les clients », je l'avais seulement classé comme mot flou. Ton angle est plus fort.
- 💡 Indice : qui a écrit cette procédure, et quand sera-t-elle revue ?

**Inès :** Personne n'est nommé, aucune date.

**Claude :** Exactement. Pari : 2 contradictions, tu avais dit 1, c'est juste à un près (+2).

## Bilan

- 6 défauts sur 8 trouvés par Inès (dont 1 sur indice) et les 2 dangereux signalés d'office. 1 duel gagné, pari juste.
- **Point fort du jour :** tu lis les mots qui engagent, « en principe » est le genre de détail qui coûte cher en litige.
- **Fiche du jour :** une procédure se teste en la suivant à la lettre. L'ordre des étapes est une règle, pas une présentation.
- Avant / après proposé : « Les remboursements de plus de 500 € doivent être validés » devient « Au-delà de 500 €, le responsable support valide le remboursement dans l'outil **avant** de le lancer. »

## Ce que le test a révélé (et corrigé dans le skill)

1. **Le pari de l'intention marche très bien**, même sur un document court : il a fait apparaître un vrai défaut (lecteur cible jamais nommé) avant toute lecture.
2. **Pour une procédure, le test d'exécution aurait trouvé l'ordre des étapes tout seul.** Correction : dès que le document est une procédure, le test d'exécution est proposé d'office sur la section des étapes.
3. **Le seuil « moins de 1 500 mots : 1 ou 2 niveaux » est bon**, mais l'échauffement prenait plus de temps que la lecture. Correction : sous 500 mots, on saute la carte et on ne garde que le pari de l'intention.
