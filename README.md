# ALLJAR — Images Docker des microservices

Ce répertoire contient les JARs pré-compilés de chaque microservice ainsi que leur Dockerfile associé, permettant de construire les images Docker manuellement sans passer par Maven.

---

## Structure du répertoire

```
ALLJAR/
├── api-gateway/
│   ├── api-gateway-0.0.1-SNAPSHOT.jar
│   └── Dockerfile
├── eureka-server/
│   ├── eureka-server-0.0.1-SNAPSHOT.jar
│   └── Dockerfile
├── invoice-service/
│   ├── invoice-service-0.0.1-SNAPSHOT.jar
│   └── Dockerfile
├── notification-service/
│   ├── notification-service-0.0.1-SNAPSHOT.jar
│   └── Dockerfile
├── payment-service/
│   ├── payment-service-0.0.1-SNAPSHOT.jar
│   └── Dockerfile
├── signature-service/
│   ├── signature-service-0.0.1-SNAPSHOT.jar
│   └── Dockerfile
├── subscription-service/
│   ├── subscription-service-0.0.1-SNAPSHOT.jar
│   └── Dockerfile
└── user-auth-service/
    ├── user-auth-service-0.0.1-SNAPSHOT.jar
    └── Dockerfile
```

---

## Tableau récapitulatif des services

| Service              | JAR                                      | Port interne | Healthcheck endpoint             |
|----------------------|------------------------------------------|:------------:|----------------------------------|
| `eureka-server`      | eureka-server-0.0.1-SNAPSHOT.jar         | **8761**     | `/actuator/health`               |
| `api-gateway`        | api-gateway-0.0.1-SNAPSHOT.jar           | **8080**     | `/actuator/health`               |
| `invoice-service`    | invoice-service-0.0.1-SNAPSHOT.jar       | **8082**     | `/actuator/health`               |
| `notification-service` | notification-service-0.0.1-SNAPSHOT.jar | **8085**     | `/actuator/health`               |
| `payment-service`    | payment-service-0.0.1-SNAPSHOT.jar       | **8080**     | `/actuator/health`               |
| `signature-service`  | signature-service-0.0.1-SNAPSHOT.jar     | **8086**     | `/actuator/health`               |
| `subscription-service` | subscription-service-0.0.1-SNAPSHOT.jar | **8083**     | `/actuator/health`               |
| `user-auth-service`  | user-auth-service-0.0.1-SNAPSHOT.jar     | **8081**     | `/actuator/health`               |

---

## Conception des Dockerfiles

Tous les Dockerfiles partagent la même structure et les mêmes choix techniques.

### Image de base

```
eclipse-temurin:21-jre-alpine
```

- **JRE** (pas JDK) : les JARs sont déjà compilés, le JDK complet est inutile. L'image JRE est plus légère et réduit la surface d'attaque.
- **Alpine** : distribution minimale pour une image finale la plus petite possible.
- **Java 21** : version LTS utilisée par le projet.

### Sécurité

Un utilisateur non-root `spring` (groupe `spring`) est créé et utilisé pour exécuter l'application, conformément aux bonnes pratiques de sécurité des conteneurs.

```dockerfile
RUN addgroup -S spring && adduser -S spring -G spring
...
USER spring:spring
```

### Options JVM

```dockerfile
ENV JAVA_OPTS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0"
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

- `-XX:+UseContainerSupport` : le JVM respecte les limites mémoire définies par Docker/Kubernetes (cgroups) plutôt que celles de la machine hôte.
- `-XX:MaxRAMPercentage=75.0` : le heap est limité à 75 % de la RAM allouée au conteneur, laissant de la marge pour les threads et le metaspace.
- La variable `JAVA_OPTS` est surchargeable au démarrage du conteneur si besoin.

### Healthcheck

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:<PORT>/actuator/health || exit 1
```

