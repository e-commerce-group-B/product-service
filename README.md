# Product Service

This is the microservice responsible for managing product data in our e-commerce platform. It handles creating, fetching, and deleting products, but it does its job reliably. Built with Java Spring Boot, used PostgreSQL database, and wired up with Hibernate (JPA) for data access.

## What's inside

| Technology                    | Why we use it                                                |
| ----------------------------- | ------------------------------------------------------------ |
| Java 17 + Spring Boot 3.3     | Stable, well-supported foundation for REST services          |
| Spring Data JPA / Hibernate   | Keeps database interactions clean without raw SQL everywhere |
| PostgreSQL                    | Production database                                      |
| Swagger / OpenAPI (springdoc) | Auto-generated API docs you can interact with in the browser |
| JUnit 5 + Mockito             | Unit and integration testing                                 |
| Docker                        | Consistent builds and deployments                            |

## API Endpoints

| Method | Endpoint         | What it does               |
| ------ | ---------------- | -------------------------- |
| POST   | `/products`      | Create a new product       |
| GET    | `/products/{id}` | Fetch a product by its ID  |
| DELETE | `/products/{id}` | Delete a product by its ID |

Once the service is running, can explore and test all endpoints interactively at:
`http://localhost:8081/swagger-ui.html`

## Configuration

Everything sensitive is pulled from environment variables, so can run this locally or in any environment without touching the source code.

| Variable      | Default                                       | What it controls                |
| ------------- | --------------------------------------------- | ------------------------------- |
| `SERVER_PORT` | `8081`                                        | The port the service listens on |
| `DB_URL`      | `jdbc:postgresql://localhost:5432/product_db` | JDBC connection string          |
| `DB_USERNAME` | `postgres`                                    | Database username               |
| `DB_PASSWORD` | `postgres`                                    | Database password               |

## Running locally

First, spin up the database (there's a `docker-compose.yml` at the root of the project):

```bash
docker compose up -d product-db
```

Then start the service:

```bash
mvn spring-boot:run
```

## Running tests

```bash
mvn test
```

## Docker

Build the image:

```bash
docker build -t <dockerhub-username>/product-service:1.0.0 .
```

Run it (make sure to point `DB_URL` at the right host - `host.docker.internal` works on Mac/Windows to reach your local machine from inside the container):

```bash
docker run -p 8081:8081 \
  -e DB_URL=jdbc:postgresql://host.docker.internal:5432/product_db \
  -e DB_USERNAME=postgres \
  -e DB_PASSWORD=postgres \
  <dockerhub-username>/product-service:1.0.0
```

Push to Docker Hub when you're ready:

```bash
docker push <dockerhub-username>/product-service:1.0.0
```

## How the code is organized

The service follows a clean layered architecture, with each layer having a single, clear responsibility:

- **Controller** (`ProductController`) - handles incoming HTTP requests and sends back responses
- **Service** (`ProductService` + `ProductServiceImpl`) - where the actual business logic lives
- **Repository** (`ProductRepository`) - talks to the database; Spring Data does most of the heavy lifting here
- **Mapper** (`ProductMapper`) - converts between entities and DTOs, keeping concerns separated
- **Exception Handler** (`GlobalExceptionHandler`) - catches errors in one place and returns consistent, readable error responses
