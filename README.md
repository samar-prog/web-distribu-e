# UniRide

UniRide est une plateforme de covoiturage universitaire : les étudiants proposent des trajets,
réservent des places, paient, notent les conducteurs et signalent des problèmes.

Le projet est construit chapitre par chapitre, en architecture microservices
(Spring Boot 3.3, Java 17, Maven, MySQL). **Chaque chapitre a sa propre branche.**

## Chapitres

| Branche | Contenu |
|---------|---------|
| [`chapitre-1`](../../tree/chapitre-1) | Architectures logicielles et systèmes distribués |
| [`chapitre-2`](../../tree/chapitre-2) | API REST et documentation OpenAPI/Swagger |
| [`chapitre-3`](../../tree/chapitre-3) | Migration vers une architecture microservices |
| [`chapitre-4`](../../tree/chapitre-4) | Découverte de services (Eureka) et observabilité (Actuator) |
| [`chapitre-5`](../../tree/chapitre-5) | API Gateway |
| [`chapitre-6`](../../tree/chapitre-6) | Chapitre 6 |
| [`chapitre-7`](../../tree/chapitre-7) | Communication asynchrone avec RabbitMQ |
| [`chapitre-8`](../../tree/chapitre-8) | Sécurité avec Keycloak |
| [`chapitre-9`](../../tree/chapitre-9) | Conteneurisation avec Docker (projet complet) |

## Microservices

| Service | Port | Rôle |
|---------|------|------|
| `user-service` | 8081 | Profils étudiants et conducteurs |
| `ride-service` | 8082 | Trajets proposés |
| `booking-service` | 8083 | Réservations de places |
| `payment-service` | 8084 | Paiements |
| `notification-service` | 8085 | Notifications |
| `review-service` | 8086 | Avis et notes |
| `complaint-service` | 8087 | Réclamations |
| `api-gateway` | 8080 | Point d'entrée unique |
| `eureka-server` | 8761 | Découverte de services |

## Lancer le projet complet

```bash
git clone https://github.com/samar-prog/web-distribu-e.git
cd web-distribu-e
git checkout chapitre-9
docker compose up -d --build
```

Le README de chaque branche détaille le chapitre correspondant.
