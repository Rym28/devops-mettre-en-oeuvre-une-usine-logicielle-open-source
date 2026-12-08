# Atelier 07 : DevSecOps, qualité et sécurité dans le pipeline

### Objectifs Pédagogiques :
* **Analyser** la qualité du code de l'API avec SonarQube et **interpréter** le Quality Gate.
* **Détecter** une vulnérabilité critique dans une image avec Trivy, puis la **corriger**.
* **Générer** l'inventaire logiciel (SBOM) d'une image et l'**interroger**.
* **Signer** une image avec Cosign, **vérifier** sa signature et **constater** qu'une image remplacée est refusée.
* **Ajouter** l'analyse SonarQube et le scan Trivy au pipeline Jenkins.

> Programme MG7080 : chapitre 8 « DevSecOps » · Objectif 7

<div class="admonition note" markdown>
<p class="admonition-title"><strong>Prérequis et modalités</strong></p>

* **Environnement :** celui de l'[Atelier 00](../00-Installation-Cluster-CloudShell/README.md). Trivy, Cosign et Docker sont prêts sur `bootstrap`.
* **Fournis par le formateur :** votre identifiant GitLab ; votre compte SonarQube, ou directement un **jeton d'analyse** SonarQube (exercice 1, étape 1.1, pour créer le vôtre).
* **Créé à l'Atelier 00 :** votre jeton d'accès GitLab (exercice 1, étape 4).
* Les adresses de l'usine (`$GITLAB_URL`, `$REGISTRE`) ont été enregistrées à l'[Atelier 00](../00-Installation-Cluster-CloudShell/README.md) ; si `echo $GITLAB_URL` n'affiche rien, fermez puis rouvrez le terminal `bootstrap`.
* **Branche de départ :** `pratique-8.1-depart`. Elle contient une dépendance **volontairement vulnérable**.

</div>

---

## Contexte Métier

Depuis l'Atelier 06, un commit suffit pour déployer. La semaine dernière, une bibliothèque contenant une faille connue est partie en production en quatre minutes : personne ne l'avait vue passer. Et quand le client a demandé « êtes-vous concernés par cette faille ? », il a fallu deux jours pour répondre.

L'équipe applique le **shift-left** : chercher les problèmes le plus tôt possible, là où ils coûtent le moins.

```text
Code --SonarQube--> Image --Trivy--> Registre --SBOM + signature--> Déploiement (image vérifiée)
```

| Outil | Question à laquelle il répond |
| :--- | :--- |
| **SonarQube** | Notre code est-il propre, testé, sans défaut évident ? |
| **Trivy** | Nos dépendances et notre image contiennent-elles des failles connues ? |
| **SBOM** | De quoi l'image est-elle faite ? |
| **Cosign** | Cette image est-elle bien la nôtre, sans modification ? |

<div class="admonition tip" markdown>
<p class="admonition-title"><strong>Mode d'emploi</strong></p>

* **C'est vous qui écrivez.** Un tableau vous dit ce qu'il faut obtenir ; les encadrés **« Indice »** vous aident par paliers. Cherchez d'abord. Une commande déjà vue n'est plus donnée : retrouvez-la dans le cours ou avec `--help`.

Remplacez `<prenom>` par votre prénom (minuscules, sans accent). Répondez aux encadrés rouges avant d'ouvrir les « Résultat attendu ».

</div>

---

## Étape 0 : Préparer l'environnement

**À faire :** ouvrez un terminal sur `bootstrap`.

**AWS CloudShell**

```bash
# Ouvre une session SSH sur bootstrap
ssh bootstrap
```

**À faire :** récupérez Padel365 et placez-vous sur la branche de départ.

**Terminal `bootstrap`**

```bash
# Clone Padel365 (si Git répond « already exists », il est déjà cloné : passez à la ligne suivante)
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365
# Entre dans le dépôt
cd ~/padel365
# Récupère les branches à jour
git fetch origin
# Se place sur la branche de départ
git switch pratique-8.1-depart
```

Si `git switch` refuse de changer de branche à cause de fichiers modifiés, supprimez votre copie (`rm -rf ~/padel365`), revenez dans votre dossier personnel (`cd ~`) et recommencez ce bloc.

**À faire :** préparez le nom de votre image et connectez Docker au registre de l'usine.

**Terminal `bootstrap`**

