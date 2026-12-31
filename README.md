# Martin Aleksandrov

**Java Backend Developer** · Sofia, Bulgaria · [Portfolio](https://santush87.github.io/Martin-Aleksandrov_CV/) · [CV (PDF)](https://santush87.github.io/Martin-Aleksandrov_CV/Martin-Aleksandrov-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/martin-aleksandrov87/)

At **Playtech Bulgaria**, I implement regulatory requirements for online poker, help move that logic from a Java monolith to Spring Boot microservices and write PostgreSQL and Kafka integration tests with Testcontainers.

Previously, I built Java and Quarkus APIs and Angular interfaces for vehicle logistics at **AchalaSulzer**, where **BMW** was the client.

## Backend projects

### [Configuration Management Service](https://github.com/santush87/configuration_management_service)

I built a Java 25 API with Spring Boot 4 and a standalone Java SDK for managing settings across environments. The API uses JWT authentication, role-based access control and ETags for optimistic concurrency.

A PostgreSQL transactional outbox lets the service retry publication after Kafka outages. Generation checks prevent delayed reads from restoring invalidated Redis entries.

[Architecture decisions](https://github.com/santush87/configuration_management_service/tree/7d8e6530f1ea939b293dda792d9d6250dc76373b/docs/adr) · [Recovery tests](https://github.com/santush87/configuration_management_service/blob/7d8e6530f1ea939b293dda792d9d6250dc76373b/src/test/java/com/martin/aleksandrov/configuration_management_service/OutboxTest.java#L56-L132) · [Java SDK](https://github.com/santush87/configuration_management_service/blob/7d8e6530f1ea939b293dda792d9d6250dc76373b/configuration-client/src/main/java/com/martin/aleksandrov/configuration_management_service/client/ConfigurationClient.java)

### [EV Charging Station API](https://github.com/santush87/EV-ChargingStationAPI)

I used a MySQL spatial index to narrow the search before calculating distances. In a [10 km radius benchmark](https://github.com/santush87/EV-ChargingStationAPI/blob/8f2ee897d88c9b1299d6be1ec0f58679b03e3c4e/docs/PERFORMANCE.md) with 100,000 synthetic stations, median first-page query time fell from **410.7 ms to 16.7 ms**.

## AI-Native Software Development

I’m building [AI-Native SDLC](https://github.com/santush87/ai-native-sdlc), a local-first engineering framework for AI coding agents.

It connects specifications, test-first development, implementation, automated verification and code review. It also provides explicit permission controls, conflict resolution and cross-session handoff.

My current work focuses on a TypeScript CLI that brings a shared engineering workflow to Codex, Claude Code and Cursor.

## Open source contributions

I contribute to [OrillaCart](https://github.com/plamenbotev/orillacart), a WordPress e-commerce plugin.

- [Prevented duplicate manual orders](https://github.com/plamenbotev/orillacart/pull/1) by moving post-commit work outside the database retry loop. Added regression tests for retries and unavailable shipping options.
- [Optimized deep pagination](https://github.com/plamenbotev/orillacart/pull/6) by fetching order IDs before loading full records.
- [Kept prices and stock consistent](https://github.com/plamenbotev/orillacart/pull/8) across translations regardless of which language a shopper opens first.
- [Preserved payment and account setup links](https://github.com/plamenbotev/orillacart/pull/3) when a missing image or an empty button label would otherwise hide them in customer emails.

## Apps in development

I use Spring Boot for the APIs and React Native with Expo for the mobile apps.

- **Futboria** helps fans follow fixtures and compare teams using head-to-head results and match outcome probabilities.
- **Doctoro** helps patients book appointments by matching visit duration to doctors’ schedules and existing bookings.
