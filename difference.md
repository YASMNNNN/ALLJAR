# Comparaison des Dockerfiles — invoice-service

## Les deux Dockerfiles côte à côte

### Dockerfile original (`services/invoice-service/Dockerfile`)

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21 AS build
LABEL maintainer="Yesmine GRASSA <yasmineg432@gmail.com>"

WORKDIR /app
COPY pom.xml .
COPY src src
RUN mvn -DskipTests package

FROM eclipse-temurin:21-jre-alpine

WORKDIR /app
COPY --from=build /app/target/*.jar /app/app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

### Dockerfile ALLJAR (`ALLJAR/invoice-service/Dockerfile`)

```dockerfile
FROM eclipse-temurin:21-jre-alpine
LABEL maintainer="Yesmine GRASSA <yasmineg432@gmail.com>"

RUN apk add --no-cache curl && rm -rf /var/cache/apk/*

RUN addgroup -S spring && adduser -S spring -G spring

WORKDIR /app

COPY invoice-service-0.0.1-SNAPSHOT.jar app.jar

RUN chown spring:spring app.jar

USER spring:spring

EXPOSE 8082

HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8082/actuator/health || exit 1

ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"

ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

---

## Tableau comparatif

| Critère | Dockerfile original | Dockerfile ALLJAR |
|---|---|---|
| **Étapes de build** | 2 (multi-stage : build + runtime) | 1 (runtime seulement) |
| **Compilation dans Docker** | Oui — Maven compile le code source | Non — JAR déjà compilé |
| **Image de base build** | `maven:3.9.9-eclipse-temurin-21` (~500 Mo) | — |
| **Image de base runtime** | `eclipse-temurin:21-jre-alpine` (~90 Mo) | `eclipse-temurin:21-jre-alpine` (~90 Mo) |
| **Taille de l'image finale** | ~90 Mo (grâce au multi-stage) | ~90 Mo |
| **Utilisateur non-root** | Non — tourne en root | Oui — utilisateur `spring` |
| **Healthcheck** | Non | Oui (`/actuator/health`) |
| **Options JVM (mémoire)** | Non | Oui (`UseContainerSupport`, `MaxRAMPercentage`) |
| **Port exposé** | 8080 (incorrect pour invoice) | 8082 (correct) |
| **Temps de build** | Long — télécharge Maven + dépendances | Rapide — copie le JAR directement |
| **Cache des dépendances Maven** | Non optimisé | Sans objet |
| **Surcharge de JAVA_OPTS** | Impossible sans modifier le Dockerfile | Oui — variable d'environnement |

---

## Analyse détaillée des différences

### 1. Compilation dans Docker vs JAR pré-compilé

**Original** : Maven compile le code source à l'intérieur du conteneur à chaque `docker build`.

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21 AS build   # image ~500 Mo
RUN mvn -DskipTests package                      # compile à chaque build
```

**ALLJAR** : le JAR est déjà compilé (par le pipeline CI ou en local). Docker se contente de le copier.

```dockerfile
COPY invoice-service-0.0.1-SNAPSHOT.jar app.jar  # copie directe
```

> Le Dockerfile original recompile le projet à chaque `docker build`, ce qui est lent et duplique le travail déjà fait par Maven. L'approche ALLJAR est plus rapide car elle suppose que la compilation est une étape séparée (CI/CD ou `mvn package` local).

---

### 2. Sécurité — utilisateur non-root

**Original** : aucun utilisateur défini, le processus Java tourne en **root** dans le conteneur. C'est une mauvaise pratique : si un attaquant exploite une faille dans l'application, il obtient les droits root sur le conteneur.

**ALLJAR** : création et utilisation d'un utilisateur système dédié.

```dockerfile
RUN addgroup -S spring && adduser -S spring -G spring
RUN chown spring:spring app.jar
USER spring:spring
```

> Principe du moindre privilège : un processus ne doit avoir que les droits dont il a besoin. Le Dockerfile ALLJAR respecte ce principe, le Dockerfile original ne le respecte pas.

---

### 3. Healthcheck

**Original** : aucun healthcheck. Docker ne sait pas si le service a réellement démarré correctement.

**ALLJAR** : healthcheck intégré qui interroge l'endpoint Spring Boot Actuator.

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8082/actuator/health || exit 1
```

> Sans healthcheck, `docker-compose` et Kubernetes considèrent le conteneur comme sain dès qu'il démarre, même si l'application plante au démarrage. Le healthcheck permet une détection automatique des pannes et un redémarrage automatique.

---

### 4. Options JVM adaptées aux conteneurs

**Original** : aucune option JVM. Par défaut, le JVM calcule le heap en fonction de la RAM de la **machine hôte**, et non des limites du conteneur. Si le conteneur a une limite de 512 Mo mais que l'hôte a 16 Go, le JVM peut allouer plusieurs gigaoctets et déclencher un OOMKill brutal.

**ALLJAR** : options JVM adaptées aux conteneurs.

```dockerfile
ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

- `UseContainerSupport` : le JVM lit les limites mémoire des cgroups (Docker/Kubernetes) plutôt que la RAM hôte.
- `MaxRAMPercentage=75.0` : le heap est limité à 75 % de la RAM du conteneur.
- `JAVA_OPTS` est une variable d'environnement : on peut la surcharger au démarrage sans reconstruire l'image.

---

### 5. Port exposé

**Original** : expose le port `8080`, qui est le port par défaut de Spring Boot mais **pas le port réel** d'`invoice-service` (configuré à `8082` dans `application.yml`).

**ALLJAR** : expose le port correct `8082`, lu directement depuis la configuration du service.

> Un port `EXPOSE` incorrect n'empêche pas le conteneur de fonctionner, mais il induit en erreur les développeurs et les outils d'orchestration.

---

## Lequel est le meilleur ?

### Pour un usage en production ou en CI/CD → **Dockerfile ALLJAR**

Le Dockerfile ALLJAR est plus adapté dans un pipeline CI/CD moderne où la compilation est une étape distincte (Maven, GitHub Actions, GitLab CI…) et où l'artefact (le JAR) est le résultat validé de cette étape. Il est plus rapide à construire, plus sécurisé, et mieux adapté à Kubernetes.

### Pour un usage standalone, sans pipeline → **Dockerfile original**

Le Dockerfile original (multi-stage) est utile quand on veut distribuer un Dockerfile autosuffisant : il suffit d'avoir le code source, Docker se charge de tout compiler. C'est pratique pour un développeur qui clone le dépôt et veut construire une image sans installer Maven localement.

---

## Résumé

```
Dockerfile original  →  Autosuffisant, lent, peu sécurisé, port incorrect
Dockerfile ALLJAR    →  Rapide, sécurisé, healthcheck, JVM optimisé, port correct
```

**Dans le contexte de ce projet** (pipeline CI/CD, déploiement Kubernetes, JARs déjà compilés), le **Dockerfile ALLJAR est le meilleur choix**.


| Critère                      | Dockerfile 1 (JAR prêt) | Dockerfile 2 (Multi-stage Maven) |
| ---------------------------- | ----------------------- | -------------------------------- |
| **Approche**                 | Déploiement direct      | Build + déploiement              |
| **Source du JAR**            | Déjà compilé (local)    | Compilé dans Docker              |
| **Complexité**               | Simple                  | Plus complexe                    |
| **Temps de build**           | ⚡ Très rapide           | 🐢 Plus lent                     |
| **Reproductibilité**         | ❌ Dépend du poste local | ✅ 100% reproductible             |
| **Dépendance Maven**         | ❌ Externe               | ✅ Intégrée                       |
| **Sécurité (user)**          | ✅ Utilisateur non-root  | ❌ root par défaut                |
| **Healthcheck**              | ✅ Présent               | ❌ Absent                         |
| **Optimisation mémoire JVM** | ✅ JAVA_OPTS             | ❌ Non configuré                  |
| **Taille image finale**      | Petite                  | Petite (grâce multi-stage)       |
| **Port exposé**              | 8082                    | 8080                             |
| **CI/CD friendly**           | Moyen                   | Excellent                        |
| **Debug / contrôle**         | Faible                  | Très bon                         |
