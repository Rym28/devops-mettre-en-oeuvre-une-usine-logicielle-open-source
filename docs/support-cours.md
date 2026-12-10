# Support de cours

Cette page rassemble le support de la **partie cours** de la formation **DevOps - Mettre en oeuvre une usine logicielle Open Source** (réf. MG7080). Il complète les ateliers pratiques et prépare l'[évaluation des acquis](evaluation.md).

---

## Support de présentation

Le support de cours (166 diapositives) se consulte ci-dessous, **en lecture seule** : il n'est pas téléchargeable. Naviguez avec les boutons ou les flèches du clavier (cliquez d'abord sur la visionneuse).

<div id="slide-viewer" class="slide-viewer" tabindex="0" data-total="166" data-base="../assets/slides/">
  <div class="sv-stage"><img class="sv-img" src="../assets/slides/slide-001.webp" alt="Diapositive 1" draggable="false"></div>
  <div class="sv-bar">
    <button type="button" class="sv-first md-button" title="Première diapositive">⏮</button>
    <button type="button" class="sv-prev md-button" title="Précédente">◀</button>
    <span class="sv-count"><input class="sv-input" type="number" min="1" value="1" aria-label="Numéro de diapositive"> / <span class="sv-total">166</span></span>
    <button type="button" class="sv-next md-button" title="Suivante">▶</button>
    <button type="button" class="sv-full md-button" title="Plein écran">⛶</button>
  </div>
</div>

---

## Plan du cours

Le cours suit les 10 chapitres du programme officiel MG7080.

| # | Chapitre | Diapositives | Mise en pratique |
| :---: | :--- | :---: | :--- |
| 1 | **La culture et les pratiques DevOps** | 13 à 23 | Échanges et retours d'expérience |
| 2 | **Gestion des versions et workflow collaboratif avec Git** | 24 à 39 | [Atelier 01](labs/01-git-workflow-collaboratif.md) |
| 3 | **Conteneurisation d'une application avec Docker** | 40 à 54 | [Atelier 02](labs/02-conteneurisation-docker.md) |
| 4 | **Orchestration de conteneurs avec Kubernetes et Helm** | 55 à 72 | [Atelier 03](labs/03-kubernetes-helm.md) |
| 5 | **Intégration continue avec Jenkins et Pipeline as Code** | 73 à 96 | [Atelier 04](labs/04-integration-continue-jenkins.md) et sa [version complète](labs/04-bis-integration-continue-jenkins-complet.md) |
| 6 | **Infrastructure as Code avec OpenTofu et Ansible** | 97 à 115 | [Atelier 05](labs/05-iac-opentofu-ansible.md) et sa [version complète](labs/05-bis-iac-opentofu-ansible-complet.md) |
| 7 | **Déploiement continu GitOps avec Argo CD** | 116 à 128 | [Atelier 06](labs/06-gitops-argocd.md) et sa [version guidée](labs/06-bis-gitops-argocd-guide.md) |
| 8 | **DevSecOps : intégrer la qualité et la sécurité dans le pipeline** | 129 à 146 | [Atelier 07](labs/07-devsecops-sonarqube-trivy.md) |
| 9 | **Observabilité avec Prometheus, Grafana et OpenTelemetry** | 147 à 157 | [Atelier 08](labs/08-observabilite-prometheus-grafana.md) |
| 10 | **DevOps, intelligence artificielle et perspectives** | 158 à 166 | Échanges et retours d'expérience |

Les chapitres 2 à 9 ont chacun leur atelier sur le projet fil rouge Padel365 ; les chapitres 1 et 10 se travaillent en échanges. L'environnement des ateliers se prépare à l'[Atelier 00](labs/00-installation-cluster-cloudshell.md).
