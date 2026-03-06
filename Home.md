```mermaid
architecture-beta
    group api(cloud)[Container]

    service db(database)[PostgreSQL] in api
    service server(server)[API Auth] in api
    service prometheus(server)[Prometheus] in api
    service grafana(disk)[Grafana] in api

    db:L -- R:server

    server:L -- R:prometheus
    prometheus:B -- T:grafana
```

## Auth Service

Welcome to the official documentation of the **CashFlow Auth Service**.

The Auth API is responsible for handling authentication and identity validation within the CashFlow ecosystem.

This service is responsible for managing the **user data** of the CashFlow ecosystem — providing structured, validated, and reusable information across the platform.

## Purpose

Auth centralizes application authentication, authorization and user personal information.

## API Documentation

The complete API contract — including request bodies, responses, and validation rules — is available through the [OpenAPI](https://peralta-cashflow.github.io/CashFlow-API-Auth/) specification provided by the project.

Developers integrating with this API should also consult the OpenAPI documentation to understand the available endpoints and their usage.

## Architecture Role

Within the CashFlow microservices architecture, Auth API acts as:

- An Identity Provider
- The Authentication Gateway
- A Security Boundary

## Repository

The full source code for this service is available in this [repository](https://github.com/Peralta-CashFlow/CashFlow-API-Auth)