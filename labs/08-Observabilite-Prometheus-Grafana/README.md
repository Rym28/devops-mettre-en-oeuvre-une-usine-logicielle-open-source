# Atelier 08 : Observabilité avec Prometheus et Grafana

### Objectifs Pédagogiques :
* **Exposer** les métriques de l'API Padel365 au format Prometheus.
* **Configurer** leur collecte par Prometheus avec un `ServiceMonitor`, et **vérifier** la cible.
* **Construire** un tableau de bord Grafana : importer le tableau RED de l'équipe, puis y ajouter un panneau.

> Programme MG7080 : chapitre 9 « Observabilité avec Prometheus, Grafana et OpenTelemetry » · Objectif 8

<div class="admonition note" markdown>
<p class="admonition-title"><strong>Prérequis et modalités</strong></p>

* **Environnement :** celui de l'[Atelier 00](../00-Installation-Cluster-CloudShell/README.md) : AWS CloudShell, `ssh bootstrap`, 3 nœuds `Ready`. Docker, `kubectl`, Helm et `k6` sont prêts sur `bootstrap`.
* **Fournis par le formateur :** votre identifiant GitLab.
* **Jeton GitLab :** il doit avoir les portées `read_repository`, `read_registry` et `write_registry` (avatar → *Edit profile* → *Access* → *Personal access tokens* → *Generate token* → *Legacy token*).
* Les adresses de l'usine (`$GITLAB_URL`, `$REGISTRE`) ont été enregistrées à l'[Atelier 00](../00-Installation-Cluster-CloudShell/README.md) ; si `echo $GITLAB_URL` n'affiche rien, fermez puis rouvrez le terminal `bootstrap`.
* **Branche de départ :** `pratique-9.1-depart`.
* Tout se fait dans **un seul** terminal `bootstrap` ; les pages Prometheus et Grafana s'ouvrent dans votre navigateur.

</div>

---

## Contexte Métier

Samedi soir, pic de fréquentation : le classement de Padel365 a mis dix secondes à s'afficher, puis a renvoyé des erreurs. L'équipe l'a appris le lundi, par les messages des joueurs. Elle décide de rendre l'API **observable**.

```text
API Padel365 (/actuator/prometheus)  <-- collecte toutes les 15 s --  Prometheus  -->  Grafana (tableau RED)
```

| Composant | Rôle |
| :--- | :--- |
| **API Padel365** + Micrometer | **mesure** et **expose** ses métriques sur la page `/actuator/prometheus` |
| **Prometheus** | **collecte** ces métriques toutes les 15 s et les **stocke** |
| **Grafana** | **affiche** les métriques dans des tableaux de bord |

**En résumé :** l'API mesure, Prometheus collecte, Grafana affiche ; un exercice pour chacun.

<div class="admonition tip" markdown>
<p class="admonition-title"><strong>Mode d'emploi</strong></p>

* Remplacez partout `<prenom>` par votre prénom en minuscules, sans accent (exemple : `lea`) et `<identifiant>` par votre identifiant GitLab.
* Les encadrés rouges **« À vous de répondre »** contiennent les questions : notez vos réponses, elles sont reprises en fin d'atelier.

</div>

---

## Étape 0 : Préparer l'environnement

**AWS CloudShell**

```bash
# Ouvre une session sur bootstrap
ssh bootstrap
```

**À faire :** installez la pile de supervision (Prometheus + Grafana). La commande rend la main tout de suite ; les pods démarrent pendant l'exercice 1.

**Terminal `bootstrap`**

```bash
# Déclare le dépôt Helm de la communauté Prometheus, puis met à jour la liste de ses charts
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
# Installe la pile : Grafana sur le port 30300, Prometheus sur le port 30090 des nœuds
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --version 94.4.0 --namespace monitoring --create-namespace \
  --set alertmanager.enabled=false \
  --set grafana.adminPassword=padel365 \
  --set grafana.sidecar.dashboards.provider.allowUiUpdates=true \
  --set grafana.service.type=NodePort --set grafana.service.nodePort=30300 \
  --set prometheus.service.type=NodePort --set prometheus.service.nodePort=30090 \
  --set prometheus.prometheusSpec.retention=1d
```

Le nom `kube-prometheus-stack` compte : Prometheus ne lira que les `ServiceMonitor` qui portent l'étiquette `release: kube-prometheus-stack` (exercice 2).

**À faire :** récupérez Padel365, puis mémorisez les valeurs utiles à tout l'atelier.

**Terminal `bootstrap`**

