# DevOps - Mettre en oeuvre une usine logicielle Open Source

Bienvenue sur le portail des ateliers pratiques de la formation ib Cegos **DevOps - Mettre en oeuvre une usine logicielle Open Source** (réf. MG7080, 2 jours).
Un **projet fil rouge**, l'application **Padel365**, est industrialisé pas à pas, de Git à la supervision, avec une chaîne d'outils **100 % open source**.

---

## Le fil rouge : Padel365

Padel365 gère les joueurs, les matchs et le classement d'un club de padel. Elle est volontairement simple : on enseigne la chaîne DevOps, pas le code métier.

```text
web (React + Nginx) ──/api──> api (Spring Boot, Java 21) ──> PostgreSQL 17
```

`GET /api/version` affiche la version et le commit en service : c'est le témoin de chaque déploiement, d'un atelier à l'autre.

---

## Le parcours

Chaque atelier règle le problème laissé par le précédent.

```mermaid
flowchart LR
    A["00 · Environnement"] --> B["01 · Git"]
    B --> C["02 · Docker"]
    C --> D["03 · Kubernetes & Helm"]
    D --> E["04 · Jenkins"]
    E --> F["05 · OpenTofu & Ansible"]
    F --> G["06 · Argo CD"]
    G --> H["07 · DevSecOps"]
    H --> I["08 · Observabilité"]
```

<div class="grid cards" markdown>

-   :material-cloud-outline: __Atelier 00 : Préparer l'environnement__

    ---

    `bootstrap`, cluster kubeadm de 3 nœuds sur AWS Academy, et accès à l'usine partagée (GitLab, Jenkins, SonarQube).

    [:octicons-arrow-right-24: Accéder à l'Atelier 00](labs/00-installation-cluster-cloudshell.md)

-   :material-source-branch: __Atelier 01 : Workflow collaboratif avec Git__

    ---

    Branche de fonctionnalité, commits, Merge Request et revue de code.

    [:octicons-arrow-right-24: Accéder à l'Atelier 01](labs/01-git-workflow-collaboratif.md)

-   :material-docker: __Atelier 02 : Conteneuriser Padel365 avec Docker__

    ---

    Dockerfile multi-stage, cache de construction, Docker Compose et volumes.

    [:octicons-arrow-right-24: Accéder à l'Atelier 02](labs/02-conteneurisation-docker.md)

-   :material-kubernetes: __Atelier 03 : Kubernetes et Helm__

    ---

    Chart Helm, valeurs par environnement, déploiement, auto-réparation et rollback.

    [:octicons-arrow-right-24: Accéder à l'Atelier 03](labs/03-kubernetes-helm.md)

-   :material-pipe: __Atelier 04 : Intégration continue avec Jenkins__

    ---

    Jenkinsfile déclaratif, déclenchement sur push, tests et publication de l'image.

    [:octicons-arrow-right-24: Accéder à l'Atelier 04](labs/04-integration-continue-jenkins.md)

-   :material-server: __Atelier 05 : OpenTofu et Ansible__

    ---

    Fichiers OpenTofu, `plan` / `apply`, configuration de base avec Ansible.

    [:octicons-arrow-right-24: Accéder à l'Atelier 05](labs/05-iac-opentofu-ansible.md)

-   :material-sync: __Atelier 06 : GitOps avec Argo CD__

    ---

    Git source de vérité, synchronisation et réconciliation.

    [:octicons-arrow-right-24: Accéder à l'Atelier 06](labs/06-gitops-argocd.md)

-   :material-shield-check: __Atelier 07 : DevSecOps__

    ---

    SonarQube et Quality Gate, Trivy, SBOM, signature Cosign.

    [:octicons-arrow-right-24: Accéder à l'Atelier 07](labs/07-devsecops-sonarqube-trivy.md)

-   :material-chart-line: __Atelier 08 : Observabilité__

    ---

    Métriques Prometheus, tableau de bord Grafana, alerte.

    [:octicons-arrow-right-24: Accéder à l'Atelier 08](labs/08-observabilite-prometheus-grafana.md)

</div>

---

## Démarrage rapide

Tout se passe dans le navigateur, sur AWS Academy : commencez par l'[Atelier 00](labs/00-installation-cluster-cloudshell.md).

Les modalités d'évaluation (tests de positionnement, QCM) sont décrites dans la page [Évaluation des acquis](evaluation.md).
