# Vue d'Ensemble des Travaux Pratiques

<div class="admonition note" markdown>
<p class="admonition-title"><strong>Un parcours enchaîné</strong></p>

Chaque atelier industrialise un peu plus l'application fil rouge **Padel365**, et règle le problème laissé par le précédent : de Git à la supervision.

</div>

<div class="admonition tip" markdown>
<p class="admonition-title"><strong>Des ateliers indépendants</strong></p>

Chaque atelier part de **sa** branche `pratique-N.x-depart` de Padel365 et de l'environnement de l'Atelier 00, jamais de l'état laissé par l'atelier précédent : vous pouvez reprendre un atelier sans avoir terminé les autres.

</div>

---

## Comment utiliser les encadrés ?

* Les encadrés rouges **« À vous de répondre »** contiennent les questions, reprises en fin d'atelier.
* Les encadrés **« Indice »** sont repliés : ouvrez-les seulement si vous bloquez.
* Les encadrés **« Résultat attendu »** montrent ce que votre terminal doit afficher : ouvrez-les après avoir lancé les commandes.

---

## Jour 1

| Atelier | Titre | Notions clés |
| :---: | :--- | :--- |
| **[00](00-installation-cluster-cloudshell.md)** | **Préparer l'environnement** | AWS CloudShell, `bootstrap`, cluster kubeadm, usine partagée (GitLab, Jenkins, SonarQube), jeton GitLab |
| **[01](01-git-workflow-collaboratif.md)** | **Workflow collaboratif avec Git** | Clone, branche de fonctionnalité, commit, push, Merge Request, revue de code, trunk-based development |
| **[02](02-conteneurisation-docker.md)** | **Conteneuriser Padel365 avec Docker** | Dockerfile multi-stage, utilisateur non root, cache, `HEALTHCHECK`, Docker Compose, volumes |
| **[03](03-kubernetes-helm.md)** | **Kubernetes et Helm** | Deployment, Service, StatefulSet, chart et values, secret de registre, rolling update, rollback, coût des requests |
| **[03 bis](03-bis-kubernetes-helm-allege.md)** | **Kubernetes et Helm, version allégée** | Les trois mises en situation seules : écrire le chart, paramétrer les valeurs, déployer et vérifier |
| **[04](04-integration-continue-jenkins.md)** | **Intégration continue avec Jenkins** | Jenkinsfile déclaratif (code fourni), déclenchement par un push, publication de l'image dans le registre |
| **[04 bis](04-bis-integration-continue-jenkins-complet.md)** | **Intégration continue avec Jenkins, version complète** | Commandes à écrire, test cassé puis `git revert`, credentials, comparaison GitHub Actions / GitLab CI |

## Jour 2

| Atelier | Titre | Notions clés |
| :---: | :--- | :--- |
| **[05](05-iac-opentofu-ansible.md)** | **Infrastructure as Code avec OpenTofu et Ansible** | Fichiers OpenTofu (code fourni), `plan` / `apply`, étiquettes de coûts, configuration de base avec Ansible |
| **[05 bis](05-bis-iac-opentofu-ansible-complet.md)** | **OpenTofu et Ansible, version complète** | Code à compléter, idempotence (`No changes`, `changed=0`), passage à 3 machines, `--check --diff` |
| **[06](06-gitops-argocd.md)** | **Déploiement continu GitOps avec Argo CD** | Git source de vérité, Application Argo CD, synchronisation, réconciliation, dérive |
| **[07](07-devsecops-sonarqube-trivy.md)** | **DevSecOps** | SonarQube et Quality Gate, Trivy, SBOM, signature Cosign |
| **[08](08-observabilite-prometheus-grafana.md)** | **Observabilité avec Prometheus et Grafana** | Métriques, ServiceMonitor, PromQL, tableau de bord, alerte |

---

## Prérequis techniques

Un navigateur suffit : tout se passe sur AWS Academy. Commencez par l'[Atelier 00](00-installation-cluster-cloudshell.md).