```bash
# Clone Padel365 (« already exists » : déjà cloné, passez à la ligne suivante)
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365
cd ~/padel365
git fetch origin
# Se place sur la branche de départ de l'atelier
git switch pratique-9.1-depart
# L'image de l'API et votre tag personnel
export IMAGE=$REGISTRE/padel365/padel365/api
export TAG=metriques-<prenom>
# L'adresse INTERNE de k8s-control (pour les commandes du terminal)
NOEUD=$(kubectl get node k8s-control -o jsonpath='{.status.addresses[?(@.type=="InternalIP")].address}')
# L'adresse PUBLIQUE de k8s-control (pour votre navigateur), connue de Terraform depuis l'Atelier 00
IP_PUBLIQUE=$(terraform -chdir=$HOME/labs/00-Installation-Cluster-CloudShell/terraform output -raw control_plane_public_ip)
# Affiche les deux pages à ouvrir dans le navigateur
echo "Prometheus : http://$IP_PUBLIQUE:30090    Grafana : http://$IP_PUBLIQUE:30300"
```

Notez les deux adresses affichées. Si vous rouvrez le terminal, relancez `cd ~/padel365`, puis les cinq dernières lignes du bloc (de `export IMAGE` à `echo`).

<details class="warning" markdown>
<summary><strong>🔄 Repartez de zéro (atelier déjà commencé)</strong></summary>

**Terminal `bootstrap`**

```bash
# Supprime Padel365, son namespace et le tableau de bord de la tentative précédente
helm uninstall padel365 -n padel365-dev
kubectl delete namespace padel365-dev
kubectl -n monitoring delete configmap padel365-red
# Supprime le clone local (sudo : l'Atelier 07 y a laissé des fichiers appartenant à root)
sudo rm -rf ~/padel365
```

Puis reprenez le bloc « récupérez Padel365 ».

</details>

---

## Exercice 1 : Exposer les métriques

Spring Boot **mesure** déjà l'API avec son module **Actuator** (requêtes, temps de réponse, mémoire…), et l'équipe a ajouté dans le code un compteur **métier** : `padel365.matchs.enregistres`, qui augmente de 1 à chaque match enregistré. La configuration annonce la page `/actuator/prometheus`, mais il manque la bibliothèque qui **écrit** les mesures au format de Prometheus : `micrometer-registry-prometheus`.

**À faire :** ajoutez la bibliothèque à la liste des dépendances de l'API (`api/pom.xml`), puis construisez et publiez l'image.

**Terminal `bootstrap`**

```bash
# Ajoute la dépendance juste avant la ligne </dependencies> du pom.xml
sed -i 's#^  </dependencies>#    <dependency>\n      <groupId>io.micrometer</groupId>\n      <artifactId>micrometer-registry-prometheus</artifactId>\n    </dependency>\n  </dependencies>#' api/pom.xml
# Vérifie l'ajout : affiche le bloc ajouté
grep -n -B2 -A1 "micrometer-registry-prometheus" api/pom.xml
# S'authentifie auprès du registre (mot de passe : votre jeton GitLab)
docker login $REGISTRE -u <identifiant>
# Construit l'image de l'API, puis la publie
docker build -t $IMAGE:$TAG api
docker push $IMAGE:$TAG
```

Résultat attendu : le `grep` affiche les quatre lignes du bloc `<dependency>` ; la construction se termine par `naming to …:metriques-<prenom>`, et `docker push` par une ligne `digest: sha256:…`.

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Le compteur `padel365.matchs.enregistres` mesure-t-il la machine, ou l'activité de l'application ?
2. Dans Prometheus, les points deviennent des `_` et un compteur reçoit le suffixe `_total` : sous quel nom chercherez-vous ce compteur ?

</div>

---

## Exercice 2 : Configurer la collecte Prometheus

### Étape 1 : Déployer l'API

**À faire :** autorisez le namespace `padel365-dev` à télécharger votre image, puis déployez Padel365.

**Terminal `bootstrap`**

```bash
kubectl create namespace padel365-dev
# Collez votre jeton GitLab, puis Entrée (rien ne s'affiche, c'est voulu)
read -s JETON
# Secret d'accès au registre, attaché au compte de service des pods du namespace
kubectl -n padel365-dev create secret docker-registry registre-usine \
  --docker-server=$REGISTRE --docker-username=<identifiant> --docker-password="$JETON"
kubectl -n padel365-dev patch serviceaccount default -p '{"imagePullSecrets":[{"name":"registre-usine"}]}'
# Déploie Padel365 avec VOTRE image d'API ; le site est publié sur le port 30365 des nœuds
helm upgrade --install padel365 charts/padel365 -n padel365-dev \
  --set db.password=formation \
  --set api.image.repo=$IMAGE --set api.image.tag=$TAG \
  --set web.image.repo=$REGISTRE/padel365/padel365/web --set web.service.type=NodePort --set web.service.nodePort=30365
# Attend que l'API soit prête
kubectl -n padel365-dev rollout status deploy/padel365-api --timeout=300s
```

Résultat attendu : `deployment "padel365-api" successfully rolled out`.

