# TP 8 : Spring @RestController

Implémentation d'un service web RESTful avec **Spring Boot**, **Spring MVC (`@RestController`)**, **Spring Data JPA**, **H2 Database**, **Swagger / OpenAPI (`springdoc-openapi`)** et **Jackson XML** pour la gestion des comptes bancaires en **JSON** et **XML**.

---

## Description du projet

Ce projet met en place une API REST complète basée sur `@RestController` et `@RequestMapping("/banque")` sur le port `8082`, connectée à une base de données H2 en mémoire (`jdbc:h2:mem:banque`) initialisée au démarrage via un `CommandLineRunner`. L'API prend en charge la négociation de contenu (`application/json` et `application/xml`) grâce à `jackson-dataformat-xml` ainsi que la documentation interactive OpenAPI/Swagger.

### Architecture & Structure

```text
src/main/
├── java/ma/rest/spring/
│   ├── controllers/
│   │   └── CompteController.java          # Contrôleur @RestController (/banque/comptes) JSON & XML
│   ├── entities/
│   │   ├── Compte.java                    # Entité JPA avec EnumType.STRING
│   │   └── TypeCompte.java                # Énumération COURANT, EPARGNE
│   ├── repositories/
│   │   └── CompteRepository.java          # Interface JpaRepository<Compte, Long>
│   └── MsBanqueApplication.java           # Classe principale + CommandLineRunner
└── resources/
    └── application.properties             # Configuration H2, console H2, Hibernate et port 8082
```

### Technologies & Dépendances

- **Java 17** & **Spring Boot 3.2.5**
- **Spring Web (`@RestController`)** & **Spring Data JPA**
- **H2 Database** (base en mémoire `banque` + console `/h2-console`)
- **Lombok** & **Spring Boot DevTools**
- **Swagger UI (`springdoc-openapi-starter-webmvc-ui:2.1.0`)** (`http://localhost:8082/swagger-ui.html`)
- **Jackson XML (`jackson-dataformat-xml`)** pour la sérialisation/désérialisation XML

### Endpoints REST exposés (`/banque`)

| Méthode | Endpoint | Formats supportés | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/banque/comptes` | `application/json`, `application/xml` | Récupérer tous les comptes |
| `GET` | `/banque/comptes/{id}` | `application/json`, `application/xml` | Récupérer un compte par son ID (`200 OK` ou `404 Not Found`) |
| `POST` | `/banque/comptes` | `application/json`, `application/xml` | Ajouter un nouveau compte |
| `PUT` | `/banque/comptes/{id}` | `application/json`, `application/xml` | Mettre à jour un compte existant |
| `DELETE` | `/banque/comptes/{id}` | `200 OK` / `404 Not Found` | Supprimer un compte par son ID |

---

## Exécution du TP dans le terminal

### 1. Compilation, démarrage, Console H2 & Swagger UI

```bash
mvn clean package -DskipTests
java -jar target/spring-0.0.1-SNAPSHOT.jar
```

Au démarrage, Tomcat démarre sur le port `8082`, le `CommandLineRunner` insère 3 comptes initiaux dans H2 et les affiche dans la console, tandis que `/h2-console` et `/swagger-ui.html` (`/v3/api-docs`) sont accessibles :

![Démarrage Spring Boot, H2 et Swagger dans le terminal](screenshots/01-startup-terminal.png)

> **Description :** Lancement de `MsBanqueApplication` (`Spring Boot v3.2.5`) sur le port `8082`, initialisation de la base H2 (`jdbc:h2:mem:banque`), activation de `/h2-console` (`HTTP 302`) et de Swagger UI (`HTTP 302`, `/v3/api-docs` `HTTP 200`), avec création automatique de trois comptes (`id=1`, `id=2`, `id=3`).

---

### 2. Tests CRUD des endpoints REST au format JSON

Exécution des requêtes `GET`, `POST`, `PUT` et `DELETE` avec `curl` au format `application/json` :

![Tests CRUD REST JSON dans le terminal](screenshots/02-crud-json-terminal.png)

> **Description :** Validation complète des endpoints `@RestController` en JSON : récupération de tous les comptes (`GET /banque/comptes`), consultation d'un compte (`GET /banque/comptes/1`), création du compte `id=4` (`POST`), mise à jour du compte `id=1` (`PUT`), suppression du compte `id=3` (`DELETE` renvoyant `HTTP/1.1 200`), et vérification de l'état final de la base.

---

### 3. Négociation de contenu & Support XML (Jackson XML)

Test des endpoints avec les en-têtes `Accept: application/xml` et `Content-Type: application/xml` :

![Tests REST XML avec Jackson XML dans le terminal](screenshots/03-xml-terminal.png)

> **Description :** Sérialisation et désérialisation automatiques en XML grâce à `jackson-dataformat-xml` (`MappingJackson2XmlHttpMessageConverter`) : récupération de la liste (`<List><item>...</item></List>`), d'un compte (`<Compte>...</Compte>`), création par `POST` (`id=5`) et mise à jour par `PUT` (`id=2`) en XML.
