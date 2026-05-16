

# Java Full-Stack Developer: Complete Architecture Guide

## Visual Architecture Overview

Java full-stack development is dominated by the **Spring ecosystem**. Unlike Python's multiple competing frameworks, Java has a clear enterprise standard: **Spring Boot**.

![Java Full-Stack Architecture](sandbox:///mnt/agents/output/java_fullstack_architecture.png)

---

## 1. The Client Layer (Browser)

### HTML5 / CSS3 / JavaScript / React / Angular / Vue
**Where:** Runs entirely inside the user's browser. Your Java backend serves either:
- **Server-Side Rendered HTML** (Thymeleaf templates processed by Spring Boot)
- **JSON over REST** (consumed by React/Angular/Vue SPA)

**Why required:**
- In enterprise Java, **Angular** is historically dominant because both are backed by Google and share TypeScript/static-typing philosophy.
- **React** is now equally common in startups and modern Java shops.
- **Thymeleaf** is the Java equivalent of Django templates. It renders HTML on the server before sending it to the browser. Use this when SEO matters and your team is small.

**Professional context:** A Spring Boot `@RestController` returns JSON. A Spring Boot `@Controller` returns a Thymeleaf template name. The same backend can serve both an admin dashboard (Thymeleaf) and a mobile API (JSON).

---

## 2. The Gateway / Reverse Proxy Layer

### Nginx / Traefik / Spring Cloud Gateway
**Where:** The first network hop after the browser. Receives HTTPS traffic on port 443.

**Why required:**
- **SSL termination:** Java applications should not handle TLS directly. Nginx decrypts HTTPS and forwards plain HTTP to your Spring Boot app internally.
- **Static asset serving:** Nginx serves your React build files (`index.html`, `bundle.js`, CSS) directly from disk. Spring Boot should never serve static files in production.
- **Load balancing:** If you run 3 Spring Boot instances, Nginx distributes requests across them (`upstream` blocks).
- **Rate limiting & WAF:** Blocks malicious traffic before it reaches your application threads.

**Spring Cloud Gateway** (microservices): If you split into microservices, Spring Cloud Gateway becomes your entry point. It handles routing (`/api/users → user-service`, `/api/orders → order-service`), authentication pre-filters, and circuit breakers.

---

## 3. The Application Layer: Spring Boot

### Embedded Tomcat
**Where:** Inside your Spring Boot JAR file. Not a separate server installation.

**Why required:**
Traditional Java required installing Tomcat separately and deploying a WAR file. Spring Boot embeds Tomcat inside your JAR. You run `java -jar app.jar` and it starts a production HTTP server on port 8080. This is why Docker containers for Java are simple: one JAR, one process.

### Spring MVC (Model-View-Controller)
**Where:** The request handling layer inside Spring Boot.

**Why required:**
Spring MVC implements the **Front Controller pattern** via `DispatcherServlet`. Every HTTP request hits the `DispatcherServlet` first. It inspects the URL, finds the matching `@RestController` method, marshals JSON into Java objects, and handles the response.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping("/{id}")
    public ResponseEntity<UserDto> getUser(@PathVariable Long id) {
        return ResponseEntity.ok(userService.findById(id));
    }
    
    @PostMapping
    public ResponseEntity<UserDto> createUser(@Valid @RequestBody UserCreateDto dto) {
        return ResponseEntity.status(HttpStatus.CREATED)
                             .body(userService.create(dto));
    }
}
```

**Professional standard:** Always return `ResponseEntity`. It gives you full control over status codes, headers, and body. Never return raw domain objects.

---

## 4. The Service Layer (Business Logic)

### `@Service` + `@Transactional`
**Where:** Between the Controller and the Repository.

**Why required:**
This is where your business rules live. Controllers should only handle HTTP concerns (status codes, request mapping). Services contain calculations, validation rules, orchestration of multiple repositories, and external API calls.

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    
    private final OrderRepository orderRepository;
    private final InventoryService inventoryService;
    private final PaymentGateway paymentGateway;
    
    @Transactional
    public Order createOrder(OrderRequest request) {
        // Business rule: check inventory
        if (!inventoryService.isAvailable(request.getProductId(), request.getQuantity())) {
            throw new InsufficientStockException("Product out of stock");
        }
        
        // Business rule: process payment
        PaymentResult result = paymentGateway.charge(request.getPaymentDetails());
        if (!result.isSuccess()) {
            throw new PaymentFailedException(result.getErrorMessage());
        }
        
        // Save order
        Order order = new Order();
        order.setUserId(request.getUserId());
        order.setTotal(result.getAmount());
        return orderRepository.save(order);
    }
}
```

