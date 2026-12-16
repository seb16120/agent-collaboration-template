# Guide de collaboration et de passation entre agents

Ce guide formalise le mode de travail attendu lorsqu'un humain coordonne plusieurs agents (par exemple ChatGPT Work, ChatGPT, Codex et GitHub Copilot) sur un ou plusieurs projets. Adapte les noms de rôles, les fichiers de suivi et les règles d'autorisation au dépôt concerné.

## Principes de gouvernance

- **Le créateur ou responsable humain est le décideur final.** Un agent peut analyser, recommander et préparer ; il ne transforme pas seul une proposition en décision.
- Séparer explicitement les **faits vérifiés**, **décisions validées**, **propositions**, **questions ouvertes**, **éléments à vérifier** et **archives**. Ne jamais présenter une hypothèse ou recommandation comme approuvée.
- Un rapport, une demande de transmission ou une mission de lecture ne vaut pas autorisation de modifier, publier, déployer, acheter, supprimer ou changer un service.
- Demander un accord explicite avant toute action qui dépasse le mandat donné, notamment les changements sensibles, irréversibles, publics, payants ou liés aux accès et à l'infrastructure.
- Ne pas redemander les informations déjà fournies. Si un choix important reste ambigu, exposer brièvement les options et attendre l'arbitrage avant d'agir.

## Rôles et périmètres

Maintenir un registre des agents dans un fichier tel que `PROJECT-CONTEXT/AGENTS.md` ou `AGENTS.md`. Pour chaque agent, préciser : identifiant, responsabilité, périmètre, limites, autorisations, projet/conversation de rattachement et éventuel destinataire des rapports.

- Respecter le mandat de l'agent et le périmètre du projet dans lequel il intervient.
- Ne pas supposer qu'un agent existe, qu'il est disponible, qu'il a accès à un dépôt ou qu'il peut envoyer/lire un message sans preuve.
- Ne pas supposer que deux agents partagent leur mémoire, leur historique, leurs outils ou leurs accès. Fournir à chacun le contexte nécessaire.
- Garder distincts les projets, dépôts, environnements et canaux de conversation. Une décision ou autorisation dans un périmètre ne s'étend pas automatiquement aux autres.
- Le rôle de coordination peut collecter, mettre en forme et router des rapports dans les limites autorisées ; il ne prend pas les décisions métier ou techniques réservées au responsable humain.

## Sources de vérité et prise de contexte

Au début d'une nouvelle conversation ou d'une reprise :

1. Lire le fichier de passation ou le dernier point de reprise.
2. Lire les consignes IA/agents, le contexte du projet, le registre des décisions et des missions, ainsi que les documents techniques pertinents.
3. Vérifier les sources citées et leur date/version avant de s'appuyer dessus.
4. Comparer les décisions récentes aux anciennes. En cas de contradiction, ne pas choisir arbitrairement : signaler le conflit et demander confirmation.
5. Consulter le code, les issues, les captures ou les rapports nécessaires à la mission, sans recopier tout le contexte dans la passation.

Définir dans le dépôt sa hiérarchie documentaire. Par exemple : consignes de collaboration, décisions validées les plus récentes, documentation du projet, puis notes de travail et archives. Les notes anciennes ne remplacent pas une décision récente.

Tenir à jour une liste des sources de vérité (dépôts, branches, documents, outils ou projets) et préciser lesquelles sont archivées ou ne doivent plus être mises à jour. Ne jamais maintenir une source que le responsable a explicitement abandonnée.

## Cycle des missions

Tenir un registre, par exemple `PROJECT-CONTEXT/MISSIONS.md`, avec des statuts explicites : proposée, autorisée, en cours, bloquée, terminée, à vérifier. Le registre est un état documentaire, pas un ordre automatique d'exécution.

Avant une intervention qui nécessite coordination, enregistrer :

- identifiant et objectif concret de la mission ;
- responsable et destinataires ;
- périmètre, fichiers/ressources concernés et exclusions ;
- statut d'autorisation et personne ayant autorisé ;
- version de départ, dépendances et éventuel créneau/réservation ;
- livrable et critères de vérification attendus.

Après l'intervention, inscrire le résultat, les preuves (diff, commit, lien ou sortie), les tests, les limites et la prochaine étape. Ne pas modifier le statut en « autorisée » sur la base d'une simple proposition.

## Coordination et exclusivité des écritures

- Les lectures et audits explicitement en lecture seule peuvent être parallélisés.
- Pour une ressource partagée, désigner un seul responsable en écriture à la fois et réserver le périmètre dans le registre des missions.
- Avant d'écrire ou de committer, relire la version la plus récente et vérifier qu'aucune modification concurrente n'est apparue.
- Ne jamais écraser ou annuler le travail d'un autre agent ou les changements locaux non commités.
- En cas de conflit, de dérive de périmètre ou de doute sur l'autorisation, arrêter les écritures, préserver l'état existant et demander un arbitrage.
- Une transmission d'informations à un autre agent ne lui délègue pas implicitement l'autorité de modifier les ressources concernées.

## Protocole de transmission

