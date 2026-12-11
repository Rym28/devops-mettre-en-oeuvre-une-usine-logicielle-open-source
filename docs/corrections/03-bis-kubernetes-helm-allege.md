# Corrigé — Atelier 03 bis : Kubernetes et Helm, version allégée

> Corrigé de l'[énoncé de l'atelier](../labs/03-bis-kubernetes-helm-allege.md). Chapitre 4 du programme MG7080, objectif 3.

## Corrigé, exercice par exercice

### Étape 0 : préparer le terminal

```bash
ssh bootstrap
kubectl get nodes
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365-k8s
git -C ~/padel365-k8s switch pratique-4.2-depart
cd ~/padel365-k8s/charts/padel365
```

### Exercice 1 : écrire le chart Helm

**Étape 1 : découvrir le chart**

```bash
ls . templates
cat Chart.yaml
cat values.yaml
```

`.` : `Chart.yaml`, `templates`, `values-dev.yaml`, `values-prod.yaml`, `values.yaml` ; `templates` : `NOTES.txt`, `_helpers.tpl`, `api-deployment.yaml`, `db.yaml`, `services.yaml`, `web-deployment.yaml`.

1. **1** réplique, sous `api.replicas`.
2. `api.image.repo` et `api.image.tag`.

**Étape 2 : compléter le template de l'API**

```bash
grep -n "{{" templates/web-deployment.yaml
micro templates/api-deployment.yaml
```

Lignes attendues (fichier complet : [../03-Kubernetes-Helm/solution/api-deployment.yaml](03-kubernetes-helm.md#annexe-fichiers-de-la-solution)) :

```yaml
  replicas: {{ .Values.api.replicas }}
          image: "{{ .Values.api.image.repo }}:{{ .Values.api.image.tag }}"
            - { name: http, containerPort: 8080 }
              value: {{ .Values.db.user | quote }}
            {{- toYaml .Values.api.resources | nindent 12 }}
```

Erreurs fréquentes : `web` laissé au lieu de `api` (l'API reçoit l'image du frontend : pods `Running` mais `curl` en erreur 502) ; guillemets oubliés autour de l'image ; ligne `resources` réindentée.

**Étape 3 : vérifier le rendu sans rien déployer**

```bash
grep -c "???" templates/api-deployment.yaml   # 0
helm lint .                                    # 1 chart(s) linted, 0 chart(s) failed
helm template padel365 . --show-only templates/api-deployment.yaml
```

1. `image: "registry.usine.local/padel365/padel365/api:1.4.0"` : les deux valeurs de `values.yaml`, collées autour du deux-points.
2. Oui, `replicas: ???` est du YAML valide : YAML lit simplement `???` comme du texte. Or `helm lint` vérifie que le YAML est bien écrit, pas que les valeurs ont du sens pour Kubernetes (un nombre est attendu ici). Un `???` oublié peut donc passer `helm lint` sans erreur, et seul `grep` garantit qu'il n'en reste aucun.
   *Nuance (vérifiée le 10 décembre 2026) :* si les cinq `???` sont encore là, `helm lint` échoue quand même, mais à cause d'une seule ligne, `- { name: ???, containerPort: ??? }`, que YAML ne sait pas lire. Une fois cette ligne corrigée, un `???` resté ailleurs (par exemple dans `replicas`) n'est plus signalé.

### Exercice 2 : paramétrer les valeurs du chart

**Étape 1 : écrire vos valeurs**

```bash
echo $REGISTRE
micro ~/mes-valeurs.yaml
```

Contenu attendu ([../03-Kubernetes-Helm/solution/mes-valeurs.yaml](03-kubernetes-helm.md#annexe-fichiers-de-la-solution)), `<REGISTRE>` remplacé par l'adresse affichée :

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

Erreurs fréquentes : `$REGISTRE` écrit tel quel (`InvalidImageName`) ; `:1.4.0` ajouté au bout de `repo` ; fichier créé dans le chart au lieu de `~/`.

**Étape 2 : donner au cluster l'accès au registre**

```bash
kubectl create namespace padel365-dev
read -s JETON
kubectl create secret docker-registry gitlab-registry -n padel365-dev --docker-server=$REGISTRE --docker-username=<identifiant GitLab> --docker-password="$JETON"
```

Pas de question : si un stagiaire demande pourquoi, le Secret n'est utilisable que dans **son** namespace, et ce sont les nœuds (kubelet), pas `bootstrap`, qui téléchargent les images.

**Étape 3 : vérifier la fusion des valeurs**

```bash
helm template padel365 . -f values-dev.yaml -f ~/mes-valeurs.yaml --show-only templates/api-deployment.yaml
helm template padel365 . -f values-dev.yaml -f ~/mes-valeurs.yaml --show-only templates/services.yaml
```

`replicas: 2`, `image: "<REGISTRE>/padel365/padel365/api:1.4.0"`, Service `padel365-web` en `type: NodePort`, `nodePort: 30365`.

1. De `values-dev.yaml` (`api.image.tag: "1.4.0"`) ; `mes-valeurs.yaml` ne remplace que les clés qu'il contient.
2. `values-dev.yaml` passerait en dernier et imposerait `api.replicas: 1` (vérifié : `replicas: 1`). Le dernier fichier gagne, clé par clé.

### Exercice 3 : déployer et vérifier

**Étape 1 : installer la release**

```bash
helm upgrade --install padel365 . -n padel365-dev -f values-dev.yaml -f ~/mes-valeurs.yaml
kubectl get pods -n padel365-dev --watch
```

4 pods `Running 1/1` : 2 `padel365-api`, 1 `padel365-web`, `padel365-db-0`.

**Étape 2 : vérifier le déploiement**

```bash
helm list -n padel365-dev
kubectl get svc -n padel365-dev
kubectl get nodes -o wide
NOEUD=<INTERNAL-IP d'un nœud>
curl $NOEUD:30365/api/version
```

Réponse : `{"application":"padel365-api","version":"1.4.0","commit":"1.4.0"}`.

1. `deployed`, révision **1**.
2. **2** : `api.replicas: 2`, dans `~/mes-valeurs.yaml` (qui l'emporte sur le `1` de `values-dev.yaml`).
3. Un Service `NodePort` ouvre le même port sur **tous** les nœuds ; `kube-proxy` renvoie la requête vers un pod du frontend, où qu'il tourne.

**Étape 3 : désinstaller la release**

```bash
helm uninstall padel365 -n padel365-dev
kubectl delete namespace padel365-dev
```

## Points de vigilance

* **Désinstallation obligatoire** : l'Atelier 06 fait déployer `padel365-dev` par Argo CD ; une release Helm restante entrerait en conflit avec ses objets.
* Le stagiaire qui a déjà fait l'atelier 03 (ou le recommence) : encadré « Repartez de zéro » de l'étape 0.
* `NOEUD` disparaît si le terminal est fermé : refaire `NOEUD=…`.