```bash
# Nom complet de votre image
export IMAGE=$REGISTRE/padel365/padel365/api:secu-<prenom>
# Connexion au registre (jeton GitLab comme mot de passe)
docker login $REGISTRE -u <votre identifiant GitLab>
```

**À faire :** construisez l'image de départ ; elle servira à l'exercice 2.

**Terminal `bootstrap`**

```bash
# Construit l'image de l'API
docker build -t $IMAGE api/
```

<details class="warning" markdown>
<summary><strong>Nouveau terminal ?</strong></summary>

Refaites `cd ~/padel365` et l'`export IMAGE=…`.

</details>

---

## Exercice 1 : Analyser le code avec SonarQube

<div class="admonition abstract" markdown>
<p class="admonition-title"><strong>Ce que vous allez comprendre</strong></p>

* SonarQube lit le **code source** et le rapport de tests ; il juge l'ensemble par un **Quality Gate** : passé ou refusé.

</div>

### Étape 1 : Lancer l'analyse

#### 1.1 Obtenir votre jeton SonarQube

SonarQube refuse une analyse anonyme : il faut un **jeton** (*token*), une sorte de mot de passe réservé aux outils. Deux possibilités :

* **Le formateur vous l'a donné** (jeton d'analyse commun à la session) : passez directement à 1.2.
* **Sinon, créez le vôtre**, en une minute :

1. Ouvrez SonarQube dans votre navigateur (l'adresse s'affiche avec `echo $SONAR_URL` sur `bootstrap`) et connectez-vous avec **votre** compte SonarQube (identifiant et mot de passe fournis par le formateur).
2. Cliquez sur votre **avatar** (la lettre en haut à droite), puis sur **My account**.

    ![SonarQube, menu du compte ouvert en haut à droite : My account encadré en rouge](img/atelier07-sonar-jeton-1-menu.png)

3. Dans le menu de gauche, cliquez sur **Security**.

    ![SonarQube, page My account : l'entrée Security du menu de gauche encadrée en rouge](img/atelier07-sonar-jeton-2-security.png)

4. Dans **Generate Tokens** : **Name** `atelier07`, **Type** `Global Analysis Token`, **Expires in** `30 days`, puis cliquez sur **Generate**.

    ![SonarQube, page Security, bloc Generate Tokens rempli : nom atelier07, type Global Analysis Token, expiration 30 days, bouton Generate, encadrés en rouge](img/atelier07-sonar-jeton-3-formulaire.png)

5. **Copiez le jeton tout de suite**, avec le bouton à sa droite : il commence par `sqa_`, et SonarQube ne l'affiche **qu'une seule fois**. Perdu ? Cliquez sur **Revoke** dans la liste, puis recommencez.

    ![SonarQube : message New token atelier07 has been created, le jeton sqa_ (masqué sur la capture) et son bouton de copie encadrés en rouge ; le jeton apparaît dans la liste, type Global, expiration dans 30 jours](img/atelier07-sonar-jeton-4-jeton.png)

Le jeton ne s'écrit jamais dans un fichier ni dans Git : vous allez le ranger dans une variable du terminal.

#### 1.2 Préparer le terminal

**Terminal `bootstrap`**

```bash
# Adresse de SonarQube, enregistrée à l'Atelier 00
export SONAR_HOST_URL=$SONAR_URL
# Range le jeton dans SONAR_TOKEN : collez-le, puis Entrée (rien ne s'affiche, c'est voulu)
read -s SONAR_TOKEN
# Rend le jeton visible pour le conteneur d'analyse
export SONAR_TOKEN
```

#### 1.3 Lancer l'analyse

**Pourquoi un conteneur ?** L'analyse a besoin de Java et de Maven (l'outil qui compile l'API, vu à l'Atelier 04). Ils ne sont pas installés sur `bootstrap` : on **emprunte** un conteneur Maven officiel, qui travaille sur votre dossier `api/`, puis disparaît. Rien à installer.

**Terminal `bootstrap`**

```bash
# Compile, teste (couverture JaCoCo), envoie l'analyse et attend le verdict : une seule commande, sur 4 lignes
docker run --rm -e SONAR_HOST_URL -e SONAR_TOKEN -v "$PWD/api:/src" -v maven-cache:/root/.m2 -w /src \
  maven:3.9-eclipse-temurin-21 \
  mvn -B -q verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.projectKey=padel365-<prenom> -Dsonar.projectName=padel365-<prenom> -Dsonar.qualitygate.wait=true
```

Ne recopiez que `<prenom>` (deux fois). La commande se lit en trois parties :

