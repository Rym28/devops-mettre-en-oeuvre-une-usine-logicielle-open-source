# Corrigé — Atelier 04 : Intégration continue avec Jenkins

> Corrigé de l'[énoncé de l'atelier](../labs/04-integration-continue-jenkins.md). Chapitre 5 du programme MG7080, objectif 4.

## Ce que fait le stagiaire

* **Tout est fourni** : le pipeline minimal, les étapes `Build`, `Tests`, `Image` et `Publier`, le bloc `environment` et le bloc final `post`. Le stagiaire recopie chaque bloc à sa place, commite, pousse et observe Jenkins. Rien n'est à trouver.
* L'effort porte sur la **structure** du `Jenkinsfile` (où placer chaque bloc) et sur la **lecture** de Jenkins : déclenchement par le webhook, journal, page **Tests**, artefact, image dans le registre.
* Solution : [solution/Jenkinsfile](#annexe-fichiers-de-la-solution), identique à l'annexe de l'énoncé (prénom `lea`).

## Corrigé, exercice par exercice

Pour chaque étape : les commandes, puis les réponses aux questions.

### Étape 0 : préparer votre branche

```bash
ssh bootstrap
git clone "$GITLAB_URL/padel365/padel365.git" ~/padel365-ci
cd ~/padel365-ci
git switch pratique-5.1-depart
git switch -c feature/ci-<prenom>
ls
```

Pas de `Jenkinsfile` dans la liste.

### Exercice 1 : un premier pipeline

**Étape 1 : écrire le pipeline minimal**

```bash
micro Jenkinsfile        # recopier le pipeline de l'énoncé, <prenom> remplacé
```

**Étape 2 : pousser et observer**

```bash
git add Jenkinsfile
git commit -m "ci: pipeline minimal"
git push -u origin feature/ci-<prenom>
```

Dans Jenkins : job `padel365` → branche `feature/ci-<prenom>` → build `#1` → **Console Output** : message de l'étape `Outils`, versions de Java, Maven et Docker, `Finished: SUCCESS`.

1. Le push : GitLab a appelé le webhook de Jenkins, qui a scanné les branches, découvert `feature/ci-<prenom>` (nouvelle ou modifiée) et lancé son build.
2. `feature/ci-<prenom>` : la variable `BRANCH_NAME` est fournie par le job *Multibranch Pipeline*, qui crée un sous-job par branche.
3. Dans le dépôt, à la racine de la branche : le pipeline est versionné, relu en Merge Request et propre à chaque branche, comme le code (Pipeline as Code).

### Exercice 2 : compiler et tester à chaque push

Les deux étapes sont données dans l'énoncé : le stagiaire les recopie après `Outils`.

```bash
git commit -am "ci: build et tests"
git push
```

Page du build → **Tests** : 13 tests, aucun échec.

1. 13 tests : 10 dans `ScoreTest` (dont les cas paramétrés), 1 dans `ClassementServiceTest`, 2 dans `VersionControllerTest`.
2. Les tests sont lancés à l'étape suivante (`mvn verify`) : une étape = une responsabilité, et le journal montre clairement si c'est la compilation ou les tests qui échouent.

### Exercice 3 : construire et publier l'image

**Étape 1 : nommer l'image** : bloc `environment` fourni, recopié après `agent` avec le prénom du stagiaire. Erreur fréquente : bloc collé dans `stages` au lieu d'être au même niveau que `agent`.

**Étapes 2 et 3 : construire et publier l'image** : les étapes `Image` (`docker build -t $IMAGE_API api/`) et `Publier` (`docker push $IMAGE_API` dans le bloc `withCredentials`) sont données, comme le bloc final `post`. Puis :

```bash
git commit -am "ci: image et publication"
git push
```

Journal attendu : `Login Succeeded` (la ligne `echo ****` montre le mot de passe masqué), puis `ci-<prenom>-<8 caractères>: digest: sha256:…`, `Archiving artifacts`, `Finished: SUCCESS`. Fichier complet : [solution/Jenkinsfile](#annexe-fichiers-de-la-solution).

**Étape 4 : vérifier l'image publiée**

```bash
docker login $REGISTRE
docker pull $REGISTRE/padel365/padel365/api:ci-<prenom>-<8 premiers caractères du commit>
git log -1
```

1. Les 8 caractères à la fin du tag (`ci-<prenom>-29ea1604`) sont les 8 premiers de l'identifiant du commit (`commit 29ea1604…`). L'image est donc reliée à un commit précis : en cas de problème, `git show 29ea1604` (ou la page du commit dans GitLab) montre le code exact qui l'a produite.
2. Non : on ne voit que le nom `registry` (`credentialsId: 'registry'`). Le vrai mot de passe (le jeton du compte `jenkins-registre`) est rangé, chiffré, dans les credentials Jenkins ; `withCredentials` le prête le temps de l'étape et Jenkins le remplace par `****` dans le journal.
3. `padel365-api.jar`, le JAR de l'API : le fichier exact produit par ce build, téléchargeable depuis Jenkins (pour un test, une analyse ou un déploiement hors conteneur), sans avoir à le reconstruire.

Le `Jenkinsfile` de `main` est le pipeline complet (Qualité, Quality Gate, Scan, SBOM et signature, Déployer) : il sert aux Ateliers 06 et 07. Ses étapes `Publier` et suivantes ne s'exécutent que sur `main`.

## Points de vigilance

* **Le webhook ne déclenche rien** : vérifier dans GitLab (*Settings* → *Webhooks* → *Recent events*) le code de réponse de Jenkins, puis l'URL et le jeton. En secours, le stagiaire peut lancer un scan depuis la page du job.
* **`docker push` refusé (`denied`)** : credential `registry` sans droit d'écriture, ou image hors du projet (`<registre>/padel365/api` au lieu de `<registre>/padel365/padel365/api`).
* **`No such DSL method 'junit'`** ou **`withCredentials`** : plugin JUnit ou Credentials Binding absent.
* **Erreur de syntaxe du `Jenkinsfile`** (accolade manquante après les ajouts successifs) : le build échoue immédiatement avec `WorkflowScript: … expecting '}'` ; faire relire la structure `pipeline { agent … environment { … } stages { … } post { … } }`.
* **Bloc fourni mal recopié** (`environment` dans `stages`, `post` final avant l'accolade de `stages`) : faire comparer avec l'annexe « `Jenkinsfile` complet » de l'énoncé.

## Annexe : fichiers de la solution

### `solution/Jenkinsfile`

````groovy
pipeline {
  agent { label 'docker' }

  environment {
    REGISTRY_HOST = "${env.PADEL365_REGISTRY_HOST}"
    TAG           = "ci-lea-${env.GIT_COMMIT.take(8)}"
    IMAGE_API     = "${REGISTRY_HOST}/padel365/padel365/api:${TAG}"
  }

  stages {
    stage('Outils') {
      steps {
        echo "Pipeline de lea, branche ${env.BRANCH_NAME}"
        sh 'java -version && mvn -v && docker --version'
      }
    }
    stage('Build') {
      steps {
        dir('api') { sh 'mvn -B package -DskipTests' }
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
    stage('Image') {
      steps {
        sh 'docker build -t $IMAGE_API api/'
      }
    }
    stage('Publier') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'registry',
            usernameVariable: 'U', passwordVariable: 'P')]) {
          sh 'echo $P | docker login $REGISTRY_HOST -u $U --password-stdin'
          sh 'docker push $IMAGE_API'
        }
      }
    }
  }

  post {
    success { archiveArtifacts 'api/target/padel365-api.jar' }
    always  { sh 'docker logout $REGISTRY_HOST' }
  }
}
````