<details class="tip" markdown>
<summary><strong>Indice : le pod reste en <code>ImagePullBackOff</code></strong></summary>

`kubectl -n padel365-dev describe pod -l app=padel365-api`, rubrique `Events` : `unauthorized` → jeton ou identifiant faux (supprimez le secret, recréez-le, puis `kubectl -n padel365-dev delete pod -l app=padel365-api`) ; `not found` → vérifiez `echo $IMAGE:$TAG` et le `docker push`.

</details>

### Étape 2 : Déclarer la collecte avec un ServiceMonitor

On ne modifie pas la configuration de Prometheus : on **déclare** dans Kubernetes, à côté de l'application, ce qu'il faut collecter.

**À faire :** créez le `ServiceMonitor`, puis appliquez-le.

**Terminal `bootstrap`**

```bash
# Écrit le ServiceMonitor dans ~/servicemonitor.yaml
cat > ~/servicemonitor.yaml <<'EOF'
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: padel365-api
  labels:
    release: kube-prometheus-stack
spec:
  selector:
    matchLabels:
      app: padel365-api
  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 15s
EOF
# Le crée dans le namespace de l'application, puis vérifie qu'il existe
kubectl apply -n padel365-dev -f ~/servicemonitor.yaml
kubectl -n padel365-dev get servicemonitor
```

| Ligne | Ce qu'elle veut dire |
| :--- | :--- |
| `release: kube-prometheus-stack` | l'étiquette que Prometheus exige : sans elle, il ignore ce `ServiceMonitor` |
| `matchLabels: app: padel365-api` | le Service à lire : celui de l'API, qui porte cette étiquette |
| `port: http` | le **nom** du port dans le Service, pas son numéro |
| `path`, `interval` | la page des métriques, lue toutes les 15 secondes |

**En résumé :** le `ServiceMonitor` dit à Prometheus quel Service lire, sur quel port, quelle page et à quel rythme.

### Étape 3 : Vérifier la cible dans Prometheus

**À faire :** dans votre navigateur, ouvrez `http://<IP publique>:30090/targets` (adresse affichée à l'étape 0) et tapez `padel365` dans la zone de filtre. La cible apparaît dans la minute : rechargez la page si besoin.

Résultat attendu : une ligne `serviceMonitor/padel365-dev/padel365-api/0`, `1 / 1 up`, état `UP` en vert.

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

![Page Target health de Prometheus filtrée sur padel365 : la cible serviceMonitor/padel365-dev/padel365-api/0 est UP, 1 / 1 up](img/atelier08-prometheus-cible-up.png)

</details>

<details class="tip" markdown>
<summary><strong>Indice : pas de cible, ou cible <code>DOWN</code></strong></summary>

* Pas de cible : `kubectl -n padel365-dev get servicemonitor` doit lister `padel365-api`, et `kubectl -n monitoring get pods` montrer des pods `Running`.
* `DOWN` avec `404` : l'image ne contient pas la bibliothèque de l'exercice 1 : vérifiez `api/pom.xml`, reconstruisez et republiez avec un nouveau tag, puis relancez le `helm upgrade`.
* La page ne s'ouvre pas : votre réseau bloque peut-être les ports `30000-32767` ; suivez le secours de l'Atelier 00 (annexe « Ouvrir une application du cluster dans votre navigateur »).

</details>

### Étape 4 : Générer du trafic et lire le compteur

**À faire :** lancez une foule de joueurs simulés en arrière-plan, puis enregistrez trois matchs.

**Terminal `bootstrap`**

```bash
# k6 simule 20 joueurs qui consultent l'application (4 min 30) ; il tourne en arrière-plan
k6 run --quiet -e BASE_URL=http://$NOEUD:30365 charge/samedi-soir.js > ~/k6.log 2>&1 &
# Enregistre trois matchs : chaque réponse commence par {"id":
for i in 1 2 3; do
  curl -s -X POST $NOEUD:30365/api/matchs -H 'Content-Type: application/json' \
    -d '{"joueLe":"2026-12-01","lieu":"Atelier 08","joueurA1":1,"joueurA2":2,"joueurB1":3,"joueurB2":4,"score":"6-4 6-3"}'
  echo
done
```

**À faire :** dans votre navigateur, ouvrez `http://<IP publique>:30090/query`, saisissez `padel365_matchs_enregistres_total`, puis cliquez sur **Execute**.

Résultat attendu : sous l'onglet **Table**, une ligne de valeur **3**, avec les étiquettes `application="padel365-api"` et `namespace="padel365-dev"`. Une valeur plus petite ? Attendez 15 secondes (la prochaine collecte) et cliquez de nouveau sur **Execute**.

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Que se passerait-il sans l'étiquette `release` ? Verriez-vous une erreur ?
2. Ce compteur peut-il baisser ?

</div>

---

## Exercice 3 : Construire le tableau de bord Grafana

### Étape 1 : Importer le tableau RED

**RED** juge la santé d'un service avec trois chiffres : **R**ate (combien de requêtes par seconde), **E**rrors (quelle part échoue), **D**uration (en combien de temps l'API répond).

