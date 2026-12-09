# Restaurant

A Java/Spring Boot backend for restaurant operations, organized as independently
run microservices. Spring Cloud Eureka provides service discovery, and the
gateway routes requests to registered services.

## Services

| Service | Port | Responsibility |
| --- | ---: | --- |
| `eureka-server` | 7870 | Service registry |
| `gateway-service` | 7871 | API gateway and discovery-based routing |
| `user-service` | 7872 | User, organization, staff, and authentication APIs; also contains restaurant and menu management APIs |
| `table-service` | 7873 | Restaurant tables, assignments, and reservations |
| `payment-service` | 7874 | Payment service |
| `order-service` | 7875 | Order service |
| `menu-service` | 7876 | Menu categories, items, variants, add-ons, images, and offers |
| `discount-service` | 7877 | Discount service |
| `billing-service` | 7878 | Billing service |

The payment, order, discount, and billing modules currently have minimal
application scaffolding; their names indicate intended responsibilities, not
necessarily complete business workflows.

## Technology

- Java 25
- Spring Boot 4.0.6 and Spring Cloud 2025.1.1
- Spring Cloud Netflix Eureka and Spring Cloud Gateway
- MySQL with Spring Data JPA; Redis dependencies are included in several services
- Spring Security; JWT authentication is included in `user-service`

## Prerequisites

- JDK 25
- MySQL running locally, with a user that can create/use the `restaurant_db`
  database
- Redis running locally for services that use it

Database connection settings are in each service's
`src/main/resources/application.properties`. Set the expected database and
service credentials for your environment before starting the services. Keep
credentials out of version control.

## Run locally

Each service is a separate Maven project with its own Maven wrapper; there is no
root-level Maven reactor. Open a terminal in a service directory and run:

```powershell
.\mvnw.cmd spring-boot:run
```

Start `eureka-server` first, then the application services, and start
`gateway-service` after the registry is available. The Eureka dashboard is at
`http://localhost:7870`. Once services have registered, the gateway's discovery
locator exposes them under lowercase service IDs, for example
`http://localhost:7871/menu-service/...`.

To package a service instead of running it:

```powershell
.\mvnw.cmd package
```

Run either command from that service's directory, such as `menu-service` or
`eureka-server`.
