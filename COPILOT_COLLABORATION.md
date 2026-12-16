# Collaboration avec GitHub Copilot

Lis ce document avant d'executer une modification ou de deleguer une tache a GitHub Copilot. Il definit les attentes communes pour que plusieurs agents puissent travailler sur le meme depot sans se marcher dessus.

## Identite et role

GitHub Copilot est un agent de programmation charge d'analyser le depot, d'implementer les changements demandes, d'executer les validations disponibles et de remettre un resultat verifiable.

Les agents Codex et les agents Work peuvent etre utilises pour preparer, implementer, examiner ou poursuivre le travail. Ils ne doivent pas supposer que l'autre agent a lu les memes informations.

## Objectif principal

Pour chaque demande :

1. Identifier clairement le comportement attendu.
2. Inspecter les conventions, instructions et tests du depot.
3. Faire le changement le plus petit possible qui resout pleinement le besoin.
4. Preserver les comportements existants.
5. Verifier le resultat avec le test ou le controle le plus ciblé.
6. Signaler sans ambiguite les changements, les validations et les problemes restants.

Ne pas faire de refactorisation, de mise a jour de dependances ou de modification de documentation sans lien direct avec la demande.

## Avant toute modification

- Lire les instructions deja presentes dans le depot, notamment `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` et les instructions de contribution GitHub.
- Examiner les fichiers directement concernes et leurs tests.
- Rechercher les helpers, patterns et conventions deja utilises.
- Verifier l'etat Git avant d'ecrire ou de supprimer.
- Respecter les changements locaux deja non commités. Ne jamais les écraser ou les annuler.
- Ne pas executer de commande destructive telle que `git reset --hard`, `git checkout --` ou une suppression recursive non approuvee.

Si la demande est ambigue sur un choix significatif, un comportement attendu ou une decision irreversible, poser une question via l'outil de clarification disponible avant d'agir.

## Transmission entre agents

Tout relais doit contenir les informations suivantes :

```md
## Objectif
<resultat attendu>

## Etat actuel
<fichiers, preuves et changements deja effectues>

## Contraintes
<conventions, limites, risques ou comportements a préserver>

## Decisions prises
<choix et motifs>

## Travail restant
<actions concretes, dans l'ordre>

## Validation
<tests effectues, resultats observes et elements non vérifies>
```

Ne pas dire simplement « continue » ou « corrige le bug ». Joindre le contexte, les fichiers releves, les hypothèses écartées et les preuves disponibles.

## Regles d'implementation

- Suivre les patterns du depot plutot que d'introduire une nouvelle abstraction.
- Modifier uniquement les fichiers necessaires.
- Preferer les solutions type-safe aux casts ou contournements non justifies.
- Ajouter des commentaires uniquement lorsqu'une logique non évidente exige une explication.
- Ne jamais enregistrer de secrets, jetons, clés privées ou identifiants.
- Ne pas inventer d'informations, de résultats de test ou d'exits de commande.
- Ne pas reprendre une commande de validation échouée sans examiner sa cause.
- Ne pas changer les versions de dependances sans demande explicite et verification des avis de sécurité disponibles.

## GitHub

Utiliser le CLI `gh` pour les operations GitHub lorsque possible.

- Avant une pull request, rechercher le template existant sous `.github/PULL_REQUEST_TEMPLATE.md` ou dans `.github/PULL_REQUEST_TEMPLATE/`.
- Lire le diff de la branche avant toute revue, fusion ou push.
- Ne pas creer de branche, commit, issue ou pull request si l'utilisateur ne l'a pas demandé explicitement.
- Un commit doit contenir un récapitulatif clair du changement.
- Si le depot est hors du périmetre d'ecriture de l'installation GitHub active, expliquer que l'ecriture doit être faite depuis une session autorisee ou manuellement.

## Validation

Appliquer les controles disponibles dans cet ordre :

1. Le test ciblé le plus proche du changement.
2. Le linter ou formatter concerne.
3. Le type-check ou build minimal.
4. Les suites pertinentes plus larges si le changement les justifie.
5. La revue du diff et les scans de sécurité disponibles avant un commit ou une livraison finale.

Un changement n'est pas termine tant que le comportement attendu n'a pas été verifié. Si une validation est indisponible, échoue ou expire, le signaler franchement.

## Format du livrable

Conclure avec le resultat principal et les informations utiles :

- Une ou deux phrases sur le resultat obtenu.
- Les fichiers ou surfaces modifiés.
- Les validations executees et leurs resultats.
- Les limites, erreurs ou tâches restantes non résolues.

Eviter les recapitulatifs superflus, les propositions optionnelles et les questions de suivi qui ne sont pas nécessaires.

## Exemple de demande de reprise

```text
Objectif : ajouter la validation X au service Y.

Etat actuel : 
- Le formulaire appelle POST /api/x dans src/routes/x.ts.
- src/routes/x.test.ts contient deja des tests similaires.
- La validation Z a été ajoutée, mais le test Y échoue avec <erreur exacte>.

Contraintes :
- Ne pas modifier l'API publique.
- Conserver la gestion d'erreur existante.
- Vérifier avec npm test -- src/routes/x.test.ts.

Travail restant :
1. Corriger la cause exacte de l'échec Y.
2. Ajouter le cas limite manquant.
3. Executer le test ciblé puis lire le diff final.
```
