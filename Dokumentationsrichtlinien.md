# Dokumentationsrichtlinien

Diese Richtlinien definieren Standards für die Dokumentation des BankLy X Backend-Projekts. Eine gründliche und konsistente Dokumentation ist entscheidend für die langfristige Wartbarkeit, Onboarding neuer Teammitglieder und die effektive Zusammenarbeit.

## Inhaltsverzeichnis
- [Javadoc-Standards](#javadoc-standards)
- [REST API-Dokumentation](#rest-api-dokumentation)
- [Architektur- und Designdokumentation](#architektur--und-designdokumentation)
- [README und Wiki-Dokumentation](#readme-und-wiki-dokumentation)
- [Änderungsdokumentation](#änderungsdokumentation)
- [Datenmodell-Dokumentation](#datenmodell-dokumentation)

## Javadoc-Standards

### Allgemeine Richtlinien

- Jede öffentliche Klasse, Schnittstelle und Methode muss mit Javadoc dokumentiert werden
- Beschreibungen sollten klar, präzise und im Präsens formuliert sein
- Verwenden Sie HTML-Formatierung sparsam, aber gezielt (Listen, Hervorhebungen)
- Schreiben Sie vollständige Sätze, die mit einem Großbuchstaben beginnen und mit einem Punkt enden

### Klassendokumentation

Jede Klasse oder Schnittstelle sollte dokumentiert werden mit:
- Einer Kurzbeschreibung ihrer Verantwortlichkeit
- Informationen zur Rolle in der Anwendung
- Relevante Designmuster oder Architekturentscheidungen

```java
/**
 * Verwaltet die Authentifizierung und Autorisierung von Benutzern.
 * <p>
 * Dieser Service behandelt Token-Generierung, -Validierung und die Integration 
 * mit Spring Security. Er implementiert das Singleton-Pattern und wird über 
 * Dependency Injection zur Verfügung gestellt.
 * </p>
 */
@Service
public class AuthenticationService {
    // Implementierung
}
```

### Methodendokumentation

Dokumentieren Sie Methoden mit:
- Kurze Beschreibung der Funktionalität
- Parameter-Beschreibungen mit @param
- Rückgabewert-Beschreibung mit @return
- Mögliche Ausnahmen mit @throws
- Beispiele, wenn hilfreich

```java
/**
 * Authentifiziert einen Benutzer anhand von Benutzername und Passwort und gibt ein JWT zurück.
 * 
 * @param username Der Benutzername des zu authentifizierenden Benutzers
 * @param password Das Passwort im Klartext
 * @return Ein JWT-Token als String, das für nachfolgende authentifizierte Anfragen verwendet werden kann
 * @throws AuthenticationException Wenn die Anmeldeinformationen ungültig sind
 * @throws UserLockedException Wenn das Benutzerkonto gesperrt ist
 */
public String authenticate(String username, String password) {
    // Implementierung
}
```

### Enums und Konstanten

Dokumentieren Sie Enums und deren Werte:

```java
/**
 * Definiert die möglichen Status eines Kontos im System.
 */
public enum AccountStatus {
    /**
     * Konto ist aktiv und kann für alle Transaktionen verwendet werden.
     */
    ACTIVE,
    
    /**
     * Konto ist vorübergehend gesperrt, keine Transaktionen möglich.
     */
    SUSPENDED,
    
    /**
     * Konto ist dauerhaft geschlossen.
     */
    CLOSED
}
```

## REST API-Dokumentation

### OpenAPI/Swagger

- Verwenden Sie OpenAPI 3.0 für API-Dokumentation
- Integrieren Sie Swagger UI für interaktive API-Exploration
- Dokumentieren Sie jeden Endpunkt vollständig, einschließlich:
  - Operation-Beschreibung
  - Parameter
  - Request-Body
  - Response-Codes und -Schemas
  - Beispiele

### Controller-Dokumentation

Verwenden Sie Swagger-Annotationen für Controller und Endpoints:

```java
@RestController
@RequestMapping("/api/v1/users")
@Tag(name = "User Management", description = "API zur Verwaltung von Benutzern")
public class UserController {

    @Operation(
        summary = "Benutzer abrufen",
        description = "Ruft einen Benutzer anhand seiner ID ab",
        responses = {
            @ApiResponse(responseCode = "200", description = "Benutzer gefunden", 
                content = @Content(schema = @Schema(implementation = UserDTO.class))),
            @ApiResponse(responseCode = "404", description = "Benutzer nicht gefunden"),
            @ApiResponse(responseCode = "403", description = "Nicht autorisiert")
        }
    )
    @GetMapping("/{id}")
    public ResponseEntity<UserDTO> getUser(
            @Parameter(description = "ID des Benutzers", required = true) 
            @PathVariable("id") UUID id) {
        // Implementierung
    }
    
    @Operation(
        summary = "Benutzer erstellen",
        description = "Erstellt einen neuen Benutzer im System"
    )
    @PostMapping
    public ResponseEntity<UserDTO> createUser(
            @Parameter(description = "Benutzerdaten", required = true) 
            @Valid @RequestBody CreateUserDTO user) {
        // Implementierung
    }
}
```

### API-Versioning dokumentieren

Dokumentieren Sie die API-Versionsrichtlinien und wie mit Breaking Changes umgegangen wird:

```java
/**
 * API V1 für Benutzerverwaltung.
 * <p>
 * Versionierungshinweise:
 * - Diese API ist stabil und wird mindestens bis 2025 unterstützt
 * - Abwärtskompatible Änderungen können jederzeit ohne Ankündigung hinzugefügt werden
 * - Breaking Changes werden in einer neuen Hauptversion (V2) veröffentlicht
 * </p>
 */
@RestController
@RequestMapping("/api/v1/users")
public class UserControllerV1 {
    // Implementierung
}
```

## Architektur- und Designdokumentation

### Komponentendokumentation

Erstellen Sie Dokumentationen für jede wichtige Komponente oder Subsystem:

- Überblicksdokumentation in der Paket-level `package-info.java` Datei
- Klassendiagramme für komplexe Beziehungen
- Sequenzdiagramme für komplexe Prozesse

```java
/**
 * Das Authentifizierungssubsystem von BankLy X.
 * <p>
 * Dieses Paket enthält alle Komponenten zur Authentifizierung und Autorisierung:
 * <ul>
 *   <li>AuthenticationService - Primäre Service-Komponente</li>
 *   <li>JwtTokenProvider - Erzeugt und validiert JWT-Tokens</li>
 *   <li>SecurityConfig - Spring Security-Konfiguration</li>
 * </ul>
 * </p>
 * <p>
 * Architekturdiagramm: docs/architecture/auth-subsystem.md
 * </p>
 */
package com.bankly.security;
```

### Designentscheidungen

Dokumentieren Sie wichtige Architektur- und Designentscheidungen in einem zentralen Verzeichnis:

- Verwenden Sie Architecture Decision Records (ADRs)
- Dokumentieren Sie Alternativen, die in Betracht gezogen wurden
- Begründen Sie, warum eine bestimmte Lösung gewählt wurde

Beispiel für eine ADR-Struktur:
```markdown
# ADR-001: JWT für Authentifizierung verwenden

## Status
Angenommen

## Kontext
Wir benötigen einen Authentifizierungsmechanismus für unsere REST API.

## Entscheidung
Wir werden JWT (JSON Web Tokens) für die Authentifizierung verwenden.

## Begründung
- Stateless-Natur passt zu unserer Microservice-Architektur
- Gute Bibliotheksunterstützung in Spring
- Ermöglicht einfache horizontale Skalierung
- Enthält alle notwendigen Benutzerinformationen

## Konsequenzen
- Token-Invalidierung ist komplexer
- Token-Größe kann bei vielen Claims zunehmen
```

## README und Wiki-Dokumentation

### Projektweite README

Die README.md in der Projektwurzel sollte folgende Informationen enthalten:

- Projektname und Kurzbeschreibung
- Voraussetzungen und Abhängigkeiten
- Setup- und Installationsanweisungen
- Grundlegende Verwendungsbeispiele
- Beitragsrichtlinien
- Lizenzinformationen

### Wiki-Struktur

Strukturieren Sie das Wiki-Dokumentation mit folgenden Bereichen:

1. **Einführung**
   - Projektübersicht
   - Ziele und Vision
   - Systemanforderungen

2. **Entwicklung**
   - Einrichtung der Entwicklungsumgebung
   - Architekturübersicht
   - Coding-Richtlinien
   - Workflow und Prozesse

3. **API-Dokumentation**
   - API-Übersicht
   - Endpunktbeschreibungen
   - Authentifizierung
   - Fehlerbehandlung

4. **Betrieb**
   - Deployment-Anweisungen
   - Konfigurationsoptionen
   - Monitoring und Logging
   - Wartung und Support

## Änderungsdokumentation

### Changelog

Pflegen Sie ein `CHANGELOG.md` in der Projektwurzel:

```markdown
# Changelog
Alle wichtigen Änderungen am Projekt werden in dieser Datei dokumentiert.

## [1.2.0] - 2024-06-01
### Hinzugefügt
- Unterstützung für Multi-Faktor-Authentifizierung
- Neue API-Endpunkte für Benutzereinstellungen

### Geändert
- Verbesserte Fehlerbehandlung in der Transaktionsverarbeitung
- Aktualisierte Abhängigkeiten auf neueste Versionen

### Behoben
- Problem mit Timezone-Handling in Transaktionszeitstempeln

## [1.1.0] - 2024-05-01
...
```

### Release Notes

Erstellen Sie detaillierte Release Notes für jede Version:

- Neue Funktionen mit Benutzervorteilen
- Bekannte Probleme
- Breaking Changes und Migrationspfade
- Performance-Verbesserungen
- Sicherheitsupdates

## Datenmodell-Dokumentation

### Entity-Dokumentation

Dokumentieren Sie Entitäten und ihre Beziehungen:

```java
/**
 * Repräsentiert ein Bankkonto im System.
 * <p>
 * Ein Konto gehört zu genau einem Benutzer, kann aber mehrere Transaktionen haben.
 * Der Kontostand wird als abgeleiteter Wert berechnet und nicht direkt gespeichert.
 * </p>
 * <p>
 * Beziehungen:
 * - ManyToOne: User (Besitzer des Kontos)
 * - OneToMany: Transaction (Transaktionen des Kontos)
 * </p>
 */
@Entity
@Table(name = "accounts")
public class Account {
    // Implementierung
}
```

### Datenbankschema

Dokumentieren Sie das Datenbankschema:

- ER-Diagramme
- Tabellenbeschreibungen
- Indizes und ihre Zwecke
- Fremdschlüsselbeziehungen

Beispiel für Schema-Dokumentation:

```markdown
## Tabelle: accounts

Speichert die Bankkonten der Benutzer.

| Spalte          | Typ         | Beschreibung                           | Indiziert |
|-----------------|-------------|----------------------------------------|-----------|
| id              | UUID        | Primärschlüssel                        | Ja (PK)   |
| account_number  | VARCHAR(20) | Eindeutige Kontonummer                 | Ja (UQ)   |
| user_id         | UUID        | Fremdschlüssel zum Benutzer            | Ja (FK)   |
| account_type    | VARCHAR(20) | Kontotyp (CHECKING, SAVINGS, etc.)     | Ja        |
| created_at      | TIMESTAMP   | Erstellungszeitpunkt                   | Nein      |
| status          | VARCHAR(20) | Kontostatus (ACTIVE, SUSPENDED, etc.)  | Ja        |

### Indizes
- `idx_account_user`: Auf `user_id` zur schnellen Abfrage aller Konten eines Benutzers

### Fremdschlüssel
- `fk_account_user`: `user_id` referenziert `users.id` (CASCADE on DELETE)
```

## Dokumentationsworkflow

### Wann dokumentieren

- **Vor der Implementierung**: Architektur, API-Design, Datenbankschema
- **Während der Implementierung**: Javadocs, API-Spezifikationen
- **Nach der Implementierung**: README-Updates, Wiki-Aktualisierungen, Changelog

### Code Review für Dokumentation

Bei Code-Reviews sollte die Dokumentation explizit überprüft werden:

- Sind alle öffentlichen APIs dokumentiert?
- Sind die Beschreibungen klar und verständlich?
- Wurden die Dokumentationsänderungen in PR-Beschreibungen hervorgehoben?

---

Die konsequente Einhaltung dieser Dokumentationsrichtlinien trägt wesentlich zur Qualität, Verständlichkeit und langfristigen Wartbarkeit des BankLy X Backend-Projekts bei. Dokumentation sollte als integraler Bestandteil des Entwicklungsprozesses und nicht als nachträgliche Aufgabe betrachtet werden.

Bei Fragen oder Vorschlägen zu diesen Richtlinien wenden Sie sich bitte an das Dokumentationsteam.