**Ligne 1 : lancer un conteneur et lui donner ce qu'il faut**

| Morceau | Ce qu'il fait |
| :--- | :--- |
| `docker run --rm` | lance un conteneur, et le supprime (`--rm`) dès qu'il a fini |
| `-e SONAR_HOST_URL -e SONAR_TOKEN` | transmet au conteneur l'adresse de SonarQube et votre jeton (les variables de 1.2) |
| `-v "$PWD/api:/src"` | partage votre dossier `api/` avec le conteneur, qui le voit sous le nom `/src` |
| `-v maven-cache:/root/.m2` | garde les bibliothèques téléchargées par Maven dans un volume : la deuxième analyse est bien plus rapide |
| `-w /src` | le conteneur travaille dans `/src`, c'est-à-dire votre dossier `api/` |
| `\` en fin de ligne | la commande continue à la ligne suivante |

**Ligne 2 : quelle image**

| Morceau | Ce qu'il fait |
| :--- | :--- |
| `maven:3.9-eclipse-temurin-21` | l'image officielle Maven 3.9, avec Java 21 : la même que dans le `Dockerfile` de l'API |

**Lignes 3 et 4 : ce que Maven exécute dans le conteneur**

| Morceau | Ce qu'il fait |
| :--- | :--- |
| `mvn -B -q` | lance Maven, sans questions (`-B`) et en n'affichant que l'essentiel (`-q`) |
| `verify` | compile l'API et lance ses **tests** ; JaCoCo mesure au passage la **couverture** (le pourcentage de code exécuté par les tests) |
| `org.sonarsource…:sonar` | envoie le code et le rapport de tests à SonarQube, pour analyse |
| `-Dsonar.projectKey=padel365-<prenom>` | le **nom unique** de votre projet dans SonarQube : chacun le sien |
| `-Dsonar.projectName=…` | le nom affiché dans l'interface (le même) |
| `-Dsonar.qualitygate.wait=true` | attend le **verdict** du Quality Gate ; s'il est refusé, la commande **échoue**, comme le ferait le pipeline |

Résultat attendu : en une à deux minutes, quelques lignes d'avertissement (`WARNING`, sans importance), puis la commande rend la main **sans ligne `ERROR`**. Le verdict se lit dans SonarQube, à l'étape 2.

### Étape 2 : Lire le rapport

**À faire :** ouvrez SonarQube dans votre navigateur, puis le projet `padel365-<prenom>`.

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Le Quality Gate est-il passé ? Quelle est la couverture de tests ?
2. Combien de problèmes l'onglet **Issues** affiche-t-il ? S'il y en a, choisissez-en un : dans quel fichier, à quelle ligne, et pourquoi est-ce un problème ? S'il n'y en a aucun, le Quality Gate garantit-il pour autant que l'application est sûre ?
3. SonarQube a-t-il signalé la dépendance vulnérable ? Pourquoi ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

![Projet padel365-adam dans SonarQube, onglet Overall Code : Quality Gate Passed, aucun problème ouvert, couverture 54,1 %](img/atelier07-sonarqube-projet.png)

Les chiffres varient selon la version du code et des règles : seul compte le verdict du Quality Gate.

</details>

<details class="tip" markdown>
<summary><strong>Indice : l'analyse échoue</strong></summary>

* `401` / `Not authorized` : jeton erroné ou expiré.
* `429 Too Many Requests` : Maven Central limite le réseau ; patientez quelques minutes et relancez. Passez à l'exercice 2 en attendant.

</details>

### Étape 3 : Ajouter l'analyse au pipeline

Jusqu'ici, vous avez lancé l'analyse à la main. Dans l'usine, c'est **Jenkins** qui la lance à chaque push. Sur la branche de départ, les étapes de sécurité ont été retirées du `Jenkinsfile` : vous les remettez.

**À faire :** ouvrez le `Jenkinsfile` (`micro Jenkinsfile`). Repérez l'étape `stage('Tests')`, puis collez ces deux étapes **juste après elle**, avant `stage('Images')`.

```groovy
    stage('Qualité') {
      steps {
        dir('api') {                     // dans le dossier de l'API
          withSonarQubeEnv('sonar') {    // adresse et jeton de SonarQube, configurés dans Jenkins
            sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'   // envoie l'analyse
          }
        }
      }
    }

    stage('Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {          // n'attend pas plus de 5 minutes
          waitForQualityGate abortPipeline: true     // verdict refusé : le pipeline s'arrête
        }
      }
    }
