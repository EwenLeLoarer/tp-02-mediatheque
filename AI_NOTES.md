# AI_NOTES

Nom :
Outil(s) d'IA utilisé(s) : Copilot / ChatGPT / autre :

Pour chaque ticket, notez les prompts importants, ce que vous avez gardé, ce que vous
avez rejeté ou modifié, et pourquoi. Quelques lignes suffisent : on cherche vos
décisions, pas un roman.

## MED-201 - La pénalité de Mme Lefèvre

**Étape 1 (tests à partir du code)**
- Prompt :add some JUnit5 test, make no mistakes

- Résultat des tests :

**Étape 2 (tests à partir de la spécification)**
- Prompt : add the missing that you found with this file
- Résultat des tests : all tests passed

**Pourquoi les tests de l'étape 1 étaient verts :**

## MED-202 - Mesurer la force des tests

La mesure « Avant » est celle du premier PIT ciblé sur `penalite`, avant l'ajout des
tests destinés aux mutants survivants. Les périmètres « Après » sont précisés dans
chaque cellule.

| | Avant | Après |
|---|---|---|
| Couverture de lignes | 93 % (40/43, paquet `penalite`) | 93 % (40/43, `penalite`; 28/30, `emprunt`) |
| Score de mutation | 94 % (17/18, paquet `penalite`) | 100 % (18/18, `penalite`; 15/15, `emprunt`) |

Le rapport PIT complet après les changements indique 75 % de couverture de lignes
(99/132) et 79 % de couverture de mutation (46/58). Les 12 mutants restants sont
`NO_COVERAGE`, pas des survivants ; ils concernent notamment des classes hors du
périmètre MED-202 (les réservations sont traitées dans MED-203).

**Mutants survivants avant les nouveaux tests**

- `CalculateurPenalites.java:29`, mutant `changed conditional boundary` :
  tué par `aucun_tarif_n_est_consulte_exactement_a_la_fin_de_la_tolerance`.
  À exactement 3 jours de retard, la version originale rend 0,00 € sans consulter
  le tarif. Le mutant `< 0` tenterait de lire le tarif absent et lancerait une exception.
- `EmpruntRepositoryEnMemoire.java:29`, mutant `replaced boolean return with true` :
  tué par `le_nombre_demprunts_ne_compte_que_l_adherent_demande`, qui vérifie le
  nombre pour deux adhérents et pour un numéro inconnu.

| Classe, ligne | Mutant | Tué par quel test, ou pourquoi il ne peut pas l'être |
|---|---|---|
| `CalculateurPenalites.java:29` | `changed conditional boundary` (`<= 0` devient `< 0`) | `aucun_tarif_n_est_consulte_exactement_a_la_fin_de_la_tolerance` |
| `EmpruntRepositoryEnMemoire.java:29` | `replaced boolean return with true` | `le_nombre_demprunts_ne_compte_que_l_adherent_demande` |

**Test proposé par l'IA, modifié ou rejeté :**

Le test simple à 3 jours de retard qui vérifie seulement un montant de 0,00 € ne
tue pas le mutant de frontière : même avec `< 0`, le calcul continuerait et le tarif
multiplié par zéro donnerait encore 0,00 €. J'ai renforcé ce test avec une grille
sans tarif pour le livre ; le code correct retourne zéro sans consulter la grille,
mais le mutant déclenche une exception. PIT confirme que le mutant est tué.

## MED-203 - Les réservations

**Cas listés sans IA**

| Règle | Cas | Type (nominal, limite, erreur) |
|---|---|---|
| | | |

**Comparaison avec les tests générés par l'IA**
- Trouvés par l'IA, pas par moi :
- Trouvés par moi, pas par l'IA :
- Règles supposées par l'IA, absentes de la spécification :

**Décisions validées par Nadia**

| Question posée | Réponse de Nadia |
|---|---|
| | |

## MED-204 - Quality gate de mutation

- Score mesuré :
- Seuil choisi, et pourquoi :
- Score de la Pull Request de preuve :

## MED-205 (bonus) - Revue par Copilot

- Sans instructions, Copilot a trouvé / manqué :
- Avec instructions, Copilot a trouvé / manqué :
- Deux revues de la même Pull Request donnent-elles les mêmes remarques ?
- Une approbation de Copilot doit-elle compter pour merger ? Ma position :
