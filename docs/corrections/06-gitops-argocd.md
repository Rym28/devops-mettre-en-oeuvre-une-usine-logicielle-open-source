# Corrigé — Atelier 06 : GitOps avec Argo CD

> Corrigé de l'[énoncé de l'atelier](../labs/06-gitops-argocd.md). Chapitre 7 du programme MG7080, objectif 6.

## Réponses

1. Dans `envs/<prenom>/values.yaml`, sur la branche **`main`** du dépôt `padel365/gitops`, sur GitLab.
2. **Argo CD** : c'est lui qui lit le dépôt (avec les identifiants donnés par `argocd repo add`) ; personne ne pousse vers le cluster.
3. **Non** : l'Application était `OutOfSync` / `Missing`, et aucun objet n'existait encore dans `padel365-dev`.
   *Comment Argo CD voit l'écart :* il lit régulièrement le dépôt Git (toutes les 3 minutes par défaut, ou tout de suite si on clique sur **Refresh**). Il calcule les objets que le chart et `envs/<prenom>/values.yaml` décrivent (l'état **voulu**), puis interroge l'API Kubernetes pour savoir ce qui existe réellement dans le namespace (l'état **réel**). Il compare les deux, objet par objet. Ici, les 7 objets décrits dans Git sont absents du cluster : chacun est `Missing`, et l'Application est `OutOfSync`.
   *Pourquoi il ne fait rien :* la synchronisation est manuelle au départ. Argo CD constate l'écart et l'affiche, mais il n'applique rien tant qu'on ne lance pas `argocd app sync` (ou **Sync** dans l'interface). C'est l'option `--sync-policy automated`, activée plus loin, qui le fera corriger seul.
4. **Ni l'un ni l'autre** : c'est Argo CD qui a appliqué le chart, à partir de Git. Le stagiaire n'a écrit que dans Git.
5. **Deux** : Argo CD les a remises, d'après Git (`replicas: 2`), grâce à `--self-heal`. Compter jusqu'à une minute.
6. Sa modification sera **annulée** en quelques secondes. Il doit passer par un **commit** dans `envs/<prenom>/values.yaml` (relu, tracé), ou suspendre volontairement l'automatisation.

## Points de vigilance

* Les variables `PRENOM`, `NOEUD` et `JETON` disparaissent avec le terminal : les redonner (encadré « Nouveau terminal ? »).
* `cat > … <<EOF` : le stagiaire doit copier **tout le bloc**, jusqu'à la ligne `EOF` comprise, sinon le terminal attend la suite (`>`). `Ctrl+C` pour annuler et recommencer.
* `git commit` répond `nothing to commit` si le même fichier existait déjà (stagiaire qui recommence sans avoir nettoyé) : sans conséquence, la suite fonctionne.
