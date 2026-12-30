# Design

## Context

`openspec/config.yaml` holds only `schema`, `skillsScope`, and commented examples. Rules shared by all Java projects live in the global rules folder, so the context records only what is specific to XBank.

Docker has about 8 GB of memory on the development machine, which must fit PostgreSQL, Kafka, Keycloak, Vault, nginx, and three Java services.

## Goals / Non-Goals

**Goals:**

- One short block that a new AI session can follow without the discussion that produced it.
- The reason for each decision kept here, so the context itself stays brief.

**Non-Goals:**

- Repeating the global rules.
- Settling details that belong to the change that first needs them.

## Decisions

### Exact context

This block goes into `openspec/config.yaml` as written:

```yaml
context: |
  XBank is a portfolio banking project.

  Scope of the first version:
  - A customer registers, opens accounts, and transfers money between accounts.
  - AZN is the only currency.
  - No frontend; the API is shown through Swagger UI.

  Repos:
  - xbank-ms-customer: registration and customer profiles.
  - xbank-ms-account: accounts, balances, and the execution of transfers.
  - xbank-ms-transfer: transfer requests and their status.
  - xbank-api-gateway: nginx configuration only, no Java code.
  - xbank-infrastructure: PostgreSQL, Kafka, Keycloak, Vault.

  Stack:
  - Java 25, Spring Boot 4.2.1, Gradle 9.9.4 with the Groovy DSL.
  - Lombok and MapStruct.
  - Packages by layer: config, controller, service, repository, entity, dto, mapper, messaging, exception.

  Data:
  - One PostgreSQL server; each service has its own database and its own database user.
  - Liquibase manages every schema change.

  Communication:
  - Clients reach services over REST through the gateway.
  - Services talk to each other only through Kafka, with JSON messages.
  - Messages are published through an outbox table that the service itself polls.
  - Handling the same request or message twice must not repeat its effect.

  Transfer flow:
  - transfer stores the transfer as PENDING and sends a command to account.
  - account checks ownership and balance, then debits and credits in one database transaction, and publishes the result.
  - transfer marks the transfer COMPLETED or FAILED.

  Security:
  - Keycloak handles login and issues JWTs. Every service validates the JWT itself; the gateway does not.
  - Registration goes through the customer API, which creates the Keycloak user and the customer profile. If one fails, the other is undone.
  - Secrets live in HashiCorp Vault. A service's .env holds only its Vault access and environment-specific addresses.

  Environments (Spring profiles):
  - local: started from the IDE, uses the dev resources through localhost addresses.
  - dev: runs in Docker, uses the dev resources.
  - prod: runs in Docker, uses the prod resources.
  - Dev and prod share the same PostgreSQL, Kafka, Keycloak, and Vault servers.
  - Kafka runs as a single node, and every container has a memory limit.
```

### Why these choices

| Decision | Reason | Alternative not taken |
|---|---|---|
| Three services | Shows an asynchronous flow between services | Transfers inside `account`: simpler, no broker needed |
| Debit and credit in one transaction in `account` | Both balances are in one database, so money is never in transit and needs no compensation | Separate debit and credit steps |
| Kafka | Messages can be read again, and new consumers join without changes to producers | RabbitMQ: lighter; REST only: `account` outages would block transfers |
| Outbox by polling | No extra container | Debezium: lower delay, needs Kafka Connect |
| JSON messages | Readable, no extra container | Avro with Schema Registry |
| nginx | Only routing and rate limiting are needed, at very low memory cost | Spring Cloud Gateway: better for custom logic |
| Java 25 | LTS and already installed | Java 21; Java 27 is not an LTS |
| Shared servers for dev and prod | Fits the available memory | Separate servers: about twice the memory |
| `local` uses dev resources | Debugging from the IDE without a third set of databases and realms | Separate local resources |
| AZN only | Smallest first version | Several currencies, with or without conversion |

## Risks / Trade-offs

- [A service runs in the IDE and in its dev container at once, and both consume the same Kafka messages] → Stop that service's dev container before starting it in the IDE.
- [Shared servers let a dev mistake affect prod] → Separate databases, users, realms, and secrets per environment. Acceptable for a portfolio project.
- [Adding a currency later changes the database and the API] → Accepted to keep the first version small.
- [Pinned versions become outdated] → Update the context in the change that upgrades them.
- [A service cannot read its secrets while Vault is down or sealed] → The infrastructure change for Vault defines how it is started and unsealed.

## Open Questions

Each is settled in the change that first needs it:

- Liquibase changelog format
- Kafka topic names
- How services authenticate to Vault
- Account number format