```

| Ligne | Ce qu'elle fait |
| :--- | :--- |
| `withSonarQubeEnv('sonar')` | fournit l'adresse et le jeton de SonarQube, rangés dans Jenkins : aucun secret dans le `Jenkinsfile` |
| `mvn -B org.sonarsource…:sonar` | la même analyse que votre `docker run` de l'étape 1 ; la clé du projet est dans `pom.xml` |
| `waitForQualityGate abortPipeline: true` | attend le verdict de SonarQube ; s'il est refusé, **le pipeline s'arrête** : l'image n'est ni construite ni publiée |

Enregistrez (`Ctrl+S`), quittez (`Ctrl+Q`), puis vérifiez l'ordre des étapes.

**Terminal `bootstrap`**

```bash
# Liste les étapes du Jenkinsfile, dans l'ordre
grep -n "stage(" Jenkinsfile
```

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

4. Pourquoi placer l'analyse **avant** la construction des images ?

</div>

---

## Exercice 2 : Trouver et corriger une vulnérabilité

<div class="admonition abstract" markdown>
<p class="admonition-title"><strong>Ce que vous allez comprendre</strong></p>

* Votre code peut être parfait et votre image dangereuse : elle contient aussi des bibliothèques et un système.
* Un contrôle n'est utile que s'il **bloque** : c'est le code retour de la commande qui arrête le pipeline.

</div>

### Étape 1 : Scanner l'image

**À faire :** construisez la commande `trivy image` qui analyse `$IMAGE` et respecte ces exigences, puis affichez son code retour.

| Exigence |
| :--- |
| ne chercher que les vulnérabilités (pas les secrets) |
| ne garder que les niveaux élevé et critique |
| ignorer celles qui n'ont pas de correctif |
| **échouer** (code 1) si une vulnérabilité reste |

<details class="tip" markdown>
<summary><strong>Indice : les options</strong></summary>

`trivy image --help` : cherchez `--scanners`, `--severity`, `--ignore-unfixed`, `--exit-code`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : le code retour</strong></summary>

`echo $?`, immédiatement après la commande.

</details>

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Quelle bibliothèque est en cause ? Quel est l'identifiant de la faille (CVE) et sa gravité ?
2. Quelle version est installée ? Laquelle corrige ?
3. Que ferait Jenkins à ce moment-là ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

```text
org.apache.commons:commons-text (app.jar)   CVE-2022-42889   CRITICAL   fixed   1.9   1.10.0
```

La liste peut contenir d'autres failles : la base de Trivy s'enrichit chaque jour.

Dans le terminal, le rapport complet et le code retour :

![Terminal bootstrap : trivy image trouve CVE-2022-42889, CRITICAL, commons-text 1.9 corrigée en 1.10.0 ; echo $? affiche 1](img/atelier07-scan-avant.png)

</details>

### Étape 2 : Corriger

La correction revient à l'équipe de développement : passer `commons-text` de la version `1.9` à la version `1.10.0`, celle que donne la colonne *Fixed Version* du rapport. Elle est fournie, en une commande.

**Terminal `bootstrap`**

```bash
# Monte commons-text en 1.10.0 dans le fichier des dépendances de l'API
sed -i 's#<version>1.9</version>#<version>1.10.0</version>#' api/pom.xml
# Vérifie : la ligne sous commons-text doit indiquer 1.10.0
grep -n -A1 "commons-text" api/pom.xml
```

**À faire :** reconstruisez l'image sous le même nom, relancez votre commande de l'étape 1 et prouvez qu'elle renvoie maintenant `0`.

<details class="tip" markdown>
<summary><strong>Indice : reconstruire</strong></summary>

La commande `docker build` du début de l'atelier (étape 0), avec le même `$IMAGE` : Docker remplace l'ancienne image.

</details>

<details class="tip" markdown>
<summary><strong>Indice : d'autres vulnérabilités restent</strong></summary>

Si elles ne concernent pas `commons-text`, elles ont été publiées depuis la préparation de l'atelier : demandez au formateur. Une exception assumée se consigne dans `.trivyignore`, avec une justification, un responsable et une date de revue.

</details>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

La même commande renvoie maintenant `0` : dans un pipeline, l'étape passerait.

![Terminal bootstrap : pom.xml passé en 1.10.0, image reconstruite, trivy ne trouve plus rien dans app.jar ; echo $? affiche 0](img/atelier07-scan-apres.png)

</details>

### Étape 3 : Ajouter le scan au pipeline

**À faire :** dans le `Jenkinsfile` (`micro Jenkinsfile`), collez cette étape **entre** `stage('Images')` et `stage('Publier')`.

```groovy
    stage('Scan') {
      steps {
        sh '''
          for img in $IMAGE_API $IMAGE_WEB; do
            trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$img"
          done
        '''
      }
    }
