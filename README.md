# SpringBootElasticSearch

[![Java CI with Maven](https://github.com/hendisantika/SpringBootElasticSearch/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/SpringBootElasticSearch/actions/workflows/maven.yml)
![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-brightgreen?logo=springboot)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-9.x-005571?logo=elasticsearch)

Sample CRUD REST API using **Spring Boot**, **Spring Data Elasticsearch** and **Swagger UI (springdoc-openapi)**.

## Tech Stack

| Component                  | Version |
|----------------------------|---------|
| Java (JDK)                 | 25      |
| Spring Boot                | 4.2.0   |
| Spring Data Elasticsearch  | managed by Spring Boot (client 9.x) |
| springdoc-openapi          | 3.2.1   |
| Lombok                     | managed by Spring Boot |
| Build tool                 | Maven   |

## Prerequisites

- JDK 25
- Maven 3.9+
- Docker (to run Elasticsearch locally)

## Things to do

1. Clone this repository:
   ```shell
   git clone https://github.com/hendisantika/SpringBootElasticSearch.git
   ```
2. Go to the folder:
   ```shell
   cd SpringBootElasticSearch
   ```
3. Run Elasticsearch (single node, security disabled — for local development only):
   ```shell
   docker run -d --name elasticsearch -p 9200:9200 \
     -e discovery.type=single-node \
     -e xpack.security.enabled=false \
     -e ES_JAVA_OPTS="-Xms512m -Xmx512m" \
     docker.elastic.co/elasticsearch/elasticsearch:9.2.1
   ```
4. Check Elasticsearch is up: http://localhost:9200
5. Run the application:
   ```shell
   mvn clean spring-boot:run
   ```
6. Open your favorite browser: http://localhost:8080/swagger-ui

> **Note:** The tests (`mvn test` / `mvn package`) load the full Spring context and therefore need
> Elasticsearch running on `localhost:9200`. In GitHub Actions, Elasticsearch is provided as a service container.

## Configuration

Connection settings are in `src/main/resources/application.properties`:

```properties
elasticsearch.host=localhost
elasticsearch.username=elastic
elasticsearch.password=changeme
```

## API Endpoints

| Method   | Endpoint        | Description                    |
|----------|-----------------|--------------------------------|
| `GET`    | `/`             | Welcome message                |
| `GET`    | `/init`         | Insert sample documents        |
| `POST`   | `/save`         | Save a new document            |
| `GET`    | `/getAll`       | Retrieve all documents         |
| `GET`    | `/find/{id}`    | Retrieve a document by id      |
| `PUT`    | `/update/{id}`  | Update a document by id        |
| `DELETE` | `/delete/{id}`  | Delete a document by id        |
| `DELETE` | `/deleteAll`    | Delete all documents           |

A Postman collection is also available: `ElasticSearch API Collection.postman_collection.json`.

## CI/CD & Dependency Updates

- **GitHub Actions** (`.github/workflows/maven.yml`) builds and tests the project with JDK 25 (Temurin) against an
  Elasticsearch service container on every push / pull request to `master`.
- **Dependabot** (`.github/dependabot.yml`) keeps Maven dependencies (daily) and GitHub Actions (weekly) up to date,
  with grouped pull requests, labels and conventional commit prefixes.

## Screen shot

**Swagger UI Page**
![Swagger UI Page](img/SwaggerUI.png "Swagger UI Page")

**Save Document**
```
POST http://localhost:8080/save
```

![Save Document](img/add.png "Save Document")

**Retrieved Documents**

```
GET http://localhost:8080/getAll
```

![Retrieved Documents](img/all.png "Retrieved Documents")

**Retrieved Document By Id**

```
GET http://localhost:8080/find/{id}
```

![Retrieved Document By ID](img/find.png "Retrieved Document By Id")

**Update Document By Id**

```
PUT http://localhost:8080/update/{id}
```

![Update Document By Id](img/update.png "Update Document By Id")

**Delete Document By Id**

```
DELETE http://localhost:8080/delete/{id}
```

![Delete Document By Id](img/delete.png "Delete Document By Id")

**Delete All Documents**

```
DELETE http://localhost:8080/deleteAll
```

![Delete All Documents](img/deleteAll.png "Delete All Documents")
