# customer-containers Specification

## Purpose

Defines where the containers of the customer service can be reached in the dev and prod environments, so that other containers can rely on fixed addresses.

## Requirements

### Requirement: Prod address
The prod customer service SHALL answer HTTP requests at `ms-customer:8081` from containers on `xbank_network`.

#### Scenario: Prod service answers on the network
- **WHEN** a container on `xbank_network` sends an HTTP request to `ms-customer:8081` while prod is running
- **THEN** it receives an HTTP response

### Requirement: Dev address
The dev customer service SHALL answer HTTP requests at `ms-customer-dev:8081` from containers on `xbank_network`, also while prod is running.

#### Scenario: Dev service answers on the network
- **WHEN** a container on `xbank_network` sends an HTTP request to `ms-customer-dev:8081` while dev and prod are both running
- **THEN** it receives an HTTP response
