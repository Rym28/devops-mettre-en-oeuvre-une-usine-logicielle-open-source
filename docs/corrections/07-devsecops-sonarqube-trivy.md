# Corrigé — Atelier 07 : DevSecOps

> Corrigé de l'[énoncé de l'atelier](../labs/07-devsecops-sonarqube-trivy.md). Chapitre 8 du programme MG7080, objectif 7.

L'atelier couvre les cinq **mises en situation** du programme :

| Mise en situation (programme) | Où dans l'atelier |
| :--- | :--- |
| Ajouter une étape d'analyse SonarQube au pipeline | Exercice 1, étape 1 (`Qualité`, `Quality Gate`) |
| Intégrer une analyse Trivy de l'image conteneurisée | Exercice 1, étape 1 (`Scan`) ; exercice 2, étape 1 |
| Examiner les rapports et corriger un défaut identifié | Exercice 1, étape 2 ; exercice 2, étape 2 |
| Générer un SBOM de l'application | Exercice 3, étape 1 |
| Signer l'image du conteneur avec Cosign | Exercice 3, étapes 2 et 3 |

En résumé : les trois étapes de contrôle sont collées d'un coup, le pipeline échoue sur la faille, le stagiaire la trouve et la corrige, puis inventorie et signe l'image.

## Corrigé, exercice par exercice

### Étape 0 : préparer l'environnement

```bash
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365-secu   # dossier à part : ~/padel365 (Atelier 05, état OpenTofu) intact
cd ~/padel365-secu && git switch pratique-8.1-depart
grep -n -A1 "commons-text" api/pom.xml                            # 68 commons-text / 69 1.9
export IMAGE=$REGISTRE/padel365/padel365/api:secu-<prenom>
docker login $REGISTRE                                            # identifiants déjà enregistrés : Login Succeeded
```

### Exercice 1 : ajouter les contrôles, le pipeline échoue

**Étape 1** : `Qualité` et `Quality Gate` collées après `Tests`, `Scan` entre `Images` et `Publier`. Ordre attendu : `Build`, `Tests`, `Qualité`, `Quality Gate`, `Images`, `Scan`, `Publier`, `Déployer (GitOps)`.

*À expliquer si un stagiaire s'étonne de « Passed » :* le Quality Gate *Sonar way* a 4 conditions, **toutes sur le code nouveau** (0 nouveau problème, couverture ≥ 80 %, duplication ≤ 3 %, points sensibles revus). À la première analyse, il n'y a pas de « code nouveau » : verdict **Passed** (« Clean as You Code »). Couverture observée : 54,1 %.

**Étape 2** : branche `feature/ci-secu-<prenom>`, push → build **#1** : `Quality gate is 'OK'` ; `(Scan)` : `commons-text … CVE-2022-42889 … CRITICAL … 1.9 … 1.10.0` ; `ERROR: script returned exit code 1` ; `Stage "Publier" skipped due to earlier failure(s)` ; `Finished: FAILURE`.

1. À **`Scan`**. Le Quality Gate est passé parce que SonarQube juge **le code écrit par l'équipe**, qui est correct ; la faille est dans une **bibliothèque**.
2. **Non.** SonarQube **Community Build** (26.10) n'analyse pas les failles connues des bibliothèques (*SCA*, réservée aux éditions payantes). D'où Trivy. Autres limites à citer : une seule branche analysée, pas de rapports de conformité (OWASP, PCI).
3. **Non.** Preuve : `Stage "Publier" skipped due to earlier failure(s)`.

**Si ça bloque :** ordre des étapes faux → blocs mal placés ou accolade perdue : `micro Jenkinsfile`. Branche absente de Jenkins → nom sans le préfixe `feature/ci-` ; attendre une minute. `No plugin found for prefix 'sonar'` → ancienne ligne `mvn sonar:sonar` : nom complet du plugin. Pas de compte Jenkins → le formateur montre la console sur son écran.

### Exercice 2 : trouver et corriger

**Étape 1** : `trivy image --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $IMAGE` → `commons-text (app.jar)`, **CVE-2022-42889** (« Text4Shell », exécution de code à distance), **CRITICAL**, 1.9 → 1.10.0 ; `echo $?` → `1`.

**Étape 2** : `sed` en 1.10.0, rebuild, rescan → `0`. Commit, `git push` → build **#2** vert ; page de la branche « Quality Gate **Passed** » ; console : `Scan` à `0` pour `api` et `web`, `Stage "Publier" skipped due to when conditional`, `Finished: SUCCESS`.

1. **Jenkins**, déclenché par chaque **push** (webhook GitLab), qui exécute le `Jenkinsfile` de la branche.
2. Build #1 : sautée **à cause de l'échec** de `Scan`. Build #2 : sautée **par règle** (`when { branch 'main' }`) : une branche `feature/` vérifie, elle ne livre pas.

D'autres failles que `commons-text` → publiées depuis la préparation : décider ensemble (monter la version, ou exception documentée dans `.trivyignore`).

**Si ça bloque :** rescan encore à `1` → `docker build` oublié, ou `sed` sans effet (`grep -n -A1 commons-text api/pom.xml`). Build #2 rouge à `Scan` → `pom.xml` non commité (`git show HEAD:api/pom.xml`).