Le tableau de l'équipe est un fichier JSON versionné : `monitoring/grafana-padel365-red.json`. Grafana charge les ConfigMaps du namespace `monitoring` qui portent l'étiquette `grafana_dashboard=1`.

**À faire :** importez le tableau.

**Terminal `bootstrap`**

```bash
# Range le fichier du tableau dans une ConfigMap, puis ajoute l'étiquette que Grafana surveille
kubectl -n monitoring create configmap padel365-red --from-file=monitoring/grafana-padel365-red.json
kubectl -n monitoring label configmap padel365-red grafana_dashboard=1
```

Ouvrez `http://<IP publique>:30300/d/padel365-red` dans votre navigateur, connectez-vous (`admin` / `padel365`), puis choisissez `padel365-dev` dans la liste **Namespace** en haut du tableau. Les courbes viennent de la charge k6.

### Étape 2 : Ajouter votre panneau

Le service commercial veut suivre le nombre de matchs enregistrés sur les 5 dernières minutes.

1. Cliquez sur **Edit** (en haut à droite), puis sur le **+** bleu de la barre de droite, puis sur la vignette **Panel** : un panneau vide apparaît.

    ![Tableau Padel365 · RED en mode édition : le + bleu de la barre de droite ouvre le volet Add et sa vignette Panel](img/atelier08-grafana-volet-add.png)

2. Cliquez sur **Edit visualization**. Dans l'éditeur de requête, passez de **Builder** à **Code**, collez la requête ci-dessous, puis cliquez sur **Run queries**.

    ```text
    sum(increase(padel365_matchs_enregistres_total{namespace="$namespace"}[5m]))
    ```

3. Choisissez la suggestion **Time series**, et dans **Title** saisissez `Matchs enregistrés (5 min) - <prenom>`.
4. Enregistrez : **Save**, **Save** (en bas du volet), **Back**, **Exit edit**.

| Morceau de la requête | Ce qu'il veut dire |
| :--- | :--- |
| `padel365_matchs_enregistres_total` | le compteur des matchs, qui ne fait que monter |
| `{namespace="$namespace"}` | le namespace choisi en haut du tableau |
| `increase(…[5m])` | de combien il a augmenté pendant les 5 dernières minutes |
| `sum(…)` | un seul total, même avec plusieurs pods |

**En résumé :** « combien de matchs ont été enregistrés ces 5 dernières minutes » ; la courbe monte à environ 3, puis redescend à 0 cinq minutes plus tard.

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

![Votre panneau Matchs enregistrés (5 min) - <prenom> en bas du tableau Padel365 · RED](img/atelier08-grafana-panneau-ajoute.png)

</details>

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Quels panneaux correspondent au **R**, au **E** et au **D** ?
2. Votre panneau n'existe que dans Grafana. Que faudrait-il faire pour que l'équipe le retrouve après une réinstallation ?

</div>

### Étape 3 : Libérer le cluster

**Terminal `bootstrap`**

```bash
# Arrête la charge k6 si elle tourne encore (sans message si elle est déjà finie)
pkill -x k6
# Supprime le tableau de bord, Padel365 et son namespace
kubectl -n monitoring delete configmap padel365-red
helm uninstall padel365 -n padel365-dev
kubectl delete namespace padel365-dev
```

Gardez la pile de supervision si le formateur la réutilise en démonstration ; sinon : `helm uninstall kube-prometheus-stack -n monitoring`.

---

## À retenir

* L'application **expose** ses métriques (Micrometer, `/actuator/prometheus`), y compris des métriques **métier** déclarées dans le code ; Prometheus vient les **chercher** à intervalle régulier.
* Avec l'opérateur Prometheus, la collecte se **déclare** dans Kubernetes (`ServiceMonitor`), à côté de l'application.
* La méthode **RED** (*Rate*, *Errors*, *Duration*) suffit à juger la santé d'un service ; le tableau de bord est un fichier JSON versionné, importé comme du code.

---

## Critères de Validation (Checklist)

- [ ] Dans `http://<IP publique>:30090/targets`, la cible `padel365-dev/padel365-api` affiche `1 / 1 up`.
- [ ] La requête `padel365_matchs_enregistres_total` renvoie une valeur d'au moins 3.
- [ ] Le tableau **Padel365 · RED** affiche des courbes pour le namespace `padel365-dev`.
- [ ] Votre panneau `Matchs enregistrés (5 min) - <prenom>` est enregistré dans le tableau.
