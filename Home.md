# BankLy X Backend Wiki

Willkommen im Wiki des BankLy X Backend-Projekts. Dieses Wiki dient als zentrale Ressource für Entwickler:innen, die am Spring-basierten Backend von BankLy X arbeiten.

![Spring Boot Logo](https://spring.io/img/spring-2.svg)

## Über das Backend

Das BankLy X Backend ist eine moderne Microservice-Architektur, die mit Spring Boot entwickelt wird. Es stellt die API-Schnittstellen für das BankLy X Frontend bereit und implementiert die Geschäftslogik, Datenbankoperationen und Sicherheitsfunktionen der Anwendung.

> ⚠️ **HINWEIS: Dieses Projekt befindet sich derzeit in der aktiven Entwicklungsphase** ⚠️

## Schnellzugriff

- [Entwicklungsrichtlinien](./Entwicklungsrichtlinien) - Coding Standards und Best Practices für das Backend
- [Workflow & Prozesse](./Workflow-Prozesse) - Git-Workflow, Jira-Integration und Branch-Strategien
- [Dokumentationsrichtlinien](./Dokumentationsrichtlinien) - Standards für Code- und API-Dokumentation
- [Testrichtlinien](./Testrichtlinien) - Unit-, Integrations- und E2E-Tests im Backend

## Technologie-Stack

Das BankLy X Backend basiert auf folgenden Kernkomponenten:

- **Spring Boot 3.2** - Framework für Microservices
- **Spring Data JPA** - Persistenzschicht und Datenbankzugriff
- **Spring Security** - Authentifizierung und Autorisierung
- **PostgreSQL** - Primäre Datenbank
- **Redis** - Caching-Lösung
- **Docker & Kubernetes** - Container und Orchestrierung
- **JUnit 5 & Mockito** - Testing-Framework
- **Swagger/OpenAPI** - API-Dokumentation

## Erste Schritte

Um das Backend lokal einzurichten und zu starten:

```bash
# Repository klonen
git clone https://github.com/de-bankly/bankly-x-backend.git

# In das Projektverzeichnis wechseln
cd bankly-x-backend

# Mit Maven bauen
./mvnw clean install

# Lokale Entwicklungsumgebung starten
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

## Kontakt & Support

Bei Fragen zur Backend-Entwicklung wenden Sie sich bitte an:

- **Backend Lead**: Anton Bowe (GitHub: @antonbowe)
- **Architektur-Team**: [Kontakt-Informationen](./Kontakt)

---

© 2024 BankLy X. Alle Rechte vorbehalten.