### Exercice 3 : SBOM et Cosign

Tout se fait dans `~/signature` : clés et SBOM hors du dépôt, impossibles à commiter.

1. SBOM : ~170 composants (168 le 8 décembre 2026), `commons-text` **1.10.0** : la correction est bien **dans l'image**.
2. Question `jackson-databind` : `grep -A1 '"name": "jackson-databind"' sbom.cdx.json` ; rien → non concerné ; une ligne `"version"` → concerné dans cette version.
3. Signature : `cosign verify` → `WARNING: Skipping tlog verification…` (normal, aucun journal public), `The following checks were performed…`, code `0`.
4. **Non** : la signature garantit l'**origine** et l'**intégrité**, pas l'absence de faille (rôle de Trivy).
5. Un tag est une étiquette déplaçable ; l'empreinte est calculée sur le contenu.

*Bonus attaquant :* par le tag → `no signatures found`, code 10 ; par l'empreinte d'origine → code 0. **Après le bonus, le tag `secu-<prenom>` désigne l'image de l'attaquant** : sans conséquence (tag propre au stagiaire, jamais déployé), mais à dire.

**Si ça bloque :** `blob unknown to registry` au `docker push` → `bootstrap` installé avant le 5 décembre 2026 : `echo BUILDX_NO_DEFAULT_ATTESTATIONS=1 | sudo tee -a /etc/environment`, puis rouvrir `ssh bootstrap`. `REF` vide → recopier l'empreinte de la **dernière** ligne de `docker push`, sans le tag. Cosign redemande un mot de passe → `export COSIGN_PASSWORD` oublié.

**Nettoyage :** `cd ~ && rm -rf ~/signature ; unset COSIGN_PASSWORD`. Dans l'usine, la clé est dans les credentials Jenkins (`cosign-key`, `cosign-pass`).

## Annexe : fichiers de la solution

### `solution/Jenkinsfile`

````groovy
// Pipeline complet de Padel365 (chapitres 5, 7 et 8)
// Credentials Jenkins attendus :
//   registry     (utilisateur + mot de passe)  registre GitLab
//   gitops       (utilisateur + jeton)         écriture sur le dépôt padel365-gitops
//   cosign-key   (fichier secret)              clé privée Cosign
//   cosign-pass  (texte secret)                mot de passe de la clé Cosign
// Serveur SonarQube déclaré dans Jenkins sous le nom « sonar ».
// Adresses de l'usine : variables globales Jenkins PADEL365_REGISTRY_HOST et PADEL365_GITLAB_HOST
// (Administrer Jenkins → System → Propriétés globales) ; à défaut, registry.local et gitlab.local.
pipeline {
  agent { label 'docker' }

  options {
    timeout(time: 30, unit: 'MINUTES')
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    REGISTRY_HOST = "${env.PADEL365_REGISTRY_HOST ?: 'registry.local'}"
    GITLAB_HOST   = "${env.PADEL365_GITLAB_HOST ?: 'gitlab.local'}"
    // registre GitLab : les images se rangent sous le projet (groupe/projet/image)
    REGISTRY  = "${REGISTRY_HOST}/padel365/padel365"
    TAG       = "${env.GIT_COMMIT.take(8)}"
    IMAGE_API = "${REGISTRY}/api:${TAG}"
    IMAGE_WEB = "${REGISTRY}/web:${TAG}"
  }

  stages {
    stage('Build') {
      steps {
        dir('api') { sh 'mvn -B -DskipTests package' }
      }
    }

    stage('Tests') {
      steps {
        dir('api') { sh 'mvn -B verify' }
      }
      post {
        always { junit 'api/target/surefire-reports/*.xml' }
      }
    }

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

    stage('Images') {
      steps {
        sh 'docker build -t $IMAGE_API api/'
        sh 'docker build -t $IMAGE_WEB web/'
      }
    }

    stage('Scan') {
      steps {
        sh '''
          for img in $IMAGE_API $IMAGE_WEB; do
            trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$img"
          done
        '''
      }
    }

    stage('Publier') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'registry',
            usernameVariable: 'U', passwordVariable: 'P')]) {
          // guillemets simples : le secret n'est jamais interpolé par Groovy
          sh 'echo $P | docker login $REGISTRY_HOST -u $U --password-stdin'
          sh 'docker push $IMAGE_API && docker push $IMAGE_WEB'
        }
      }
    }

    stage('Déployer (GitOps)') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'gitops',
            usernameVariable: 'U', passwordVariable: 'T')]) {
          sh '''
            rm -rf gitops
            git clone https://$U:$T@$GITLAB_HOST/padel365/gitops.git
            cd gitops
            git config user.name jenkins
            git config user.email ci@padel365.local
            yq -i '.api.image.tag = strenv(TAG) | .web.image.tag = strenv(TAG)' \
              charts/padel365/values-dev.yaml
            git commit -am "deploy: padel365 $TAG"
            git push
          '''
        }
      }
    }
  }

  post {
    always  { sh 'docker logout $REGISTRY_HOST || true' }
    failure { echo "Échec du build ${env.BUILD_NUMBER} : voir les étapes en rouge" }
  }
}
````

