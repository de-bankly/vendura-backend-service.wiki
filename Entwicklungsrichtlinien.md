# Entwicklungsrichtlinien

Diese Richtlinien bieten einen verbindlichen Rahmen für die Entwicklung des BankLy X Backend-Systems. Die Einhaltung dieser Standards gewährleistet eine hohe Codequalität, Wartbarkeit und Einheitlichkeit im gesamten Projekt.

## Inhaltsverzeichnis
- [Allgemeine Java-Prinzipien](#allgemeine-java-prinzipien)
- [Spring-spezifische Richtlinien](#spring-spezifische-richtlinien)
- [Datenbankzugriff und JPA-Nutzung](#datenbankzugriff-und-jpa-nutzung)
- [API-Design](#api-design)
- [Sicherheitsrichtlinien](#sicherheitsrichtlinien)
- [Logging](#logging)
- [Fehlerbehandlung](#fehlerbehandlung)
- [Code-Formatierung](#code-formatierung)

## Allgemeine Java-Prinzipien

### Codestruktur und Organisation

- **Paketstrategie**: Verwenden Sie eine feature-basierte Paketstruktur mit DDD-Ansatz
  ```
  com.bankly.service
  ├── user/
  │   ├── api/           # Controller
  │   ├── domain/        # Domänenmodelle
  │   ├── service/       # Geschäftslogik
  │   └── repository/    # Datenzugriff
  ```

- **Dateigröße**: Klassen sollten in der Regel nicht mehr als 500 Zeilen umfassen
- **Methodengröße**: Methoden sollten in der Regel nicht mehr als 30 Zeilen umfassen

### Namenskonventionen

- **Klassen**: PascalCase (z.B. `UserService`, `TransactionController`)
- **Methoden und Variablen**: camelCase (z.B. `findByUsername`, `transactionAmount`)
- **Konstanten**: UPPER_SNAKE_CASE (z.B. `MAX_RETRY_ATTEMPTS`)
- **Packages**: Alle Kleinbuchstaben, kurz und aussagekräftig (z.B. `com.bankly.service.user`)

### Kommentierung

- Verwenden Sie JavaDoc für öffentliche APIs
- Kommentieren Sie komplexe Geschäftslogik, nicht offensichtliche Entscheidungen und Workarounds
- Klassen sollten einen JavaDoc-Kommentar haben, der den Zweck erklärt:

```java
/**
 * Verwaltet Benutzerauthentifizierung und -autorisierung.
 * Dieser Service interagiert mit dem User-Repository und dem Security-Subsystem.
 */
@Service
public class UserAuthenticationService {
    // ...
}
```

### Best Practices

- **Unveränderlichkeit**: Bevorzugen Sie unveränderliche (immutable) Objekte wo möglich
- **Defensive Programmierung**: Validieren Sie Eingaben frühzeitig und explizit
- **Fail-Fast-Prinzip**: Lassen Sie Ihren Code früh scheitern, anstatt fehlerhafte Zustände zu propagieren
- **DRY-Prinzip**: Don't Repeat Yourself - extrahieren Sie doppelten Code
- **SOLID-Prinzipien**: Befolgen Sie die SOLID-Prinzipien für objektorientiertes Design

## Spring-spezifische Richtlinien

### Controller

- Controller sollten schlank sein und nur für Routing, Request-Validierung und Response-Mapping verwendet werden
- Verwenden Sie `@RestController` für RESTful APIs
- Strukturieren Sie Ihre REST-Endpoints nach REST-Prinzipien:

```java
@RestController
@RequestMapping("/api/v1/users")
public class UserController {

    @GetMapping("/{id}")
    public ResponseEntity<UserDTO> getUser(@PathVariable("id") UUID id) {
        // ...
    }

    @PostMapping
    public ResponseEntity<UserDTO> createUser(@Valid @RequestBody CreateUserDTO user) {
        // ...
    }
}
```

- Verwenden Sie angemessene HTTP-Statuscodes:
  - 200: Erfolgreiche Operation mit Rückgabewert
  - 201: Ressource erfolgreich erstellt
  - 204: Erfolgreiche Operation ohne Rückgabewert
  - 400: Fehlerhafte Anfrage
  - 401: Nicht authentifiziert
  - 403: Nicht autorisiert
  - 404: Ressource nicht gefunden
  - 500: Interner Serverfehler

### Services

- Services enthalten die Geschäftslogik der Anwendung
- Ein Service soll eine einzige Verantwortung haben (Single Responsibility Principle)
- Verwenden Sie Konstruktor-Injection anstelle von Field-Injection:

```java
// Gut
@Service
public class UserService {
    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    @Autowired
    public UserService(UserRepository userRepository, PasswordEncoder passwordEncoder) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }
}

// Vermeiden
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private PasswordEncoder passwordEncoder;
}
```

- Services sollten transaktional sein, wo angemessen:

```java
@Service
public class TransactionService {
    
    @Transactional
    public TransactionResult processTransaction(TransactionRequest request) {
        // ...
    }
}
```

### Repositories

- Nutzen Sie Spring Data JPA für Datenbankzugriffe
- Definieren Sie sinnvolle Query-Methoden für komplexe Abfragen
- Verwenden Sie `Optional<>` für Einzelergebnisse, die auch leer sein können:

```java
public interface UserRepository extends JpaRepository<User, UUID> {
    Optional<User> findByEmail(String email);
    List<User> findByLastNameOrderByFirstNameAsc(String lastName);
    
    @Query("SELECT u FROM User u WHERE u.lastLoginDate < :date")
    List<User> findInactiveUsers(@Param("date") LocalDateTime date);
}
```

## Datenbankzugriff und JPA-Nutzung

### Entitätsdesign

- Verwenden Sie `@Entity` für JPA-Entitäten
- Implementieren Sie `equals()` und `hashCode()` basierend auf Business-Keys oder IDs
- Strukturieren Sie Beziehungen zwischen Entitäten sorgfältig:

```java
@Entity
@Table(name = "accounts")
public class Account {
    
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;
    
    @Column(nullable = false)
    private String accountNumber;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
    
    @OneToMany(mappedBy = "account", cascade = CascadeType.ALL, orphanRemoval = true)
    private Set<Transaction> transactions = new HashSet<>();
}
```

### Datenbankzugriffsmuster

- Vermeiden Sie N+1 Abfragen durch Verwendung von JOIN FETCH für kritische Pfade
- Verwenden Sie Paginierung für große Ergebnismengen:

```java
@GetMapping
public ResponseEntity<Page<UserDTO>> getAllUsers(
        @RequestParam(defaultValue = "0") int page, 
        @RequestParam(defaultValue = "20") int size) {
    
    Pageable pageable = PageRequest.of(page, size, Sort.by("lastName").ascending());
    Page<User> users = userRepository.findAll(pageable);
    Page<UserDTO> userDTOs = users.map(userMapper::toDTO);
    return ResponseEntity.ok(userDTOs);
}
```

- Erwägen Sie native Queries für komplexe oder leistungskritische Abfragen

## API-Design

- Folgen Sie REST-Prinzipien:
  - Verwenden Sie Substantive, nicht Verben (z.B. `/users`, nicht `/getUsers`)
  - Nutzen Sie HTTP-Methoden angemessen (GET, POST, PUT, DELETE)
  - Struktur von Collections: `/users` und `/users/{id}`
  - Verwenden Sie Query-Parameter für Filterung, Sortierung und Paginierung

- Verwenden Sie DTOs (Data Transfer Objects) für Ein- und Ausgaben:

```java
public class CreateUserDTO {
    @NotNull @Size(min = 2, max = 50)
    private String firstName;
    
    @NotNull @Size(min = 2, max = 50)
    private String lastName;
    
    @NotNull @Email
    private String email;
    
    @NotNull @Size(min = 8)
    private String password;
    
    // Getter und Setter
}

public class UserDTO {
    private UUID id;
    private String firstName;
    private String lastName;
    private String email;
    
    // Getter und Setter
}
```

- Nutzen Sie MapStruct für Objekt-Mapping zwischen Entitäten und DTOs:

```java
@Mapper(componentModel = "spring")
public interface UserMapper {
    UserDTO toDTO(User user);
    User toEntity(CreateUserDTO createUserDTO);
}
```

## Sicherheitsrichtlinien

- Verwenden Sie immer HTTPS in Produktionsumgebungen
- Speichern Sie niemals Passwörter im Klartext, verwenden Sie BCrypt
- Implementieren Sie Rate-Limiting für kritische Endpunkte
- Verwenden Sie JWT oder OAuth 2.0 für Authentifizierung, keine Sessions
- Validieren Sie alle Benutzereingaben serverseitig
- Implementieren Sie angemessene Autorisierungsprüfungen mit Method Security:

```java
@PreAuthorize("hasRole('ADMIN') or @userSecurity.isOwner(authentication, #userId)")
public UserDTO getUserById(UUID userId) {
    // ...
}
```

## Logging

- Verwenden Sie SLF4J als Logging-Fassade
- Nutzen Sie angemessene Log-Level:
  - ERROR: Fehler, die den Systembetrieb stören
  - WARN: Probleme, die nicht kritisch sind, aber Aufmerksamkeit erfordern
  - INFO: Wichtige Betriebsinformationen
  - DEBUG: Detaillierte Informationen für Entwickler
  - TRACE: Sehr detaillierte Debugging-Informationen

```java
private static final Logger log = LoggerFactory.getLogger(UserService.class);

public void processImportantOperation() {
    log.info("Starting important operation");
    try {
        // Operation durchführen
        log.debug("Operation details: {}", details);
    } catch (Exception e) {
        log.error("Failed to perform operation", e);
        throw e;
    }
}
```

- Loggen Sie keine sensiblen Daten (Passwörter, Tokens, PII)

## Fehlerbehandlung

- Verwenden Sie eine zentrale Fehlerbehandlung mit `@ControllerAdvice`:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(ResourceNotFoundException ex) {
        ErrorResponse error = new ErrorResponse("RESOURCE_NOT_FOUND", ex.getMessage());
        return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationExceptions(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(error -> 
            errors.put(error.getField(), error.getDefaultMessage()));
            
        ErrorResponse error = new ErrorResponse("VALIDATION_FAILED", "Validation failed", errors);
        return new ResponseEntity<>(error, HttpStatus.BAD_REQUEST);
    }
    
    // Weitere Handler
}
```

- Erstellen Sie spezifische Ausnahmen für verschiedene Fehlerszenarien:

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String resourceName, String fieldName, Object fieldValue) {
        super(String.format("%s not found with %s: '%s'", resourceName, fieldName, fieldValue));
    }
}
```

## Code-Formatierung

- Verwenden Sie den Google Java Style Guide
- Konfigurieren Sie Ihre IDE entsprechend
- Verwenden Sie Checkstyle zur Durchsetzung von Stilregeln
- Benutzen Sie 4 Leerzeichen zur Einrückung, keine Tabs

---

Diese Richtlinien bilden die Grundlage für die Backend-Entwicklung bei BankLy X. Sie werden regelmäßig aktualisiert, um Best Practices und neue Erkenntnisse zu berücksichtigen.

Bei Fragen oder Vorschlägen zu diesen Richtlinien wenden Sie sich bitte an das Backend-Architekturteam.