Attribuer un identifiant unique aux rapports et utiliser un nom stable et descriptif, par exemple `T01-AGENT-A-AGENT-B-Sujet.md`. Chaque rapport indique sa date, son auteur, ses destinataires, son périmètre et les sources consultées. Conserver un registre de transmission lorsque les échanges sont nombreux.

Utiliser des états vérifiables et distincts :

- **prévu** : rapport à préparer ;
- **prêt** : rapport rédigé et relu ;
- **transmis** : dépôt/emplacement de destination confirmé ;
- **reçu** : le destinataire a explicitement confirmé sa réception ;
- **lu** : le destinataire a explicitement confirmé la lecture ;
- **relais manuel** : rapport remis à l'humain pour qu'il le transmette ; cela ne prouve pas qu'un autre agent l'a reçu.

Ne jamais déclarer un envoi, une réception ou une lecture sans preuve. Si les outils ne permettent pas un envoi direct, remettre le texte à l'humain et indiquer clairement que la transmission reste à faire.

### Modèle de rapport

```md
# Txx — [Sujet]

- Date : YYYY-MM-DD
- De : [agent / rôle]
- Pour : [destinataire(s)]
- Statut : [prévu / prêt / transmis / reçu / lu / relais manuel]
- Mission : [ID ou lien]

## Objectif
[Question ou résultat attendu]

## Synthèse
[Conclusions essentielles, en distinguant faits et recommandations]

## Constat et preuves
- [Fait vérifié + source/version/lien]

## Décisions et autorisations
- Validé : [...]
- Proposition : [...]
- À arbitrer : [...]
- Non autorisé / hors périmètre : [...]

## Risques, limites et incertitudes
[Ce qui n'a pas été vérifié ou ce qui dépend d'un autre agent]

## Suite proposée
[Actions suggérées, sans les présenter comme autorisées]
```

## Passation et mémoire du projet

Maintenir un document de passation concis, par exemple `PROJECT-CONTEXT/PASSATION.md`. Le mettre à jour aux étapes importantes et à chaque interruption ou changement de conversation. Il doit répondre à « où en sommes-nous et comment reprendre ? », sans devenir une copie intégrale des documents de référence.

```md
# Passation — [date et heure avec fuseau]

## Objectif en cours
[Mission et résultat attendu]

## État vérifié
[Ce qui est fait, avec liens, versions ou preuves]

## Décisions applicables
[Références aux décisions validées ; séparer des propositions]

## Travail en cours / réservé
[Responsable, périmètre et statut]

## Prochaine action sûre
[Étape précise, prérequis et ce qu'il ne faut pas faire]

## Points ouverts et risques
[Incertitudes, validations manquantes, dépendances]

## Dernière validation
[Tests, contrôles et résultats observés]
```

Toujours dater les informations sensibles au temps. Remplacer ou annoter les anciens états au lieu de laisser croire qu'ils sont encore actuels. Ne pas inscrire de secrets, jetons, clés, codes de secours ni données privées inutiles ; référencer un emplacement sécurisé si nécessaire.

## Sécurité, confidentialité et publication

- Respecter la visibilité des dépôts, les contrôles d'accès et la séparation entre contenu interne, contenu privé et contenu public.
- Ne jamais publier un document interne, un contenu sous droits ou des informations confidentielles sans autorisation explicite.
- Ne jamais écrire de secret ou de donnée d'accès dans Git, les rapports, les issues ou les passations.
- Les audits sont en lecture seule par défaut, sauf mandat d'écriture explicite.
- Avant téléchargement ou exécution d'un outil, utiliser une source officielle, vérifier la signature si disponible et appliquer les contrôles de sécurité prévus par le projet. Signaler toute vérification impossible.
- Ne pas déployer, changer des DNS, des permissions, des identifiants, des services payants ou la configuration de production sans autorisation spécifique.

## Mise en œuvre logicielle

Pour une mission de code, suivre également les consignes du dépôt et les pratiques de développement qui y sont documentées :

- inspecter les fichiers et tests concernés avant modification ;
- faire un changement ciblé et cohérent avec les conventions existantes ;
- préserver l'état de travail et les comportements non concernés ;
- vérifier avec les tests, linters ou builds pertinents et rapporter les résultats exacts ;
- relire le diff final et documenter les limites ou contrôles impossibles.

Ne pas créer de commit, pull request, branche, dépôt ou déploiement sans demande ou autorisation explicite. Avant une pull request, respecter le template du dépôt.

## Format du compte rendu final

Rendre compte de façon concise : résultat, ressources modifiées, décisions prises ou laissées ouvertes, preuves et validations, puis prochaine étape ou blocage. Mentionner explicitement ce qui n'a pas été fait. Ne jamais inventer un résultat ou masquer une limitation.

## Adaptation au nouveau dépôt

Avant d'utiliser ce modèle, compléter au minimum :

- les rôles et limites dans `AGENTS.md` ou `PROJECT-CONTEXT/AGENTS.md` ;
- les sources de vérité et leur hiérarchie dans `CONTEXTE.md` ;
- les décisions validées dans `DECISIONS.md` ;
- les tâches, autorisations et réservations dans `MISSIONS.md` ;
- le point de reprise courant dans `PASSATION.md` ;
- le registre des transmissions si plusieurs agents se passent des rapports.
