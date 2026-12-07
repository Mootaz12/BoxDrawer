# BoxDrawer

Draw diagrams from plain-text commands (`draw a grid of 4 by 4 squares`, `map square 1 to square 6`).
Spring Boot microservices behind a gateway, secured with Keycloak.

## Run

```bash
docker compose up --build
```

Then import `postman.collection.json` (user `demo` / `demo`).

## Services

| Service              | Port | Role                                              |
| -------------------- | ---- | ------------------------------------------------- |
| config-server        | 8888 | Config for all services (`config-server/.../config/`) |
| eureka-server        | 8761 | Service registry                                  |
| api-gateway          | 8080 | JWT check, routes built from Eureka               |
| diagram-service      | -    | Boards, shapes, links, tags, sharing              |
| command-service      | -    | Parses text commands, calls diagram-service       |
| notification-service | -    | Sends share emails (RabbitMQ → Mailpit)           |

Gateway routes are not hard-coded: a service is routed by declaring
`eureka.instance.metadata-map.api-path` in its config file.

## URLs

Keycloak http://localhost:8180 (admin/admin) · Mailpit http://localhost:8025 · RabbitMQ http://localhost:15672 (guest/guest)
