# Corrigé — Atelier 08 : Observabilité avec Prometheus et Grafana

> Corrigé de l'[énoncé de l'atelier](../labs/08-observabilite-prometheus-grafana.md). Chapitre 9 du programme MG7080, objectif 8.

## Corrigé, exercice par exercice

### Étape 0 : préparer l'environnement

Blocs de l'énoncé tels quels. Les deux dernières lignes affichent `Prometheus : http://<IP>:30090    Grafana : http://<IP>:30300`.

**Si ça bloque :** `IP_PUBLIQUE` vide → `bootstrap` reconstruit sans l'état Terraform de l'Atelier 00 : relever l'adresse publique de `k8s-control` dans la console EC2 (Elastic IP `k8s-control-eip`). `NOEUD` vide → `kubectl get nodes` ne répond pas : refaire l'Atelier 00, étape kubeconfig.

### Exercice 1 : exposer les métriques

Le `grep` affiche le bloc `<dependency>` de `micrometer-registry-prometheus` juste avant `</dependencies>` ; `docker push` se termine par `digest: sha256:…`.

1. L'**activité** de l'application : c'est une métrique **métier**, déclarée dans le code par l'équipe (`Counter.builder` dans `MatchService`), à côté des métriques **techniques** fournies par Spring Boot (`http_server_requests_…`, `jvm_…`).
2. `padel365_matchs_enregistres_total`.

**Si ça bloque :** `unauthorized` / `denied` → le jeton n'a pas `write_registry`. Le `grep` n'affiche rien → `sed` lancé hors de `~/padel365` (`cd ~/padel365`, puis relancer).

### Exercice 2 : configurer la collecte

Attendus : `deployment "padel365-api" successfully rolled out` ; `servicemonitor.monitoring.coreos.com/padel365-api created` ; dans `/targets`, `serviceMonitor/padel365-dev/padel365-api/0` **`1 / 1 up`** en moins d'une minute ; trois réponses `{"id":…}` ; `padel365_matchs_enregistres_total` → **3** (la charge `samedi-soir.js` ne fait que des `GET`).

1. **Sans l'étiquette `release`**, Prometheus ignore le `ServiceMonitor` : la pile ne retient que ceux qui portent `release: kube-prometheus-stack`. **Aucune erreur** : `kubectl apply` réussit, mais la cible n'apparaît jamais. Preuve à montrer : `kubectl -n monitoring get prometheus kube-prometheus-stack-prometheus -o jsonpath='{.spec.serviceMonitorSelector}'` → `{"matchLabels":{"release":"kube-prometheus-stack"}}`.
2. **Non** : un compteur ne fait que monter. Il repart à 0 seulement si le pod redémarre ; d'où `increase` à l'exercice 3.

**Si ça bloque :** `ImagePullBackOff` → indice de l'énoncé. Cible `DOWN` en `404` → image sans la dépendance : nouveau tag, `docker build`, `docker push`, `helm upgrade`. Valeur inférieure à 3 → attendre la collecte suivante (15 s).

### Exercice 3 : construire le tableau de bord

Tableau **Padel365 · RED** chargé en 10 à 20 s ; requête du panneau → environ 3 (`increase` extrapole aux bords de la fenêtre : 3,26 à 3,45 lors du rejeu, d'où les décimales).

1. **R** : « Rate : requêtes par seconde » ; **E** : « Errors : taux de réponses 5xx » ; **D** : « Duration : latence p95 ». Mémoire et CPU sont des indicateurs de **saturation**.
2. **Exporter** le JSON du tableau (menu *Export*) et le **versionner** dans `monitoring/` par une Merge Request : la ConfigMap le recharge à chaque installation.

**Panneau Errors à « No data » :** normal tant qu'il n'y a aucune réponse 5xx (la requête divise une série vide). Le dire avant que la question vienne.

## Points de vigilance

* **`pkill -x k6`** au nettoyage : `kill %1` viserait la première tâche du terminal, pas forcément `k6`. Ne pas proposer `pkill -f samedi-soir.js` : lancé par `ssh bootstrap '…'`, il tue la session SSH elle-même (vérifié).
* **`allowUiUpdates=true`** (étape 0) : sans lui, l'enregistrement du panneau est refusé (`Cannot save provisioned dashboard`) : relancer la commande `helm upgrade --install kube-prometheus-stack …`.
* **Variable `Namespace` du tableau RED** vide tant que Prometheus n'a collecté aucune requête : la charge `k6` est lancée avant l'import, c'est voulu.
* **Clone déjà présent** (Ateliers 05 à 07) : `git clone` répond `already exists`, et `git switch` peut refuser à cause de fichiers modifiés : `git stash`, puis `git switch pratique-9.1-depart`.