**Why `@Transactional` is critical:** If the payment succeeds but the database save fails (network blip), you do not want to charge the customer without recording the order. `@Transactional` wraps the entire method in a database transaction. If any step throws an exception, everything rolls back. The customer is not charged, and no partial order is saved.

---

## 5. The Data Access Layer

### Spring Data JPA + Hibernate
**Where:** Between your Service layer and PostgreSQL/MySQL.

**Why required:**
Writing raw JDBC in 2024 is unprofessional for standard CRUD. Spring Data JPA generates SQL for you.

**What it gives you:**
- **SQL injection prevention:** JPA parameterizes queries automatically.
- **No boilerplate:** `UserRepository extends JpaRepository<User, Long>` instantly gives you `save()`, `findById()`, `findAll()`, `delete()`, `count()` without writing any implementation.
- **Derived queries:** Method names become SQL. `findByEmailAndActiveTrue(String email)` generates `SELECT * FROM users WHERE email = ? AND active = true`.
- **Pagination:** `Page<User> findAll(Pageable pageable)` gives you built-in pagination metadata.

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
    List<User> findByRoleAndCreatedAtAfter(Role role, Instant date);
    Page<User> findByActiveTrue(Pageable pageable);
}
```

### The N+1 Problem (Performance Killer)
**Without optimization:**
```java
List<Order> orders = orderRepository.findAll(); // 1 query
for (Order order : orders) {
    System.out.println(order.getUser().getName()); // N queries (one per order)
}
```
Total queries: **N + 1**. With 100 orders, you hit the database 101 times.

**Fix with `fetch` join:**
```java
@Query("SELECT o FROM Order o JOIN FETCH o.user")
List<Order> findAllWithUsers();
```
Total queries: **1**.

**Professional rule:** Profile every query with `spring.jpa.show-sql=true` in development. Use `@EntityGraph` or `JOIN FETCH` for every collection relationship you access in a loop.

---

## 6. The Database & Cache Layer

### PostgreSQL / MySQL
**Where:** Persistent storage. Separate server or Docker container.

**Why required:**
- **ACID compliance:** Java enterprise applications demand transactional integrity. Banking, inventory, healthcare — you cannot tolerate partial updates.
- **MVCC (Multi-Version Concurrency Control):** PostgreSQL handles concurrent reads and writes without locking the entire table.
- **JSONB columns:** Store semi-structured JSON and query it with SQL. Useful when you need schema flexibility inside a relational database.

### Redis
**Where:** In-memory store. Port 6379.

**Why required in Java:**
- **Session storage:** Spring Security sessions in a multi-instance deployment. Server A creates a login session; Server B must recognize it. Redis is the shared session store.
- **Method-level caching:** Annotate expensive service methods with `@Cacheable("products")`. Spring Boot automatically caches the return value in Redis. Subsequent calls with the same parameters return instantly.
- **Rate limiting:** Track API calls per API key in Redis with expiring keys.
- **Distributed locking:** Prevent race conditions when multiple instances process the same job.

```java
@Cacheable(value = "products", key = "#id")
public Product getProduct(Long id) {
    return productRepository.findById(id)
        .orElseThrow(() -> new ProductNotFoundException(id));
}

