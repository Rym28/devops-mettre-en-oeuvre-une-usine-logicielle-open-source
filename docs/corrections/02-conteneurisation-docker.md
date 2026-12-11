# Corrigé — Atelier 02 : Conteneuriser Padel365 avec Docker

> Corrigé de l'[énoncé de l'atelier](../labs/02-conteneurisation-docker.md). Chapitre 3 du programme MG7080, objectif 3.

## Ce que le stagiaire doit trouver

Le stagiaire écrit lui-même ; aider en renvoyant à l'indice, à la référence Docker ou à `--help`, jamais à la solution. L'énoncé ne donne une commande qu'à sa première apparition. Version retenue le 5 décembre 2026 : **aucune compétence de développeur requise, ni du stagiaire (profil ops) ni du formateur**.

1. Encadré « Comprendre l'application » (schéma code source → Maven + JDK → JAR → JRE, glossaire avec équivalents ops, analogie : Maven et JDK = la cuisine, JAR = le plat, JRE = le micro-ondes) et fiche de l'application. **Présenter l'encadré à l'oral avant de lancer l'atelier** (groupe de 3 : pas de binômes, le formateur passe voir chacun).
2. `api/Dockerfile.simple` est **fourni** (branche de départ) : le stagiaire le lit, ligne à ligne en regard de la fiche, pendant qu'il se construit.
3. Le Dockerfile multi-stage et `compose.yaml` sont des **squelettes** dans l'énoncé. Tout ce qui touche à Java (commandes Maven, chemin du JAR, utilisateur Alpine) est déjà écrit : le stagiaire complète les deux images (`FROM ???`) et écrit trois instructions simples d'après la fiche : `COPY --from=build …`, `USER 10001`, `EXPOSE 8080`. `HEALTHCHECK` et `ENTRYPOINT` sont fournis.

**Exercice 1, étape 1** : 1. Construire : JDK, Maven, la commande `mvn`. Exécuter : un JRE et le JAR. 2. Ni Maven ni JDK : un JRE suffit. C'est l'idée du multi-stage. Aucune question ne porte sur le code ou sur Java (choix du 5 décembre 2026).

**Exercice 1, étape 2** : 1. `RUN` s'exécute une fois, pendant `docker build`, et son résultat est enregistré dans l'image ; `CMD` s'exécute à chaque démarrage d'un conteneur. 2. `FROM maven…` (Maven et JDK), `COPY . .` (les sources) et `RUN mvn…` : inutiles en production, ils resteront pourtant dans l'image.

**Lignes attendues** : `FROM maven:3.9-eclipse-temurin-21 AS build`, `FROM eclipse-temurin:21-jre-alpine`, `COPY --from=build /src/target/padel365-api.jar app.jar`, `USER 10001`, `EXPOSE 8080`.

