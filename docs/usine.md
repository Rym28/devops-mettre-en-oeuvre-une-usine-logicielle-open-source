# L'usine logicielle de la session

L'usine est **partagée** par tout le groupe : un seul GitLab, un seul registre, un seul Jenkins, un seul SonarQube. Votre cluster Kubernetes, lui, est dans **votre** compte AWS Academy (Atelier 00).

## Les adresses

| Service | Adresse | Sert à |
| :--- | :--- | :--- |
| GitLab | <https://gitlab.44-217-239-104.sslip.io> | Dépôts `padel365/padel365` et `padel365/gitops`, merge requests |
| Registre d'images | `registry.44-217-239-104.sslip.io` | Images `api` et `web` de Padel365 |
| Jenkins | <https://jenkins.3-228-71-236.sslip.io> | Pipeline `padel365` (Atelier 04) |
| SonarQube | <https://sonar.3-228-71-236.sslip.io> | Analyse de qualité (Atelier 07) |

GitLab, Jenkins et SonarQube s'ouvrent dans le navigateur de votre poste ; le registre ne s'ouvre pas dans un navigateur, il sert aux commandes `docker` et à Helm.

Sur `bootstrap`, ces adresses sont déjà chargées dans des variables :

```bash
# Affiche les quatre adresses de l'usine
echo $GITLAB_URL $REGISTRE $JENKINS_URL $SONAR_URL
```

## Vos comptes

| Ce qu'il vous faut | Où le trouver |
| :--- | :--- |
| Votre identifiant | Votre prénom, en minuscules et sans accent : le même sur les trois services |
| Vos trois mots de passe (GitLab, Jenkins, SonarQube) | Remis par le formateur en message privé |
| Votre jeton d'accès GitLab | Créé par vous-même, Atelier 00, étape 4 |

Un identifiant, trois mots de passe : ils ne sont **jamais** publiés sur ce site, ni dans le dépôt de la formation.

!!! warning "Vos mots de passe restent privés"
    Ne les collez ni dans un canal commun, ni dans un fichier du dépôt, ni dans un `Jenkinsfile`. Mot de passe perdu : demandez au formateur de le réinitialiser.

## L'usine ne répond pas ?

| Symptôme | Que faire |
| :--- | :--- |
| Le navigateur ne trouve pas l'adresse, ou affiche une erreur `502` | L'usine démarre ou redémarre (environ 5 minutes) : prévenez le formateur, puis réessayez |
| `401` ou « mot de passe incorrect » | Vérifiez que vous utilisez le mot de passe **de ce service** (ils sont différents) |

La plupart des pannes viennent d'un redémarrage de l'usine ou d'un mot de passe utilisé sur le mauvais service.
