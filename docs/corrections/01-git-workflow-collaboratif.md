# Corrigé — Atelier 01 : Workflow collaboratif avec Git

> Corrigé de l'[énoncé de l'atelier](../labs/01-git-workflow-collaboratif.md). Chapitre 2 du programme MG7080, objectif 2.

## Ce que le stagiaire doit trouver

Le stagiaire écrit lui-même ; aider en renvoyant à l'indice suivant, jamais à la solution.

* Ex. 2, étape 3 : `git status`, `git diff`.
* Ex. 3, étape 3 : `git add <fichier>`, `git commit -m "docs(api): …"`, `git push`.

## Code attendu en fin d'atelier

La ligne de Javadoc est rédigée par chaque stagiaire : son texte varie. Exemple :

```java
    /** Version et commit en cours d'exécution : témoin de chaque déploiement. */
    @GetMapping("/api/version")
    public Version version() {
        return version;
    }
```

Deux commits sur la branche du stagiaire : `feat(api): ajouter GET /api/version`, puis `docs(api): documenter GET /api/version`.

## Réponses attendues

**Exercice 1, étape 3**

1. Une seule branche locale (`main`, celle par défaut du dépôt). Huit branches distantes : `origin/main` et sept `origin/pratique-*-depart`. `git branch -r` affiche aussi `origin/HEAD`, qui n'est pas une branche mais un pointeur vers la branche par défaut. Le nombre augmente dès que des stagiaires poussent leur branche.
2. `origin` est le nom donné par défaut au dépôt distant cloné. `origin/main` est une copie locale, en lecture seule, de l'état de `main` sur le serveur lors du dernier `fetch`, `pull` ou `clone`.
3. `git log -1 main` affiche l'auteur **Formateur Padel365** (ligne `Author:`) et le message **`feat: application Padel365 1.4.0`** (dépôt de l'usine relevé le 2 décembre 2026, commit `8c681074`). L'option `-1` limite l'affichage au dernier commit ; `main` désigne la branche. À relire si `main` a reçu de nouveaux commits.

**Exercice 1, étape 4**

1. Git a trouvé une branche distante `origin/pratique-2.1-depart` du même nom : il a créé la branche locale et l'a configurée pour **suivre** la branche distante (« branch set up to track »).
2. API : dossier **`api/`** (Java, Spring Boot ; on y voit `pom.xml` et `src/`). Frontend : dossier **`web/`** (React, servi par Nginx ; on y voit `package.json` et `src/`). La réponse se lit dans la section « Arborescence » du `README.md` ; le schéma en haut du fichier la confirme : `web (React + Nginx) → api (Spring Boot) → PostgreSQL`.

    ![Section « Arborescence » du README.md affichée avec less](img/atelier01-corr-arborescence.png)

**Exercice 2, étape 3**

1. `modified` dans la section *Changes not staged for commit* : le fichier est modifié, mais pas encore dans la zone de préparation.
2. `+` : ligne ajoutée ; `-` : ligne supprimée (ici, la ligne `TODO`).
3. Non. On ne commite que ce qui relève de la fonctionnalité, en ajoutant les fichiers un par un ou avec `git add -p`. Pour l'éviter durablement : ajouter le motif au `.gitignore` du projet, ou au fichier d'exclusion global de son poste (`core.excludesFile`) pour ce qui est propre à son éditeur.

**Exercice 2, étape 5**

1. `-u` (`--set-upstream`) associe la branche locale à la branche distante. Ensuite, `git push` et `git pull` sans argument suffisent.
2. C'est le lien direct pour créer une Merge Request depuis cette branche.

**Exercice 3, étape 3**

1. Deux commits. Non : la MR suit la **branche**, elle se met à jour à chaque push.
2. Grâce au suivi configuré par `-u` à l'exercice 2.

**Exercice 3, étape 4**

1. Des intégrations petites et fréquentes : moins de conflits, et des conflits plus petits ; un retour rapide ; pas d'« enfer de la fusion » en fin de fonctionnalité ; une branche principale toujours proche de ce qui part en production.
2. Une CI rapide et fiable sur chaque commit (tests automatisés), une revue légère et rapide, des feature flags pour livrer du code inachevé désactivé, et une branche principale toujours déployable.

## Points de vigilance

* **MR vers `main`** (erreur la plus fréquente) : l'onglet *Changes* montre alors des dizaines de fichiers. Corriger avec *Edit* → *Target branch*.
* **Création du jeton** (GitLab 18) : avatar → *Edit profile* → *Access* → *Personal access tokens* → *Generate token* → **Legacy token**. Le mot de passe du compte fonctionne aussi pour Git en HTTPS tant que la double authentification n'est pas activée (vérifié) : le jeton reste la pratique à enseigner.
* **Jeton refusé** : portée `write_repository` oubliée, ou ancien mot de passe mémorisé par le gestionnaire d'identifiants. Sous Windows : *Gestionnaire d'identifiants* → *Informations d'identification Windows* → supprimer l'entrée `git:https://gitlab.local`.
* **Fins de ligne** : le `.gitattributes` du dépôt impose LF partout. Si un `git diff` montre malgré tout le fichier entier modifié, le stagiaire a probablement enregistré en CRLF avec un éditeur qui ignore `.gitattributes` : `git add --renormalize .` corrige.
* **Démonstration du conflit** (scénario joué et vérifié) : fusionner une MR **complète** (ses 2 commits, Javadoc comprise). Les autres MR passent en conflit dans GitLab. En local, `git rebase origin/pratique-2.1-depart` écarte le premier commit, identique à celui déjà fusionné (`skipped previously applied commit`), puis s'arrête sur la ligne de Javadoc. Le conflit n'existe **que** parce que chacun a rédigé sa propre Javadoc : si tous copient la même phrase, le rebase passe sans conflit.
  * En gardant sa propre ligne : `git rebase --continue` **ouvre l'éditeur** (Vim par défaut sous Git for Windows : `Échap`, `:wq`), puis `git push --force-with-lease` ; la MR redevient fusionnable et propose de remplacer la Javadoc déjà fusionnée.
  * En gardant la ligne déjà fusionnée : le commit devient vide et Git l'écarte sans rien demander ; la MR ne contient plus rien et peut être fermée.
