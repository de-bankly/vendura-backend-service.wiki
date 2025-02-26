# Testrichtlinien

Diese Richtlinien definieren die Teststrategie, Best Practices und Standards für das BankLy X Backend-Projekt. Eine gründliche Testabdeckung ist entscheidend für die Codequalität, Stabilität und langfristige Wartbarkeit unserer Anwendung.

## Inhaltsverzeichnis
- [Testphilosophie](#testphilosophie)
- [Testarten](#testarten)
- [Unit-Tests](#unit-tests)
- [Integrationstests](#integrationstests)
- [API-Tests](#api-tests)
- [Testdaten-Management](#testdaten-management)
- [Testabdeckung](#testabdeckung)
- [Continuous Integration](#continuous-integration)
- [Mocking-Richtlinien](#mocking-richtlinien)
- [Testbenennungskonventionen](#testbenennungskonventionen)

## Testphilosophie

Unsere Testphilosophie basiert auf folgenden Grundsätzen:

- **Test-First-Entwicklung**: Schreiben Sie Tests vor oder parallel zur Implementierung, nicht als Nachgedanken
- **Schnelles Feedback**: Tests sollen schnell ausführbar sein, um unmittelbares Feedback zu geben
- **Testpyramide**: Viele Unit-Tests, weniger Integrationstests, noch weniger End-to-End-Tests
- **Isolierte Tests**: Tests sollten unabhängig voneinander ausführbar sein
- **Lesbarkeit**: Tests dienen auch als Dokumentation und sollten leicht verständlich sein

## Testarten

### Unit-Tests
Testen einzelner Klassen oder Methoden in Isolation.

### Integrationstests
Testen der Interaktion zwischen verschiedenen Komponenten.

### API-Tests
Testen der API-Endpunkte über HTTP.

### Leistungstests
Testen des Verhaltens unter Last.

## Unit-Tests

### Frameworks und Tools
- **JUnit 5**: Test-Framework
- **Mockito**: Mocking-Framework
- **AssertJ**: Für ausdrucksstarke Assertions

### Struktur eines Unit-Tests

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    private UserRepository userRepository;
    
    @Mock
    private PasswordEncoder passwordEncoder;
    
    @InjectMocks
    private UserService userService;
    
    @Test
    void createUser_WithValidData_ShouldCreateAndReturnUser() {
        // Arrange
        CreateUserDTO createUserDTO = new CreateUserDTO();
        createUserDTO.setEmail("test@example.com");
        createUserDTO.setPassword("securePassword");
        createUserDTO.setFirstName("John");
        createUserDTO.setLastName("Doe");
        
        User savedUser = new User();
        savedUser.setId(UUID.randomUUID());
        savedUser.setEmail(createUserDTO.getEmail());
        savedUser.setFirstName(createUserDTO.getFirstName());
        savedUser.setLastName(createUserDTO.getLastName());
        
        when(passwordEncoder.encode(createUserDTO.getPassword())).thenReturn("encodedPassword");
        when(userRepository.save(any(User.class))).thenReturn(savedUser);
        
        // Act
        User result = userService.createUser(createUserDTO);
        
        // Assert
        assertThat(result).isNotNull();
        assertThat(result.getId()).isNotNull();
        assertThat(result.getEmail()).isEqualTo(createUserDTO.getEmail());
        
        // Verify
        verify(passwordEncoder).encode(createUserDTO.getPassword());
        verify(userRepository).save(any(User.class));
    }
    
    @Test
    void findUserById_WithNonExistingId_ShouldThrowException() {
        // Arrange
        UUID id = UUID.randomUUID();
        when(userRepository.findById(id)).thenReturn(Optional.empty());
        
        // Act & Assert
        assertThatThrownBy(() -> userService.findUserById(id))
            .isInstanceOf(ResourceNotFoundException.class)
            .hasMessageContaining("User not found");
            
        verify(userRepository).findById(id);
    }
}
```

### Best Practices für Unit-Tests

1. **Einzelne Verantwortlichkeit**: Jeder Test sollte einen spezifischen Aspekt testen
2. **Unabhängigkeit**: Tests dürfen nicht voneinander abhängen
3. **Determinismus**: Tests müssen konsistent dieselben Ergebnisse liefern
4. **Schnelligkeit**: Unit-Tests sollten schnell ausgeführt werden
5. **Verständlichkeit**: Das Arrange-Act-Assert Pattern verwenden
6. **Aussagekräftige Namen**: Testmethoden sollten beschreiben, was getestet wird

## Integrationstests

### Framework und Setup

Für Integrationstests verwenden wir Spring Boot Test mit TestContainers für die Datenbank:

```java
@SpringBootTest
@Testcontainers
class UserRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:14.5")
            .withDatabaseName("bankly_test")
            .withUsername("test")
            .withPassword("test");
    
    @DynamicPropertySource
    static void registerPgProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
    
    @Autowired
    private UserRepository userRepository;
    
    @Autowired
    private EntityManager entityManager;
    
    @Test
    void findByEmail_ShouldReturnUser() {
        // Arrange
        User user = new User();
        user.setEmail("integration@test.com");
        user.setPassword("password");
        user.setFirstName("Integration");
        user.setLastName("Test");
        
        entityManager.persist(user);
        entityManager.flush();
        
        // Act
        Optional<User> found = userRepository.findByEmail("integration@test.com");
        
        // Assert
        assertThat(found).isPresent();
        assertThat(found.get().getEmail()).isEqualTo("integration@test.com");
    }
}
```

### Best Practices für Integrationstests

1. **Isolierte Testdatenbank**: Verwenden Sie TestContainers für isolierte Datenbanktests
2. **Teilen der Container**: Verwenden Sie `@Container` auf statischen Feldern, um Container zu teilen
3. **Datenbank-Cleanup**: Stellen Sie sicher, dass nach Tests aufgeräumt wird
4. **Parallelisierung**: Integrationstests sind in der Regel langsamer, sollten aber parallelisierbar sein
5. **Begrenzte Scope**: Testen Sie spezifische Integrationen, nicht das gesamte System

## API-Tests

API-Tests verwenden Spring's MockMvc oder RestAssured:

```java
@SpringBootTest
@AutoConfigureMockMvc
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;
    
    @Autowired
    private ObjectMapper objectMapper;
    
    @MockBean
    private UserService userService;
    
    @Test
    void createUser_ShouldReturnCreated() throws Exception {
        // Arrange
        CreateUserDTO createUserDTO = new CreateUserDTO();
        createUserDTO.setEmail("test@example.com");
        createUserDTO.setPassword("Password123");
        createUserDTO.setFirstName("John");
        createUserDTO.setLastName("Doe");
        
        UserDTO createdUser = new UserDTO();
        createdUser.setId(UUID.randomUUID());
        createdUser.setEmail(createUserDTO.getEmail());
        createdUser.setFirstName(createUserDTO.getFirstName());
        createdUser.setLastName(createUserDTO.getLastName());
        
        when(userService.createUser(any(CreateUserDTO.class))).thenReturn(createdUser);
        
        // Act & Assert
        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(createUserDTO)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").exists())
            .andExpect(jsonPath("$.email").value(createUserDTO.getEmail()))
            .andExpect(jsonPath("$.firstName").value(createUserDTO.getFirstName()))
            .andExpect(jsonPath("$.lastName").value(createUserDTO.getLastName()));
            
        verify(userService).createUser(any(CreateUserDTO.class));
    }
    
    @Test
    void getUser_WithNonExistingId_ShouldReturnNotFound() throws Exception {
        // Arrange
        UUID id = UUID.randomUUID();
        when(userService.findUserById(id)).thenThrow(new ResourceNotFoundException("User not found"));
        
        // Act & Assert
        mockMvc.perform(get("/api/v1/users/{id}", id))
            .andExpect(status().isNotFound())
            .andExpect(jsonPath("$.message").value("User not found"));
            
        verify(userService).findUserById(id);
    }
}
```

### Best Practices für API-Tests

1. **HTTP-Statuscodes prüfen**: Überprüfen Sie die korrekten HTTP-Statuscodes
2. **Response-Format validieren**: Überprüfen Sie die Struktur und den Inhalt der Antwort
3. **Fehlerszenarien testen**: Testen Sie sowohl erfolgreiche als auch fehlerhafte Anfragen
4. **Header und Cookies**: Testen Sie auch Request-/Response-Header und Cookies
5. **Validierung testen**: Prüfen Sie die Eingabevalidierung

## Testdaten-Management

### Test-Fixtures

Verwenden Sie Testfabriken oder Builder, um Testdaten zu erstellen:

```java
public class UserTestFactory {
    
    public static User createDefaultUser() {
        User user = new User();
        user.setId(UUID.randomUUID());
        user.setEmail("default@example.com");
        user.setFirstName("Default");
        user.setLastName("User");
        user.setPassword("encodedPassword");
        user.setCreatedAt(LocalDateTime.now());
        user.setStatus(UserStatus.ACTIVE);
        return user;
    }
    
    public static User createUserWithEmail(String email) {
        User user = createDefaultUser();
        user.setEmail(email);
        return user;
    }
    
    public static CreateUserDTO createDefaultUserDTO() {
        CreateUserDTO dto = new CreateUserDTO();
        dto.setEmail("default@example.com");
        dto.setFirstName("Default");
        dto.setLastName("User");
        dto.setPassword("Password123");
        return dto;
    }
}
```

### Testdatenbank-Management

1. **Flyway für Schema**: Verwenden Sie Flyway-Migrationsskripte auch in Tests
2. **Testdaten-Skripts**: Laden Sie Testdaten mit SQL-Skripten oder programmatisch:

```java
@Sql(scripts = {"/sql/cleanup.sql", "/sql/test-users.sql"})
@Test
void findAllActiveUsers_ShouldReturnOnlyActiveUsers() {
    // Test-Implementierung
}
```

## Testabdeckung

### Abdeckungsziele

- **Unit-Tests**: Mindestens 80% Codeabdeckung für Services und Repositories
- **Integrationstests**: Kritische Pfade und Komponenteninteraktionen
- **API-Tests**: Alle API-Endpunkte und Geschäftsprozesse

### Messung der Testabdeckung

Wir verwenden JaCoCo für die Testabdeckungsanalyse:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.8</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### Abdeckungsregeln
- Neue Features müssen mit Tests geliefert werden
- PRs werden abgelehnt, wenn die Testabdeckung sinkt
- Ausnahmen von Abdeckungsregeln müssen dokumentiert werden

## Continuous Integration

### Automatisiertes Testen

Tests werden automatisch in der CI-Pipeline ausgeführt:

```yaml
# GitHub Actions example
name: Java CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
        cache: maven
    - name: Test with Maven
      run: mvn -B test
    - name: Generate JaCoCo Report
      run: mvn jacoco:report
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
```

### Qualitätsregeln

- Tests müssen bestanden werden, bevor ein PR zusammengeführt werden kann
- Testabdeckung sollte nicht unter festgelegte Schwellen fallen
- Lange Testlaufzeiten sollten untersucht und optimiert werden

## Mocking-Richtlinien

### Was zu mocken ist

- Externe Dienste und APIs
- Datenbanken in Unit-Tests
- Komponenten außerhalb des Testbereichs

### Was nicht zu mocken ist

- Die zu testende Komponente selbst
- Value Objects und einfache POJOs
- Hilfsmethoden ohne Seiteneffekte

### Mockito-Best-Practices

```java
// Mockito-Setup
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {

    @Mock
    private PaymentGateway paymentGateway;
    
    @Mock
    private TransactionRepository transactionRepository;
    
    @InjectMocks
    private PaymentService paymentService;
    
    @Test
    void processPayment_ShouldHandleGatewayTimeout() {
        // Arrange
        PaymentRequest request = new PaymentRequest(100.0, "EUR", "4111111111111111");
        
        when(paymentGateway.processPayment(any(PaymentRequest.class)))
            .thenThrow(new GatewayTimeoutException("Connection timeout"));
        
        // Act & Assert
        assertThatThrownBy(() -> paymentService.processPayment(request))
            .isInstanceOf(PaymentProcessingException.class)
            .hasMessageContaining("Gateway timeout");
            
        // Verify retry logic
        verify(paymentGateway, times(3)).processPayment(any(PaymentRequest.class));
        verify(transactionRepository, never()).save(any(Transaction.class));
    }
}
```

## Testbenennungskonventionen

### Methoden-Namensgebung

Testmethoden sollten nach dem folgenden Muster benannt werden:
`methodName_testCondition_expectedBehavior`

Beispiele:
- `createUser_WithValidData_ShouldSucceed`
- `findUserById_WithNonExistingId_ShouldThrowException`
- `processTransaction_WhenBalanceInsufficient_ShouldRejectWithError`

### Klassen-Namensgebung

Testklassen sollten denselben Namen wie die zu testende Klasse haben, mit dem Suffix "Test":
- `UserService` → `UserServiceTest`
- `TransactionController` → `TransactionControllerTest`

### Testorganisation

Organisieren Sie Tests in Unterklassen oder durch beschreibende Methodennamen:

```java
class UserServiceTest {

    // Setup code...
    
    @Nested
    class CreateUserTests {
        @Test
        void withValidData_ShouldCreateUser() {
            // Test-Implementierung
        }
        
        @Test
        void withExistingEmail_ShouldThrowException() {
            // Test-Implementierung
        }
    }
    
    @Nested
    class FindUserTests {
        @Test
        void byId_WhenUserExists_ShouldReturnUser() {
            // Test-Implementierung
        }
        
        @Test
        void byEmail_WhenUserDoesNotExist_ShouldReturnEmpty() {
            // Test-Implementierung
        }
    }
}
```

## Spezifische Testtechniken

### Parameterisierte Tests

Für Testfälle mit mehreren Eingabewerten:

```java
@ParameterizedTest
@CsvSource({
    "john.doe@example.com, true",
    "invalid-email, false",
    "missing@domain, false",
    "user@bankly.com, true"
})
void validateEmail_ShouldReturnExpectedResult(String email, boolean expected) {
    // Arrange
    ValidationService validationService = new ValidationService();
    
    // Act
    boolean result = validationService.isValidEmail(email);
    
    // Assert
    assertThat(result).isEqualTo(expected);
}
```

### Exception-Tests

Zum Testen von Ausnahmen:

```java
@Test
void transfer_WithInsufficientFunds_ShouldThrowException() {
    // Arrange
    Account sourceAccount = AccountTestFactory.createWithBalance(BigDecimal.valueOf(50));
    Account targetAccount = AccountTestFactory.createDefault();
    BigDecimal amount = BigDecimal.valueOf(100);
    
    when(accountRepository.findById(sourceAccount.getId())).thenReturn(Optional.of(sourceAccount));
    when(accountRepository.findById(targetAccount.getId())).thenReturn(Optional.of(targetAccount));
    
    // Act & Assert
    assertThatExceptionOfType(InsufficientFundsException.class)
        .isThrownBy(() -> transferService.transfer(sourceAccount.getId(), targetAccount.getId(), amount))
        .withMessageContaining("Insufficient funds")
        .withMessageContaining(sourceAccount.getId().toString());
}
```

---

Diese Testrichtlinien dienen als Grundlage für eine konsistente und effektive Teststrategie im BankLy X Backend-Projekt. Jeder Entwickler sollte sich mit diesen Richtlinien vertraut machen und sie als integralen Bestandteil des Entwicklungsprozesses betrachten.

Qualitativ hochwertige Tests führen zu robusterem Code, weniger Produktionsproblemen und einer verbesserten Entwicklererfahrung. Sie sind keine optionale Aufgabe, sondern ein essentieller Teil unserer Softwareentwicklung.

Bei Fragen oder Vorschlägen zu diesen Richtlinien wenden Sie sich bitte an das QA-Team.