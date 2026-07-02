# Product Service

This is the microservice responsible for managing product data in our e-commerce platform. It handles creating, fetching, and deleting products.


### API
Swagger UI: `http://localhost:8081/swagger-ui.html`

### Running

```bash
docker compose up -d product-db
```

Start the service:

```bash
mvn spring-boot:run
```

### Tests

```bash
mvn test
```