@CacheEvict(value = "products", key = "#id")
public Product updateProduct(Long id, ProductUpdateDto dto) {
    // Cache is cleared after update
}
```

---

## 7. Spring Boot Ecosystem: What You Actually Use

| Module | Annotation / Class | What It Does | Where You Need It |
|--------|-------------------|--------------|-------------------|
| **Spring MVC** | `@RestController`, `@GetMapping` | HTTP request routing | Every API endpoint |
| **Spring Data** | `JpaRepository` | Database access without SQL | Every entity |
| **Spring Security** | `@PreAuthorize`, `SecurityFilterChain` | Authentication & authorization | Every production app |
| **Spring Cache** | `@Cacheable`, `@CacheEvict` | Redis/caffeine caching | Read-heavy endpoints |
| **Spring AMQP** | `@RabbitListener` | Async message consumption | Background jobs |
| **Spring Cloud** | `Gateway`, `Eureka` | Microservices routing & discovery | Only if microservices |
| **Spring Test** | `@SpringBootTest`, `MockMvc` | Integration testing | CI/CD pipeline |
| **Actuator** | `/actuator/health`, `/metrics` | Monitoring & observability | Production deployments |

---

## 8. Security: Spring Security + JWT

**Where:** A filter chain that runs before your controllers.

**Why required:**
Java is the language of enterprise. Security is not optional.

**How it works:**
1. Client sends credentials to `/api/auth/login`
2. Server validates credentials, generates a JWT (JSON Web Token) signed with a secret key
3. Client stores JWT (localStorage or httpOnly cookie)
4. Every subsequent request includes the JWT in the `Authorization: Bearer <token>` header
5. Spring Security filter validates the signature, extracts the username, and populates the `SecurityContext`

```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String token = extractToken(request);
        if (token != null && jwtUtil.isValid(token)) {
            String username = jwtUtil.extractUsername(token);
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);
            UsernamePasswordAuthenticationToken auth = 
                new UsernamePasswordAuthenticationToken(userDetails, null, userDetails.getAuthorities());
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        chain.doFilter(request, response);
    }
}
```

**Never store passwords in plaintext.** Use `BCryptPasswordEncoder` which applies adaptive hashing (slow by design to resist brute force).

---

## 9. Testing: The Java Professional Standard

| Test Type | Tool | Purpose |
|-----------|------|---------|
| **Unit** | JUnit 5 + Mockito | Test individual classes in isolation |
| **Integration** | `@SpringBootTest` + `MockMvc` | Test full HTTP request lifecycle |
| **Database** | Testcontainers | Spin up real PostgreSQL in Docker for tests |
| **Security** | `@WithMockUser` | Test endpoints with mocked authentication |

```java
@SpringBootTest
@AutoConfigureMockMvc
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @MockBean
    private UserService userService;
    
    @Test
    @WithMockUser(roles = "ADMIN")
    void shouldReturnUserWhenAdminRequests() throws Exception {
        when(userService.findById(1L)).thenReturn(new UserDto(1L, "Alex"));
        
        mockMvc.perform(get("/api/users/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.name").value("Alex"));
    }
}
```

**Testcontainers** (critical for full-stack Java):
```java
@Testcontainers
class OrderRepositoryTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:15");
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
    
    @Test
    void shouldSaveOrder() {
        // Tests run against a real PostgreSQL instance in Docker
    }
}
```

**Why Testcontainers:** H2 (in-memory database) behaves differently from PostgreSQL. JSONB columns, native queries, and specific dialect features fail in H2 but pass in production. Testcontainers guarantees your tests run against the same database you deploy to.

---

## 10. DevOps, Deployment & Tooling

### Maven (Industry Standard)
**Where:** Build configuration in `pom.xml`.

**Why required:**
- **Dependency management:** Declare `spring-boot-starter-web` once; Maven downloads the correct versions of 50 transitive dependencies with zero conflicts.
- **Build lifecycle:** `mvn clean compile test package` compiles, tests, and packages your app into a runnable JAR.
- **Profiles:** `mvn package -P prod` can include/exclude configurations for different environments.

### Docker Multi-Stage Build
**Why required:** Your build needs Maven + JDK. Your runtime only needs JRE. Multi-stage builds keep images small and secure.

```dockerfile
# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17-alpine AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Runtime (JRE only, no Maven, no compiler)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Image size drops from ~800MB to ~180MB.** Smaller images deploy faster, start faster, and have smaller attack surfaces.

---

## 11. Monolith vs Microservices (Java Context)

| Factor | Monolith (Single Spring Boot JAR) | Microservices (Multiple JARs) |
|--------|-----------------------------------|--------------------------------|
| **Database** | Single shared PostgreSQL | Database per service |
| **Deployment** | One Docker container | Kubernetes / Docker Compose with 5+ services |
| **Team size** | < 10 developers | > 10 developers, separate teams |
| **Complexity** | Debugging is straightforward | Distributed tracing required (Zipkin/Jaeger) |
| **When to choose** | Startup, internal tools, rapid delivery | Netflix-scale, independent scaling, polyglot stacks |