```

| Ligne | Ce qu'elle fait |
| :--- | :--- |
| `for img in $IMAGE_API $IMAGE_WEB` | la même commande, pour les deux images construites par l'étape `Images` : l'API, puis le site |
| `trivy image … --exit-code 1` | votre commande de l'étape 1 : une faille élevée ou critique, avec correctif, fait **échouer** la commande |
| `sh ''' … '''` | une commande en échec arrête l'étape, donc le pipeline : `Publier` n'est jamais atteinte |

**À faire :** vérifiez l'ordre des étapes (`grep -n "stage(" Jenkinsfile`), puis comparez votre `Jenkinsfile` à celui de l'équipe.

**Terminal `bootstrap`**

```bash
# Le Jenkinsfile de référence de l'équipe : repérez ses étapes Qualité, Quality Gate et Scan
git show origin/main:Jenkinsfile
```

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

4. Pourquoi le scan doit-il précéder la publication ?
5. Dans l'étape `Scan` de l'équipe, que fait en plus la ligne `trivy fs --scanners secret …` ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

```text
30:    stage('Build') {
36:    stage('Tests') {
45:    stage('Qualité') {
55:    stage('Quality Gate') {
63:    stage('Images') {
70:    stage('Scan') {
80:    stage('Publier') {
92:    stage('Déployer (GitOps)') {
```

Vos numéros de ligne peuvent différer ; seul compte l'ordre : `Tests`, `Qualité`, `Quality Gate`, `Images`, `Scan`, `Publier`.

</details>

---

## Exercice 3 : Inventorier et signer l'image

<div class="admonition abstract" markdown>
<p class="admonition-title"><strong>Ce que vous allez comprendre</strong></p>

* Le **SBOM** répond en une seconde à « sommes-nous concernés par cette faille ? ».
* On signe une **empreinte** (`sha256:…`), jamais un tag : un tag peut être déplacé vers une autre image.

</div>

### Étape 1 : Générer le SBOM

**À faire :** produisez l'inventaire de `$IMAGE` au format CycloneDX dans `sbom.cdx.json`. Puis ouvrez-le avec `micro` et répondez : contient-il `commons-text`, et en quelle version ?

<details class="tip" markdown>
<summary><strong>Indice : générer</strong></summary>

Toujours `trivy image`, avec `--format` et `-o`.

</details>

<details class="tip" markdown>
<summary><strong>Indice : interroger</strong></summary>

Dans `micro`, `Ctrl+F` puis `commons-text` : la ligne `"version"` du même composant suit de près. `Ctrl+Q` pour quitter.

</details>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

![Terminal bootstrap : SBOM CycloneDX généré, 169 composants, commons-text en version 1.10.0](img/atelier07-sbom.png)

</details>

### Étape 2 : Publier et signer

**À faire :** publiez l'image et relevez son empreinte.

**Terminal `bootstrap`**

```bash
# Publie l'image ; la dernière ligne donne son empreinte : digest: sha256:…
docker push $IMAGE
```

**À faire :** rangez la référence **par empreinte** de l'image dans la variable `REF` : l'adresse de l'image, `@`, puis l'empreinte copiée (sans le tag).

**Terminal `bootstrap`**

```bash
# Remplacez sha256:… par l'empreinte affichée par docker push
export REF=$REGISTRE/padel365/padel365/api@sha256:…
# Affiche la référence
echo $REF
```

**À faire :** créez votre paire de clés, puis signez l'image et attachez-lui son SBOM.

**Terminal `bootstrap`**

```bash
# Range le mot de passe de la clé dans COSIGN_PASSWORD : tapez-le, puis Entrée (rien ne s'affiche)
read -s COSIGN_PASSWORD
# Le rend visible pour cosign, qui ne le redemandera pas
export COSIGN_PASSWORD
# Crée cosign.key (privée, à garder) et cosign.pub (publique, à diffuser)
cosign generate-key-pair
# Configuration sans journal public : rien n'est publié hors de l'usine
cosign signing-config create > sans-journal.json
# Signe l'empreinte de l'image
cosign sign --yes --key cosign.key --signing-config sans-journal.json $REF
# Attache le SBOM, lui aussi signé
cosign attest --yes --key cosign.key --signing-config sans-journal.json --type cyclonedx --predicate sbom.cdx.json $REF
```

<div class="admonition warning" markdown>
<p class="admonition-title"><strong>Pourquoi <code>sans-journal.json</code> ?</strong></p>

Par défaut, Cosign inscrit chaque signature dans un journal **public et définitif** (Sigstore). C'est une force pour un logiciel open source, mais une fuite d'information pour un projet interne. Ne versionnez jamais `cosign.key`.

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

Votre empreinte `sha256:…` est différente. Gardez `$REF` : c'est elle que vous vérifierez.

![Terminal bootstrap : image publiée, référence par empreinte sha256, clés Cosign créées, image signée et SBOM attaché](img/atelier07-signer.png)

</details>

### Étape 3 : Vérifier

**À faire :** vérifiez la signature de `$REF` avec la clé **publique**. Comme il n'y a pas de journal public, ajoutez `--insecure-ignore-tlog=true`.

<details class="tip" markdown>
<summary><strong>Indice : la commande</strong></summary>

`cosign verify --help`. La clé passe par `--key`.

</details>

**À faire :** jouez l'attaquant : remplacez l'image derrière **le même tag** par une image différente, publiez-la, puis vérifiez **par le tag** et **par l'empreinte d'origine**.

<details class="tip" markdown>
<summary><strong>Indice : fabriquer une image différente</strong></summary>

`docker build --label attaque=oui` suffit : une étiquette change l'empreinte.

</details>

<div class="admonition question" markdown>
<p class="admonition-title"><strong>À vous de répondre</strong></p>

1. Que répond Cosign pour le tag ? Pour l'empreinte d'origine ? Expliquez.
2. La signature garantit-elle que l'image est sans faille ?
3. Une nouvelle faille touche une bibliothèque. Comment savoir en une minute quelles images de l'entreprise sont concernées ?

</div>

<details class="example" markdown>
<summary><strong>Résultat attendu</strong></summary>

Le tag `secu-<prenom>` désigne maintenant l'image de l'attaquant (nouvelle empreinte, non signée) : Cosign la refuse. L'empreinte d'origine reste signée et vérifiable.

![Terminal bootstrap : signature vérifiée par l'empreinte ; après remplacement de l'image derrière le même tag, la vérification par le tag échoue (no signatures found, code 10) et celle par l'empreinte d'origine réussit (code 0)](img/atelier07-verifier-attaque.png)

</details>

### Étape 4 : Nettoyer

**À faire :** la clé privée ne doit pas rester sur `bootstrap`.

**Terminal `bootstrap`**

```bash
# Supprime les clés, le SBOM et la configuration de signature
rm -f cosign.key cosign.pub sbom.cdx.json sans-journal.json
# Oublie les mots de passe du terminal
unset SONAR_TOKEN COSIGN_PASSWORD
```

---

## À retenir

* **Shift-left** : plus un défaut est trouvé tôt, moins il coûte.
* SonarQube juge **votre code** ; Trivy juge **ce que vous embarquez** (bibliothèques, système).
* Un contrôle qui ne renvoie pas d'erreur ne protège pas : `--exit-code 1`, Quality Gate bloquant.
* Le **SBOM** dit de quoi l'image est faite ; la **signature** dit d'où elle vient. Aucun des deux ne remplace l'autre.
* On signe et on déploie une **empreinte**, pas un tag.

Le pipeline ne laisse plus passer une faille connue. Mais une fois l'application en production, personne ne voit si elle répond lentement ou renvoie des erreurs. L'Atelier 08 lui donne des yeux : l'**observabilité**.

---

## Critères de Validation (Checklist)

- [ ] Le projet `padel365-<prenom>` existe dans SonarQube, avec un verdict de Quality Gate.
- [ ] Le premier scan Trivy renvoie `1` et cite `CVE-2022-42889` ; après correction, elle a disparu.
- [ ] Le SBOM contient `commons-text` en version corrigée `1.10.0`.
- [ ] `cosign verify` réussit sur l'empreinte signée et échoue (`no signatures found`) sur le tag remplacé.
- [ ] Votre `Jenkinsfile` contient les étapes `Qualité`, `Quality Gate` (après `Tests`) et `Scan` (entre `Images` et `Publier`).
