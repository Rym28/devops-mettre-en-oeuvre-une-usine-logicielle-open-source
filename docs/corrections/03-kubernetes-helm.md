# Corrigé — Atelier 03 : Kubernetes et Helm

> Corrigé de l'[énoncé de l'atelier](../labs/03-kubernetes-helm.md). Chapitre 4 du programme MG7080, objectif 3.

## Ce que le stagiaire doit trouver

Le stagiaire écrit lui-même ; aider en renvoyant à l'indice suivant, jamais à la solution.

* **Branche de départ** : `templates/api-deployment.yaml` est remplacé par depart/api-deployment.yaml (5 lignes à `???` : `replicas`, `image`, nom et numéro du port, utilisateur de la base, `resources`). Les sondes y sont déjà écrites : le stagiaire n'y touche pas.
* Solutions : [solution/](#annexe-fichiers-de-la-solution).
* Données dans l'énoncé (exercice 3) : `echo $REGISTRE`, `micro ~/mes-valeurs.yaml`, un exemple de ligne `repo:` complète, et les trois `helm template … -f values-dev.yaml -f ~/mes-valeurs.yaml --show-only templates/{api-deployment,web-deployment,services}.yaml`. Le stagiaire n'écrit que le contenu de `mes-valeurs.yaml`.
* Commandes à retrouver : `helm upgrade --install`, `kubectl get pods --watch`, `helm history` et `helm rollback` (exercice 4). Détail : « Corrigé, exercice par exercice ».

## Corrigé, exercice par exercice

Pour chaque étape : les commandes, puis les réponses aux questions. Les lignes marquées **(à trouver)** ne sont pas dans l'énoncé : le stagiaire les construit avec les indices. Toutes les autres y sont écrites.

### Étape 0 : préparer le terminal

```bash
ssh bootstrap
kubectl get nodes
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365-k8s
cd ~/padel365-k8s
git switch pratique-4.2-depart
ls k8s charts/padel365 charts/padel365/templates
```

Les 3 nœuds sont `Ready`. Le dossier `templates` contient `NOTES.txt`, `_helpers.tpl`, `api-deployment.yaml`, `db.yaml`, `services.yaml` et `web-deployment.yaml`. Si `monitoring.yaml` ou `ingress.yaml` apparaît, le clone est antérieur à la simplification du chart : `git pull`.

### Exercice 1 : lire les objets Kubernetes

**Étape 1 : les manifestes « à la main »**

```bash
cat k8s/api.yaml
grep -n "kind:" k8s/*.yaml
```

1. `Secret`, `Service`, `StatefulSet` (base : `padel365-db`, avec un volume par `volumeClaimTemplates`), `Deployment` (API, web). Le **StatefulSet** garde les données de la base.
2. Par son `selector` `app: padel365-api`, qui correspond à l'étiquette des pods.
3. Copier et modifier les fichiers à la main pour chaque environnement : duplication, oublis, mot de passe en clair. C'est ce que Helm évite.

**Étape 2 : le chart Helm**

```bash
cd ~/padel365-k8s/charts/padel365
cat Chart.yaml
cat values.yaml
cat values-dev.yaml
grep -A2 "^api:" values-prod.yaml
```

1. 1 dans `values.yaml`, 3 dans `values-prod.yaml`.
2. `version` = version du **chart** (le paquet), `appVersion` = version de l'**application** livrée.
3. `requests` : `256Mi` réservés ; `limits` : `512Mi` au plus (au-delà, le conteneur est tué : `OOMKilled`).

### Exercice 2 : compléter le template de l'API

**Étape 1 : repérer les trous**

```bash
grep -n "???" templates/api-deployment.yaml
grep -n "{{" templates/web-deployment.yaml
```

5 lignes à `???` : `replicas`, `image`, le port (nom et numéro), `SPRING_DATASOURCE_USERNAME`, `resources`.

**Étape 2 : les compléter**

```bash
micro templates/api-deployment.yaml
```

Lignes attendues (fichier complet : [solution/api-deployment.yaml](#annexe-fichiers-de-la-solution)) :

```yaml
  replicas: {{ .Values.api.replicas }}
          image: "{{ .Values.api.image.repo }}:{{ .Values.api.image.tag }}"
            - { name: http, containerPort: 8080 }
              value: {{ .Values.db.user | quote }}
            {{- toYaml .Values.api.resources | nindent 12 }}
```

**Étape 3 : vérifier le rendu sans rien déployer**

```bash
grep -c "???" templates/api-deployment.yaml   # 0
helm lint .                                    # 1 chart(s) linted, 0 chart(s) failed
helm template padel365 . --show-only templates/api-deployment.yaml
helm template padel365 . --show-only templates/api-deployment.yaml --set api.replicas=4
```

1. Les 5 lignes ci-dessus. `quote` met la valeur entre guillemets : `"postgres"` reste une chaîne, quel que soit son contenu.
2. Les 5 étiquettes communes (`app.kubernetes.io/part-of`, `instance`, `version`, `managed-by: Helm`, `helm.sh/chart`) : définies une fois dans `_helpers.tpl`, identiques sur tous les objets, elles permettent de tout sélectionner d'un coup.
3. `replicas: 1` devient `replicas: 4`.

### Exercice 3 : paramétrer les valeurs pour votre cluster

**Étape 1 : écrire vos valeurs**

```bash
echo $REGISTRE
micro ~/mes-valeurs.yaml
```

Contenu attendu ([solution/mes-valeurs.yaml](#annexe-fichiers-de-la-solution)), `<REGISTRE>` remplacé par l'adresse affichée :

```yaml
imagePullSecrets:
  - name: gitlab-registry
api:
  replicas: 2
  image:
    repo: <REGISTRE>/padel365/padel365/api
web:
  image:
    repo: <REGISTRE>/padel365/padel365/web
  service:
    type: NodePort
    nodePort: 30365
```

Erreurs fréquentes : `$REGISTRE` écrit tel quel dans le YAML (non remplacé : `InvalidImageName`) ; `:1.4.0` ajouté au bout de `repo` (l'image devient `…/api:1.4.0:1.4.0`) ; `nodePort` placé sous `web` au lieu de `web.service` ; fichier créé dans le chart au lieu de `~/`.

**Étape 2 : donner au cluster l'accès au registre**

```bash
kubectl create namespace padel365-dev
read -s JETON
kubectl create secret docker-registry gitlab-registry -n padel365-dev --docker-server=$REGISTRE --docker-username=<identifiant GitLab> --docker-password="$JETON"
kubectl get secret gitlab-registry -n padel365-dev
```

1. Un Secret n'est utilisable que par les pods de **son** namespace : les pods de Padel365 tournent dans `padel365-dev`.
2. `docker login` range les identifiants sur `bootstrap` seulement ; les images sont téléchargées par le kubelet de **chaque nœud**, qui ne lit que les Secrets cités par `imagePullSecrets`.

**Étape 3 : vérifier la fusion des valeurs**

```bash
cd ~/padel365-k8s/charts/padel365
helm template padel365 . -f values-dev.yaml -f ~/mes-valeurs.yaml --show-only templates/api-deployment.yaml
helm template padel365 . -f values-dev.yaml -f ~/mes-valeurs.yaml --show-only templates/web-deployment.yaml
helm template padel365 . -f values-dev.yaml -f ~/mes-valeurs.yaml --show-only templates/services.yaml
```

On lit `replicas: 2`, les deux images en `:1.4.0`, et `type: NodePort` / `nodePort: 30365` pour `padel365-web`.

1. De `values-dev.yaml` (`api.image.tag: "1.4.0"`) : `mes-valeurs.yaml` ne remplace que les clés qu'il contient.
2. `values-dev.yaml` l'emporterait sur les clés communes : `api.replicas` reviendrait à `1` au lieu de `2`. Le dernier fichier gagne, clé par clé.
3. `values.yaml` est commun à tous les environnements et versionné : un réglage propre à un cluster va dans un fichier de valeurs à part.

### Exercice 4 : déployer et vérifier

**Étape 1 : installer la release**

```bash
helm upgrade --install padel365 . -n padel365-dev -f values-dev.yaml -f ~/mes-valeurs.yaml   # (à trouver)
kubectl get pods -n padel365-dev --watch                                                       # (à trouver) ; Ctrl+C quand les 4 pods sont 1/1
```

4 pods `Running 1/1` (2 `padel365-api`, 1 `padel365-web`, `padel365-db-0`), en moins d'une minute.

**Étape 2 : vérifier la version servie**

```bash
helm list -n padel365-dev
kubectl get svc -n padel365-dev
kubectl get nodes -o wide
NOEUD=<INTERNAL-IP d'un nœud>
curl $NOEUD:30365/api/version
```

Release `padel365` en `deployed` ; `padel365-web` en `NodePort` `80:30365` ; réponse `{"application":"padel365-api","version":"1.4.0","commit":"1.4.0"}`.

**Étape 3 : supprimer un pod de l'API**

```bash
# deuxième terminal
kubectl get pods -n padel365-dev -l app=padel365-api -o wide --watch
# premier terminal
kubectl get pods -n padel365-dev -l app=padel365-api
kubectl delete pod -n padel365-dev <nom-du-pod>
kubectl get deploy,rs -n padel365-dev -l app=padel365-api
```

1. Un pod passe `Terminating`, un nouveau apparaît en `ContainerCreating` puis `Running`. Le **ReplicaSet** recrée le pod (le Deployment, lui, gère les ReplicaSets lors des mises à jour).
2. Selon l'ordonnanceur : rien ne garantit deux nœuds différents sans règle d'anti-affinité (`podAntiAffinity`) ou de répartition (`topologySpreadConstraints`).
3. Compose : rien ne relance un conteneur arrêté sans politique `restart`, et la perte de l'hôte arrête tout.

**Étape 4 : subir une livraison défectueuse**

```bash
helm upgrade padel365 . -n padel365-dev --reuse-values --set api.image.tag=1.4.1-introuvable
helm history padel365 -n padel365-dev
kubectl get pods -n padel365-dev -l app=padel365-api
curl $NOEUD:30365/api/version
```

1. `ErrImagePull` puis `ImagePullBackOff` ; les deux anciens pods tournent toujours ; `/api/version` répond `1.4.0`.
2. 25 % de 2 = 0,5, arrondi à **0** : aucun pod ancien n'est supprimé tant que le nouveau n'est pas prêt (`maxSurge` 25 % arrondi au supérieur = 1 pod en plus). La mauvaise livraison reste bloquée sans couper le service.
3. Helm vérifie que l'API Server **accepte** les objets ; il ne vérifie pas que les pods démarrent. D'où `--wait` / `--atomic` en pipeline.

**Étape 5 : revenir à la version saine**

```bash
helm history padel365 -n padel365-dev                 # (à trouver)
helm rollback padel365 1 -n padel365-dev              # (à trouver)
kubectl describe pods -n padel365-dev -l app=padel365-api   # ligne Image: …/api:1.4.0
```

1. Révision 3, qui reproduit la révision 1 (« Rollback to 1 »).
2. `kubectl describe pods -n padel365-dev -l app=padel365-api` : ligne `Image:` de chaque pod (ou `kubectl get pods … -o wide` puis `describe` d'un pod).

**Étape 6 : ce que coûte le déploiement**

```bash
kubectl get pods -n padel365-dev -o custom-columns='POD:.metadata.name,CPU:.spec.containers[0].resources.requests.cpu,MEMOIRE:.spec.containers[0].resources.requests.memory'
```

1. API 2 × 256Mi + web 32Mi + base 256Mi = **800Mi**.
2. 3 × 384Mi + 2 × 32Mi + 256Mi = **1 472Mi**.
3. L'ordonnanceur place les pods selon leurs `requests`, pas selon leur consommation réelle : un nœud « plein » de réservations n'accepte plus de pods, et il faut ajouter des nœuds payants même s'ils tournent à vide.

**Étape 7 : désinstaller la release**

```bash
helm uninstall padel365 -n padel365-dev
kubectl get all,pvc -n padel365-dev
kubectl delete namespace padel365-dev
```

1. Tous les objets du chart, retrouvés par la release (Helm garde un manifeste par révision dans un Secret `sh.helm.release.v1.padel365.v<N>` du namespace).
2. Le **PVC** `data-padel365-db-0` : créé par le StatefulSet (`volumeClaimTemplates`), pas par Helm ; Kubernetes ne supprime pas les volumes d'un StatefulSet, pour protéger les données. `kubectl delete namespace` le supprime.

## Points de vigilance

* **Une seule sonde, `readinessProbe`** (chart simplifié le 6 décembre 2026) : sans `livenessProbe`, plus de redémarrage en boucle pendant le démarrage de Spring Boot (cause des `Killing` et `502` constatés au premier test) ; la `readinessProbe` reste pour que `rollout status` et le frontend attendent que l'API réponde. Sondes déjà écrites dans le template : le stagiaire n'y touche pas.

* **`helm lint` passe avec les `???`** (vérifié) : seul `grep -c "???"` les détecte. Avec `???` sous `resources:`, l'API Server refuse ensuite le Deployment.
* **`--reuse-values` puis évolution du chart** : sans objet ici (le chart ne change pas), mais à signaler si un stagiaire modifie `values.yaml` entre deux `upgrade`.
* **Désinstallation obligatoire** : l'Atelier 06 fait déployer `padel365-dev` par Argo CD ; une release Helm restante entrerait en conflit avec ses objets.

## Annexe : fichiers de la solution

### `solution/api-deployment.yaml`

````yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: padel365-api
  labels:
    app: padel365-api
    {{- include "padel365.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.api.replicas }}
  selector:
    matchLabels: { app: padel365-api }
  template:
    metadata:
      labels:
        app: padel365-api
        {{- include "padel365.labels" . | nindent 8 }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      securityContext:
        runAsNonRoot: true
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: api
          image: "{{ .Values.api.image.repo }}:{{ .Values.api.image.tag }}"
          ports:
            - { name: http, containerPort: 8080 }
          env:
            - name: SPRING_DATASOURCE_URL
              value: "jdbc:postgresql://padel365-db:5432/{{ .Values.db.name }}"
            - name: SPRING_DATASOURCE_USERNAME
              value: {{ .Values.db.user | quote }}
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef: { name: padel365-db, key: password }
            - name: GIT_COMMIT
              value: {{ .Values.api.image.tag | quote }}
            - name: PADEL365_DEMO_LATENCECLASSEMENTMS
              value: {{ .Values.api.demo.latenceClassementMs | quote }}
            - name: PADEL365_DEMO_TAUXERREURS
              value: {{ .Values.api.demo.tauxErreurs | quote }}
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: http }
            periodSeconds: 5
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: { drop: [ALL] }
          resources:
            {{- toYaml .Values.api.resources | nindent 12 }}
````

### `solution/mes-valeurs.yaml`

````yaml
# ~/mes-valeurs.yaml : <REGISTRE> = adresse affichée par « echo $REGISTRE »
# (usine actuelle : registry.44-217-239-104.sslip.io)
imagePullSecrets:
  - name: gitlab-registry
api:
  replicas: 2
  image:
    repo: <REGISTRE>/padel365/padel365/api
web:
  image:
    repo: <REGISTRE>/padel365/padel365/web
  service:
    type: NodePort
    nodePort: 30365
````