**Professional rule:** Start with a monolith. Split into microservices only when you have clear service boundaries, dedicated teams, and operational maturity (monitoring, CI/CD, Kubernetes).

---

## 12. The Complete Request Lifecycle

```
1. Browser → HTTPS GET /api/users/1
         ↓
2. Nginx (port 443) → SSL termination, forward to upstream
         ↓
3. Spring Boot Tomcat (port 8080) → DispatcherServlet
         ↓
4. Security Filter Chain → Validate JWT, populate SecurityContext
         ↓
5. UserController.getUser(1) → @PathVariable extraction, @Valid checks
         ↓
6. UserService.findById(1) → @Transactional begins
         ↓
7. UserRepository.findById(1) → Hibernate generates SQL
         ↓
8. PostgreSQL → Execute query, return row
         ↓
9. Hibernate maps ResultSet → User entity
         ↓
10. MapStruct / manual mapping → UserDto
         ↓
11. Jackson serializes UserDto → JSON
         ↓
12. ResponseEntity.ok(dto) → HTTP 200 + JSON body
         ↓
13. Nginx → HTTPS response to browser
         ↓
14. Browser React app → Renders user profile
```

---

## 13. 90-Day Learning Curriculum

A structured day-by-day plan from Java syntax to deployable microservices.

[Download Java Full-Stack Curriculum](sandbox:///mnt/agents/output/java_fullstack_curriculum.md)

**Summary:**
- **Phase 1 (Days 1–30):** Java Core, OOP, Collections, Streams, Maven, JUnit, Mockito
- **Phase 2 (Days 31–60):** Spring Boot, JPA/Hibernate, Spring Security + JWT, Redis caching, DTOs
- **Phase 3 (Days 61–75):** Thymeleaf or React integration, Docker, CI/CD, Nginx deployment
- **Phase 4 (Days 76–90):** RabbitMQ/Kafka, Spring Cloud Gateway, microservices, Kubernetes basics

---

## 14. Production Starter Kit

A complete Docker Compose setup with **Spring Boot 3.2 + Java 17 + PostgreSQL + Redis + Nginx + JWT + Actuator + Testcontainers**.

**Included files:**

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Orchestrates app, PostgreSQL, Redis, Nginx |
| `Dockerfile` | Multi-stage Maven build → JRE runtime |
| `pom.xml` | Spring Boot starters: Web, Data JPA, Security, Redis, Actuator, JWT, Testcontainers |
| `application.properties` | Pre-configured for Docker networking |
| `nginx.conf` | Reverse proxy with upstream to Spring Boot |
| `.env.example` | JWT secret and profile configuration |
| `README.md` | Quick-start commands and architecture map |

[Download Java Starter Kit ZIP](sandbox:///mnt/agents/output/java_fullstack_starter.zip)

---

## 15. Decision Matrix: When to Use What

| If your project is... | Use this Java stack |
|-----------------------|---------------------|
| Enterprise internal tool | Spring Boot + Thymeleaf + PostgreSQL |
| API-first SaaS | Spring Boot + React + PostgreSQL + Redis |
| High-throughput async | Spring Boot + Kafka + PostgreSQL + Redis |
| Microservices platform | Spring Cloud + Gateway + Eureka + Kubernetes |
| Legacy modernization | Spring Boot 3 + Gradual strangler fig pattern |

---

## Final Developer Mindset for Java

1. **Types are your safety net.** Use `Optional`, validate with Bean Validation, and never return `null` from service methods.
2. **Immutability wins.** Use `record` (Java 16+) for DTOs. Use Lombok `@Value` for configuration objects.
3. **The database is the bottleneck.** Profile SQL before optimizing Java code. Add database indexes before adding application caches.
4. **Exceptions are for exceptional cases.** Do not use exceptions for control flow. Return `Optional` or result objects for expected failures.
5. **Write tests that prove your integration works.** Unit tests are necessary but insufficient. `@SpringBootTest` with Testcontainers catches the real bugs.
6. **Read the Spring docs.** They are exceptionally well-written. Most Stack Overflow answers for Spring are outdated.

---

