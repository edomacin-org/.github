# eDomacin – Code of Conduct & Contributing Guidelines

> This document applies to all repositories under the **eDomacin** organization:
> `backend-infra`, `analytics-api`, `forum-api`, `market-api`

---

## Table of Contents

1. [Team Principles](#1-team-principles)
2. [Git Workflow](#2-git-workflow)
3. [Commit Convention](#3-commit-convention)
4. [Pull Request Process](#4-pull-request-process)
5. [Java & Spring Boot Standards](#5-java--spring-boot-standards)
6. [Maven Project Structure](#6-maven-project-structure)
7. [Testing Standards](#7-testing-standards)
8. [Documentation Standards](#8-documentation-standards)
9. [Security Rules](#9-security-rules)
10. [Definition of Done](#10-definition-of-done)

---

## 1. Team Principles

- **Communication is mandatory.** If you are blocked or running late — tell the team. Do not wait for stand-up.
- **Code review is not an attack.** Every PR must go through review. Comments are constructive, not personal.
- **No "works on my machine".** Everything must be reproducible locally and in CI.
- **Document while you write.** A task is not done until it is documented.
- **Never push directly to `main` or `develop`.** Ever. No exceptions.

---

## 2. Git Workflow

We use **Git Flow** with the following branches:

```
main          → production (merge only from release or hotfix)
develop       → active development branch
feature/*     → new features
fix/*         → bug fixes
hotfix/*      → urgent production fixes (branched from main)
release/*     → release preparation (branched from develop)
chore/*       → tooling, dependency updates, refactoring without logic changes
```

### Branching rules

```bash
# Create a feature branch
git checkout develop
git pull origin develop
git checkout -b feature/123-short-feature-name

# Create a hotfix branch
git checkout main
git pull origin main
git checkout -b hotfix/456-short-description
```

- Branch names must always include a **ticket number** (e.g. `123`) and a **short kebab-case description**.
- Branches are deleted after merging.
- Never rebase `develop` or `main`.

---

## 3. Commit Convention

We follow the **Conventional Commits** standard:

```
<type>(scope): <short description in imperative mood>

[optional body]

[optional footer: #123]
```

### Allowed types

| Type       | When to use                                          |
|------------|------------------------------------------------------|
| `feat`     | New feature                                          |
| `fix`      | Bug fix                                              |
| `refactor` | Code refactoring without behavior change             |
| `test`     | Adding or updating tests                             |
| `docs`     | Documentation only                                   |
| `chore`    | Build, dependencies, tooling                         |
| `perf`     | Performance improvement                              |
| `ci`       | CI/CD changes                                        |
| `revert`   | Revert a previous commit                             |

### Examples

```
feat(market): add product listing pagination endpoint

fix(forum): resolve NPE when post author is deleted

refactor(analytics): extract metric aggregation to service layer

test(market): add unit tests for price calculation service

chore(deps): bump spring-boot to 3.3.1

docs(api): add OpenAPI description for /market/products endpoint
```

### Rules

- Description must be in **imperative mood**, lowercase, with no trailing period.
- Scope is the module or package name (`market`, `forum`, `analytics`, `infra`, `auth`).
- Maximum **72 characters** in the first line.
- Reference the ticket in the footer: `Refs: #123` or `Closes: #123`.

---

## 4. Pull Request Process

### Opening a PR

- PRs target `develop` (except hotfixes, which target `main`).
- PR title follows the commit convention: `feat(forum): add thread pinning`.
- Every PR **must** include:
  - A description of what was done and why
  - A link to the ticket (`Closes #XXX`)
  - How to test (local steps or curl examples)
  - Checklist confirming tests pass and documentation is updated

### PR Template (`.github/pull_request_template.md`)

```markdown
## What was done
<!-- Briefly describe the change -->

## Why
<!-- Context and motivation -->

## How to test
<!-- Steps for manual testing -->

## Checklist
- [ ] Tests pass (`mvn test`)
- [ ] Checkstyle passes (`mvn checkstyle:check`)
- [ ] JavaDoc added for public API
- [ ] `application.properties` not modified (env-specific config goes in env vars)
- [ ] No hardcoded secrets, URLs, or passwords
```

### Review

- **Minimum 1 approval** is required before merging.
- Reviewers should respond within **1 business day**.
- Use labels: `needs-review`, `needs-changes`, `approved`, `WIP`.
- `WIP` PRs are not reviewed until the label is removed.

### Merge

- Use **Squash and Merge** for feature branches.
- Use **Merge Commit** for release and hotfix branches.
- The PR author is responsible for merging after approval.

---

## 5. Java & Spring Boot Standards

### General

- Java version: **Java 21** (LTS)
- Spring Boot version: **3.3.x** or newer
- Use **records** for DTOs (Java 16+)
- Use **sealed classes** where it makes sense to model a restricted set of types
- Prefer **`var`** for local variables when the type is obvious from context

### Naming conventions

| Element              | Convention                          | Example                         |
|----------------------|-------------------------------------|---------------------------------|
| Classes              | PascalCase                          | `ProductListingService`         |
| Interfaces           | PascalCase                          | `MarketRepository`              |
| Methods              | camelCase, verb-first               | `findActiveListings()`          |
| Variables            | camelCase                           | `totalPrice`                    |
| Constants            | UPPER_SNAKE_CASE                    | `MAX_PAGE_SIZE`                 |
| Packages             | lowercase, no underscores           | `org.edomacin.market.service`    |
| Endpoint URLs        | kebab-case, plural nouns            | `/api/v1/product-listings`      |
| DB tables/columns    | snake_case                          | `product_listing`, `created_at` |
| Config property keys | kebab-case in `application.yml`     | `edomacin.market.max-results`   |

### Package structure per module

```
org.edomacin.<module>
├── config/          # Spring @Configuration classes
├── controller/      # REST controllers (@RestController)
├── service/         # Business logic (interface + impl)
├── repository/      # Spring Data repositories
├── domain/          # JPA entities
├── dto/             # Request/Response DTOs (Java records)
├── mapper/          # MapStruct mappers
├── exception/       # Custom exceptions and GlobalExceptionHandler
├── security/        # Security configuration (if applicable)
└── util/            # Static utility methods
```

### Controllers

```java
// ✅ Correct
@RestController
@RequestMapping("/api/v1/products")
@RequiredArgsConstructor
@Tag(name = "Products", description = "Product listing management")
public class ProductController {

    private final ProductService productService;

    @GetMapping
    public ResponseEntity<Page<ProductResponse>> getProducts(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        return ResponseEntity.ok(productService.findAll(PageRequest.of(page, size)));
    }
}

// ❌ Wrong — logic in controller, direct repository access, field injection
@RestController
public class ProductController {
    @Autowired
    ProductRepository repo;

    @GetMapping("/products")
    public List<Product> get() {
        return repo.findAll(); // returning domain object directly
    }
}
```

### Services

```java
// ✅ Interface + implementation
public interface ProductService {
    Page<ProductResponse> findAll(Pageable pageable);
    ProductResponse findById(Long id);
}

@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ProductServiceImpl implements ProductService {

    private final ProductRepository productRepository;
    private final ProductMapper productMapper;

    @Override
    public Page<ProductResponse> findAll(Pageable pageable) {
        return productRepository.findAll(pageable)
                .map(productMapper::toResponse);
    }
}
```

### DTOs — Java Records

```java
// Request
public record CreateProductRequest(
        @NotBlank String name,
        @NotNull @DecimalMin("0.0") BigDecimal price,
        @NotNull Long categoryId
) {}

// Response
public record ProductResponse(
        Long id,
        String name,
        BigDecimal price,
        String categoryName,
        LocalDateTime createdAt
) {}
```

### Forbidden practices

```java
// ❌ Field injection
@Autowired
private ProductService productService;

// ✅ Constructor injection (via @RequiredArgsConstructor)
private final ProductService productService;

// ❌ Returning null from a service
public Product find(Long id) { return null; }

// ✅ Optional or custom exception
public ProductResponse findById(Long id) {
    return productRepository.findById(id)
            .map(productMapper::toResponse)
            .orElseThrow(() -> new ResourceNotFoundException("Product", id));
}

// ❌ System.out.println
System.out.println("Debug: " + product);

// ✅ SLF4J logger
private static final Logger log = LoggerFactory.getLogger(ProductService.class);
log.debug("Fetching product with id: {}", id);
```

### Exception handling

```java
// Centralized in GlobalExceptionHandler
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(new ErrorResponse(ex.getMessage(), "NOT_FOUND"));
    }
}

// Standard ErrorResponse record
public record ErrorResponse(String message, String code, Instant timestamp) {
    public ErrorResponse(String message, String code) {
        this(message, code, Instant.now());
    }
}
```

---

## 6. Maven Project Structure

### `pom.xml` rules

- Every repo's **parent POM** inherits from `spring-boot-starter-parent`.
- Dependency versions go into `<dependencyManagement>` or as Maven properties.
- **Never use** `SNAPSHOT` versions on `develop` or `main`.
- Plugin versions must be explicitly defined.

```xml
<properties>
    <java.version>21</java.version>
    <mapstruct.version>1.6.0</mapstruct.version>
    <lombok.version>1.18.32</lombok.version>
    <!-- Other versions here -->
</properties>
```

### Required plugins

```xml
<build>
    <plugins>
        <!-- Compiler with annotation processing -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <source>21</source>
                <target>21</target>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                    </path>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>

        <!-- Checkstyle — mandatory -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-checkstyle-plugin</artifactId>
            <version>3.4.0</version>
            <configuration>
                <configLocation>checkstyle.xml</configLocation>
                <failsOnError>true</failsOnError>
            </configuration>
        </plugin>

        <!-- Surefire for unit tests -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-surefire-plugin</artifactId>
            <configuration>
                <includes>
                    <include>**/*Test.java</include>
                    <include>**/*Tests.java</include>
                </includes>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### Maven lifecycle commands

```bash
mvn clean verify          # Full build + all tests + checkstyle (run before every PR)
mvn test                  # Unit tests only
mvn test -Dtest=FooTest   # Single test class
mvn spring-boot:run       # Run locally
mvn dependency:tree       # Inspect dependency tree
```

---

## 7. Testing Standards

### Rules

- **Every service method** must have a unit test.
- **Every endpoint** must have an integration test.
- Minimum code coverage target: **80%** on the service layer.
- Tests are named: `should<ExpectedBehavior>_when<Condition>`.

### Unit test example (JUnit 5 + Mockito)

```java
@ExtendWith(MockitoExtension.class)
class ProductServiceTest {

    @Mock
    private ProductRepository productRepository;

    @Mock
    private ProductMapper productMapper;

    @InjectMocks
    private ProductServiceImpl productService;

    @Test
    void shouldThrowNotFoundException_whenProductDoesNotExist() {
        // Arrange
        given(productRepository.findById(99L)).willReturn(Optional.empty());

        // Act & Assert
        assertThatThrownBy(() -> productService.findById(99L))
                .isInstanceOf(ResourceNotFoundException.class)
                .hasMessageContaining("99");
    }
}
```

### Integration test example (Spring Boot Test + Testcontainers)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class ProductControllerIT {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    private TestRestTemplate restTemplate;

    @Test
    void shouldReturnProductList_whenGetProducts() {
        var response = restTemplate.getForEntity("/api/v1/products", String.class);
        assertThat(response.getStatusCode()).isEqualTo(HttpStatus.OK);
    }
}
```

---

## 8. Documentation Standards

### Required

- **Every public API endpoint** must have OpenAPI annotations (`@Operation`, `@ApiResponse`).
- **Every public interface method** must have JavaDoc.
- **README.md** must be kept up to date with every release and must contain:
  - Module description
  - Local setup instructions (`mvn spring-boot:run` or Docker commands)
  - Environment variables list (names only, no values)
  - Link to the OpenAPI Swagger UI

### JavaDoc example

```java
/**
 * Finds all active product listings with an optional category filter.
 *
 * @param pageable    pagination and sorting parameters
 * @param categoryId  optional category filter; if null, all categories are returned
 * @return paginated list of product responses
 * @throws CategoryNotFoundException if the specified categoryId does not exist
 */
Page<ProductResponse> findAll(Pageable pageable, @Nullable Long categoryId);
```

---

## 9. Security Rules

- **Never** commit: passwords, API keys, JWT secrets, or DB URLs with credentials.
- All secrets go into environment variables or Vault — never in a committed `application.properties`.
- `.gitignore` must block: `.env`, `*.env`, `application-local.yml`, `application-secret.yml`.
- Dependency vulnerability scanning runs automatically in CI (`mvn dependency-check:check`).
- Every endpoint must be explicitly permitted in the Spring Security configuration — **no wildcard permit-all in production**.

```bash
# Scan for secrets before committing (install git-secrets or trufflehog)
git secrets --scan
```

---

## 10. Definition of Done

A task or ticket is considered complete only when **all** of the following are true:

- [ ] Code follows the standards defined in this document
- [ ] `mvn clean verify` passes locally without errors
- [ ] Unit tests written (coverage ≥ 80% on the service layer)
- [ ] Integration tests cover the happy path and key error cases
- [ ] PR is open, described, and linked to the ticket
- [ ] At least 1 review approval received
- [ ] OpenAPI documentation is updated
- [ ] README is updated if a new env var or setup step was added
- [ ] No `TODO` comments without an attached ticket number
- [ ] CI pipeline is green

---

*This document is a living standard — propose changes via a PR with the `docs` label.*

*Last updated: 2025 · eDomacin Team*