- `start-period: 60s` : laisse le temps au service de démarrer et de s'enregistrer auprès d'Eureka ou de se connecter à la base de données avant que Docker ne commence à évaluer l'état de santé.
- `interval: 30s` : vérification toutes les 30 secondes.
- `retries: 3` : le conteneur est marqué `unhealthy` après 3 échecs consécutifs.

---

## Construire une image manuellement

### Un seul service

```bash
cd ALLJAR/<nom-du-service>
docker build -t plateforme-<nom-du-service>:local .
```

Exemple pour `invoice-service` :

```bash
cd ALLJAR/invoice-service
docker build -t plateforme-invoice:local .
```

### Tous les services d'un coup

Depuis la racine du projet :

```bash
for svc in eureka-server api-gateway invoice-service notification-service payment-service signature-service subscription-service user-auth-service; do
  echo ">>> Build $svc"
  docker build -t plateforme-${svc}:local ALLJAR/${svc}/
done
```

---

## Lancer un conteneur manuellement

```bash
docker run -d \
  --name <nom-conteneur> \
  -p <port-hote>:<port-interne> \
  -e SPRING_PROFILES_ACTIVE=docker \
  -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://<ip-eureka>:8761/eureka/ \
  plateforme-<nom-du-service>:local
```

Exemple pour `invoice-service` :

```bash
docker run -d \
  --name plateforme-invoice \
  -p 8082:8082 \
  -e SPRING_PROFILES_ACTIVE=docker \
  -e EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/ \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://postgresql:5432/invoice_db \
  -e SPRING_DATASOURCE_USERNAME=plateforme_user \
  -e SPRING_DATASOURCE_PASSWORD=plateforme_pass \
  plateforme-invoice:local
```

> Pour que les services se trouvent entre eux par nom, ajoutez `--network plateforme-network` et assurez-vous que le réseau Docker existe (`docker network create plateforme-network`).

---

## Pousser les images vers Docker Hub

```bash
# Se connecter
docker login

# Tagger l'image
docker tag plateforme-<service>:local yassmineg/plateforme-<service>:<tag>

# Pousser
docker push yassmineg/plateforme-<service>:<tag>
```

Exemple :

```bash
docker tag plateforme-invoice:local yassmineg/plateforme-invoice:1.0.0
docker push yassmineg/plateforme-invoice:1.0.0
```

---

## Variables d'environnement importantes

| Variable | Description | Services concernés |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | Profil Spring actif (`docker`, `dev`, `prod`) | Tous |
| `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` | URL du registre Eureka | Tous sauf `eureka-server` |
| `SPRING_DATASOURCE_URL` | URL JDBC de la base PostgreSQL | invoice, payment, subscription, notification, user-auth |
| `SPRING_DATASOURCE_USERNAME` | Utilisateur PostgreSQL | invoice, payment, subscription, notification, user-auth |
| `SPRING_DATASOURCE_PASSWORD` | Mot de passe PostgreSQL | invoice, payment, subscription, notification, user-auth |
| `KEYCLOAK_AUTH_SERVER_URL` | URL du serveur Keycloak | api-gateway, payment, subscription, user-auth |
| `SPRING_MAIL_HOST` | Serveur SMTP | notification |
| `SPRING_MAIL_USERNAME` | Adresse e-mail expéditrice | notification |
| `SPRING_MAIL_PASSWORD` | Mot de passe applicatif SMTP | notification |
| `MFA_ENCRYPTION_KEY` | Clé AES-256 (base64) pour chiffrer les secrets TOTP | user-auth |
| `JAVA_OPTS` | Options JVM surchargeables | Tous |

---

## Remarques

- Les JARs présents dans ce répertoire sont des **fat JARs** (Spring Boot executable JARs) : ils embarquent toutes leurs dépendances et se suffisent à eux-mêmes.
- Pour une mise en production, préférer le déploiement via `docker-compose.yml` à la racine du projet ou via les manifestes Kubernetes du répertoire `k8s/`.
- Ne jamais commiter de mots de passe ou de clés secrètes en clair. Utiliser des secrets Docker ou Kubernetes pour les variables sensibles.
