# Test de Review Workout sur la PR d'exemple

PR testée : [pr-exemple-paiement.diff](pr-exemple-paiement.diff), une PR de paiement fabriquée de 107 lignes, avec 9 défauts réels cachés dedans. Claude suit le skill à la lettre. Les réponses du relecteur (« Alex ») sont simulées, avec un niveau moyen.

## Défauts présents dans la PR (référence)

| # | Gravité | Défaut |
|---|---|---|
| 1 | 🚨 bloquant sécu | Webhook `/webhooks/bank` sans vérification de signature : n'importe qui peut marquer une commande payée |
| 2 | 🚨 bloquant sécu | Le token de carte est écrit en clair dans les logs |
| 3 | bloquant | Montants en `FLOAT` (SQL et calcul TS) : erreurs d'arrondi |
| 4 | important | Webhook non idempotent : facture envoyée deux fois si la banque renvoie l'événement |
| 5 | important | Remboursement : montant non validé (négatif, supérieur au payé), pas de contrôle d'accès |
| 6 | important | `pay` ne vérifie pas que la commande est déjà payée ni qu'elle appartient à l'utilisateur |
| 7 | important | Migration : `UPDATE orders` sur toute la table, verrou long en prod |
| 8 | mineur | `findBy` peut renvoyer null dans le webhook (crash) |
| 9 | mineur | Un seul test, aucun cas d'échec |

## La séance, telle que le skill la produit

**Claude :** Séance du jour : 2 niveaux, ~15 min. Format : **jeu** (défaut), guidé, checklist, ou coup de mou ? (À tout moment : « relance », « surprends-moi », « mode normal ».)

**Alex :** jeu

**Claude :** 🚨 **Hors jeu, à corriger avant tout :** le webhook bancaire n'est pas authentifié, et le token de carte part dans les logs. Je te détaillerai les deux à la fin, le reste se joue.

Échauffement, la carte :
```
🟥 src/payment/PaymentService.ts   43 l.   montants, webhook, remboursement
🟧 migrations/0042_payments.sql    14 l.   modifie une table existante
🟧 src/api/PaymentController.ts    23 l.   entrées utilisateur
🟩 tests/payment.spec.ts            7 l.
```

**Niveau 1/2 ▓░ : PaymentService + migration**

**Claude (pari) :** Avant de lire : combien de problèmes sérieux parierais-tu trouver ici, en plus des deux que j'ai signalés ? 0, 1, 2, 3+ ?

**Alex :** 2

*(lecture)*

**Alex :** Le FLOAT pour les montants. Et le webhook, si la banque renvoie deux fois l'événement, on envoie deux factures.

**Claude (duel) :**
- ✅ FLOAT : vu tous les deux. Préfère des centimes entiers (`amount_cents INTEGER`).
- 🏆 Idempotence du webhook : tu m'as battu sur la formulation, je l'avais notée comme « statut non vérifié », ton angle « double facture » est plus parlant pour l'auteur.
- 💡 Indice : regarde la ligne `UPDATE orders SET paid = true…` de la migration. Que se passe-t-il sur une table de 2 millions de lignes en prod ?

**Alex :** Ah, verrou sur toute la table pendant la mise à jour.

**Claude :** Exactement. Pari : tu as dit 2, il y en avait 3 sérieux (+2, à un près). J'ai sûrement raté des choses. Une dernière idée ?

**Niveau 2/2 ▓▓ : contrôleur + tests** *(recette inventée : « Le sprint de l'attaquant », 5 minutes chrono, en attaquant, pour battre Claude)*

**Alex :** Je peux rembourser un montant négatif, ou plus que ce que j'ai payé. Et payer la commande de quelqu'un d'autre.

**Claude :** ✅ ✅ Les deux vus. 🏆 Tu as ajouté le cas « plus que le payé » que je n'avais pas. 💡 Dernier indice : dans le webhook, que se passe-t-il si `bank_ref` est inconnu ?

## Bilan affiché

- 6 défauts sur 9 trouvés par Alex (+2 sur indice), 2 duels gagnés, pari juste.
- **Point fort du jour :** tu penses en attaquant, le remboursement supérieur au payé était le meilleur point de la séance.
- **Fiche du jour :** un montant d'argent ne se stocke jamais en float. Centimes entiers, ou type décimal.
- Liste complète des 9 remarques, prête à copier dans la PR.

## Ce que le test a révélé (et corrigé dans le skill)

1. **Conflit entre « ne rien cacher » et le jeu.** Deux failles de sécurité auraient gâché le duel ou été retardées. Correction : elles sont annoncées d'office dès l'échauffement sous un bandeau 🚨, le jeu continue sur le reste.
2. **Taille fixe inadaptée.** « 3 niveaux, ~20 min » n'a pas de sens pour 107 lignes. Correction : le nombre de niveaux et la durée dépendent de la taille (moins de 150 lignes : 1 ou 2 niveaux).
3. **Pari « juste » mal défini.** Correction : un pari sur un nombre est juste à un près de la liste finale de Claude.
4. **Ce qui a bien marché :** l'indice rejoué (Alex a trouvé le verrou SQL lui-même), et la recette inventée au niveau 2 qui a relancé l'attention sur une partie peu excitante.