**Erreurs fréquentes** : `COPY target/padel365-api.jar app.jar` sans `--from=build` (`not found` : `.dockerignore` exclut `target/`, et le JAR est dans l'étape de construction) ; `COPY --from=maven…` au lieu du nom d'étape `build` ; `USER app` au lieu de `10001` (accepté par Docker, mais Kubernetes ne pourra pas vérifier `runAsNonRoot` à l'Atelier 03 : exiger l'UID) ; `COPY` placé après `USER` (fonctionne aussi, l'ordre du squelette est le plus lisible).

Les solutions ci-dessous sont celles de la branche `main` de Padel365.

**`api/.dockerignore`**

```text
target/
.git
.idea
*.iml
.vscode
.env
Dockerfile*
```

**`api/Dockerfile`** (la ligne `RUN apk upgrade --no-cache` de `main` n'est pas demandée : elle sert à l'Atelier 07)

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q package -DskipTests

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
COPY --from=build /src/target/padel365-api.jar app.jar
USER 10001
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s   CMD wget -qO- http://127.0.0.1:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]
```

**Services `api` et `web` de `compose.yaml`** (les variables `PADEL365_DEMO_*` de `main` servent à l'Atelier 08, non demandées ici)

```yaml
  api:
    build: ./api
    image: padel365/api:dev
    depends_on:
      db: { condition: service_healthy }
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/padel365
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    ports:
      - "8081:8080"

  web:
    build: ./web
    image: padel365/web:dev
    depends_on: [api]
    environment:
      API_URL: http://api:8080
    ports:
      - "8080:8080"
```

**Commandes à retrouver**

| Étape | Commande attendue |
| :--- | :--- |
| Ex. 2, étape 2 : construire | `docker build -t padel365/api:dev api` |
| Ex. 2, étape 2 : comparer | `docker images padel365/api` |
| Ex. 2, étape 2 : couches | `docker history padel365/api:dev` (ou `docker image history`) |
| Ex. 2, étape 3 : cache | `echo "// essai du cache" >> api/src/main/java/fr/padel365/version/VersionController.java`, puis `docker build -t padel365/api:dev api` |
| Ex. 4, étape 3 : sans volume | `docker compose down -v`, `docker compose up -d`, puis `curl localhost:8080/api/matchs/13` une fois l'API `healthy` |
| Ex. 4, étape 4 : nettoyer | `docker compose down -v` |

Les commandes de l'exercice 3 (`docker run`, `docker ps -a`, `docker logs`, `docker rm`) et `docker compose exec api id` (exercice 4) sont **données** dans l'énoncé : première apparition.

**Erreurs fréquentes à anticiper** : `COPY src .` au lieu de `COPY src ./src` (le build Maven ne trouve pas les sources) ; `ENTRYPOINT java -jar …` au format shell (accepté, mais le format exec est demandé) ; `depends_on: [db]` sans `condition` (l'API démarre avant la base et redémarre en boucle) ; mauvaise indentation des services sous `services:` (`docker compose config` la signale).

## Fichiers attendus en fin d'atelier

`api/Dockerfile` et `compose.yaml` identiques à ceux de `main` (le Dockerfile complet figure dans l'indice replié de l'énoncé).

## Réponses attendues

**Exercice 2, étape 2** (mesuré sur `bootstrap` le 4 décembre 2026 : `simple` 1,13 Go, `dev` 417 Mo)

1. Rapport de 2,7. Le JDK, Maven, les bibliothèques téléchargées (`.m2`), les sources et `target/` : tout ce qui sert à construire reste dans l'étape `build`, qui n'est pas livrée.
2. Moins de stockage dans le registre, moins de transfert réseau à chaque déploiement (×10 serveurs, ×chaque version), démarrage plus rapide des nouveaux nœuds, moins de transfert facturé ; et moins de logiciels donc moins de vulnérabilités à corriger (Atelier 07, Trivy).

**Exercice 2, étape 3**

1. `WORKDIR /src`, `COPY pom.xml .`, `RUN mvn … dependency:go-offline` (et côté exécution `WORKDIR /app`, `RUN addgroup…`) sont `CACHED` (vérifié). `COPY src ./src` est rejouée parce que le contenu de `src` a changé : le cache est invalidé à partir de la première couche dont l'entrée change, et toutes les suivantes sont rejouées.
2. La couche `COPY . .` changerait à chaque modification du code : toutes les couches suivantes, dont le téléchargement des bibliothèques, seraient rejouées à chaque construction.
3. Une modification du `pom.xml` (ou un `--no-cache`, ou un changement de l'image de base).

**Exercice 3** : pas de question. L'API démarre, ne trouve pas PostgreSQL (`Connection refused`) et s'arrête (`Exited (1)`) : c'est la transition vers Compose.

**Exercice 4, étape 2**

1. Le service `db` de `compose.yaml` : Compose crée un réseau pour le projet, où chaque service est joignable par son nom.
2. L'API : le frontend (Nginx du conteneur `web`) relaie `/api/` vers `http://api:8080` (fichier `web/nginx/default.conf.template`).
3. L'utilisateur `app` (`uid=10001`), pas root : si l'application est attaquée, l'attaquant n'a pas les droits root. À l'oral, on peut ajouter que l'image `simple`, sans `USER`, tourne en root, et que Kubernetes peut refuser un conteneur root (`runAsNonRoot`, Atelier 03).

**Exercice 4, étape 3**

1. PostgreSQL écrit dans `/var/lib/postgresql/data`, monté sur le volume nommé `pgdata` : le volume vit indépendamment des conteneurs, `down` ne le supprime pas.
2. `-v` supprime les volumes nommés du projet. Utile pour repartir de zéro en développement ou en test ; jamais sur un environnement dont les données comptent.
3. Elles seraient perdues : la couche d'écriture est supprimée avec le conteneur, et une mise à jour d'image impose de recréer le conteneur.

## Points de vigilance

* **Exercice 3 : `api-seule` encore `Up`** dans les premières secondes : l'API n'a pas fini d'échouer ; relancer `docker ps -a` quelques secondes plus tard. **`docker rm` refusé** (conteneur encore en marche) : `docker rm -f api-seule`.
* **Exercice 3 : port 8081 déjà pris** au `docker compose up` de l'exercice 4 : le conteneur `api-seule` n'a pas été supprimé (`docker rm -f api-seule`).
* **Erreur `DB_PASSWORD` non défini** au `docker compose up` : `.env` n'a pas été créé (`cp .env.example .env`).
* **L'API reste `health: starting`** pendant 20 à 40 s (démarrage Spring + Flyway) : relancer `docker compose ps`.
* **`curl localhost:8081/api/version` répond, `localhost:8080` non** (signalé en session le 10 décembre 2026) : `API_URL` du service `web` faux, presque toujours `http://api:8081` (port publié sur `bootstrap` au lieu du port du conteneur) ou `http://localhost:8081` ; Nginx renvoie `502 Bad Gateway`, `docker compose logs web` montre `upstream: "http://…:8081/…"`. Attendu : `API_URL: http://api:8080`, puis `docker compose up -d`. Si `API_URL` est juste : l'API a été recréée après `web` (Nginx résout `api` une seule fois, au démarrage, et garde l'ancienne adresse) → `docker compose restart web`. Autre cause, passagère : `curl` lancé avant que l'API soit `healthy`. Indice ajouté à l'énoncé (exercice Compose, étape 2).
* **Port 8080 déjà pris** sur `bootstrap` (tunnel de l'Atelier 00, autre application) : `docker compose ps` montre le service `web` en erreur ; libérer le port ou changer la publication en `"8088:8080"`.
* **Numéro du match** : `13` sur une base neuve (12 matchs de démonstration). Un stagiaire qui a déjà enregistré un match obtient `14` ou plus : il relit **son** numéro. Après `down -v`, la relecture répond `404` avec `"detail":"Match 13 introuvable"`.
* **Journal de `api-seule`** : long ; faire défiler jusqu'à `Application run failed`, puis `Caused by: … Connection refused`.
* **`web` reste `unhealthy`** alors que l'application répond : image construite depuis une branche antérieure au 5 décembre 2026, dont le `HEALTHCHECK` interrogeait `localhost` (résolu en `::1`, où Nginx n'écoute pas). Corrigé dans Padel365 (`127.0.0.1`) : republier les branches (fiche de l'Atelier 00).
* **`api` affiche `Up` sans `(healthy)`** : le stagiaire a oublié la spécification 10 (`HEALTHCHECK`).
