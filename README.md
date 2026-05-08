# ShopFlow Backend

Backend Spring Boot de la plateforme e-commerce ShopFlow.

## Stack
- Java 17
- Spring Boot 3.x
- Spring Security 6 + JWT (access + refresh)
- Spring Data JPA (MySQL/PostgreSQL)
- Jakarta Validation
- Lombok
- Springdoc OpenAPI (Swagger UI)
- Maven

## Lancer le projet
### Windows
```powershell
./mvnw.cmd spring-boot:run
```

### Linux/macOS
```bash
./mvnw spring-boot:run
```

Serveur: `http://localhost:8080`

## Documentation API
- Swagger UI: `http://localhost:8080/swagger-ui`
- OpenAPI JSON: `http://localhost:8080/api-docs`

## Fonctionnalités clés implémentées
- Authentification JWT: register/login/refresh/logout
- Réinitialisation mot de passe par token:
  - `POST /api/auth/forgot-password`
  - `POST /api/auth/reset-password`
- Catalogue produits: CRUD, recherche, promos, top ventes, pagination
- Panier persistant: articles, quantités, coupons, calcul total
- Commandes: passage, annulation, changement de statut, notifications `isNew`
- Avis: publication, approbation admin, modération
- Dashboard: admin, seller, customer
- Gestion adresses profil:
  - `GET/POST /api/profile/addresses`
  - `PUT/DELETE /api/profile/addresses/{id}`
  - `PUT /api/profile/addresses/{id}/principal`

## Sécurité & rôles
Rôles supportés: `ADMIN`, `SELLER`, `CUSTOMER`.

- Endpoints publics: auth, lecture catalogue, swagger
- Endpoints protégés: panier, commandes, gestion admin/seller selon `@PreAuthorize`

## Qualité de code
- Lombok utilisé sur entités/DTO/services
- Validation des entrées via `@Valid` et annotations Jakarta
- Gestion centralisée des erreurs via `@RestControllerAdvice`
- Séparation par couches: controller/service/repository/entity/dto

## Tests
Tests existants (JUnit 5 + Mockito):
- `src/test/java/com/shopflow/service/CartServiceTest.java`
- `src/test/java/com/shopflow/service/OrderServiceTest.java`

Lancer les tests:
```powershell
./mvnw.cmd test
```

## Configuration
Fichier principal: `src/main/resources/application.properties`

Variables importantes:
- `spring.datasource.*`
- `app.jwt.secret`
- `app.jwt.access-token-expiration`
- `app.jwt.refresh-token-expiration`
- `springdoc.api-docs.path`
- `springdoc.swagger-ui.path`
