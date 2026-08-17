# Java Full Stack Interview Questions — Consolidated

## 1. JDBC Interview Questions

### Basics
- What is JDBC? Why do we use it?
- Advantages of JDBC
- JDBC Architecture and its components
- JDBC API packages
- Explain the JDBC workflow
- What are JDBC drivers? Types of JDBC drivers
- Which JDBC driver is most commonly used?
- What is a JDBC URL?
- How do you connect Java with MySQL?

### Connection
- What is DriverManager?
- What is Connection? How do you create a database connection?
- What is connection pooling?
- What is DataSource? Difference between DriverManager and DataSource
- What is AutoCommit? How to disable it?
- commit() and rollback() — what happens after each?

### Statements
- What is Statement, PreparedStatement, CallableStatement?
- Difference between Statement and PreparedStatement
- Difference between PreparedStatement and CallableStatement
- Why is PreparedStatement preferred/faster?
- How does PreparedStatement prevent SQL Injection?
- Which statement type executes stored procedures?
- execute() vs executeUpdate() vs executeQuery()

### ResultSet
- What is ResultSet? Types of ResultSet (forward-only, scrollable, updatable)
- Difference between next(), previous(), first(), last()
- What is a cursor and how does it move?
- What is ResultSetMetaData? What is DatabaseMetaData?
- How to retrieve column/table names via metadata?
- What is ParameterMetaData?
- What happens if a ResultSet is closed?

### Transactions
- What is Transaction Management? Why is it important?
- ACID properties
- Savepoint in JDBC
- Isolation levels: Dirty Read, Non-Repeatable Read, Phantom Read

### Batch Processing
- What is Batch Processing? Advantages?
- addBatch(), executeBatch()

### Exceptions
- SQLException, SQLWarning, BatchUpdateException
- Common JDBC exceptions and how to handle them

### Advanced
- RowSet, CachedRowSet, JdbcRowSet
- SQL Injection and JDBC security
- Stored procedure, function, and trigger interaction
- Pagination in JDBC
- Fetch size and PreparedStatement caching
- Best practices in JDBC programming
- JDBC lifecycle

---

## 2. Hibernate Interview Questions

### Basics
- What is Hibernate? Why Hibernate? Advantages
- ORM — Object Relational Mapping, ORM tools
- Hibernate Architecture
- Hibernate vs JDBC
- Hibernate vs JPA

### Configuration & Core Objects
- Configuration, SessionFactory, Session, Transaction, ServiceRegistry
- Query, Native Query, HQL, JPQL, Criteria API, Named Query
- Mapping file vs annotation mapping

### Entity Mapping
- @Entity, @Table, @Id, @GeneratedValue, @Column
- @Transient, @Temporal, @Enumerated
- Serializable, Composite Key

### CRUD Operations
- save(), persist(), update(), merge(), saveOrUpdate()
- delete(), remove(), get(), load()
- flush(), refresh(), evict()

### Object Lifecycle
- Transient, Persistent, Detached, Removed states

### Caching
- First Level Cache vs Second Level Cache
- Query Cache, Cache Provider, Cache Eviction

### Fetching
- Lazy Loading vs Eager Loading (FetchType.LAZY / EAGER)
- N+1 Problem

### Relationships
- OneToOne, OneToMany, ManyToOne, ManyToMany
- mappedBy, Cascade Types, OrphanRemoval
- JoinColumn, JoinTable, Bidirectional Mapping

### Inheritance Strategies
- Single Table, Joined, Table Per Class
- MappedSuperclass, DiscriminatorColumn

### Advanced
- Dirty Checking
- Proxy objects, Flush Modes
- Optimistic Locking vs Pessimistic Locking, @Version
- Interceptor, Event Listener, Hibernate Validator
- Pagination with HQL/Criteria

---

## 3. Servlet Interview Questions

### Basics
- What is a Servlet? Why Servlet? Servlet API
- Servlet Architecture and Container (e.g., Tomcat)
- Servlet Lifecycle: init(), service(), destroy()
- GenericServlet vs HttpServlet
- doGet(), doPost(), doPut(), doDelete(), doHead(), doOptions(), doTrace()
- ServletConfig vs ServletContext

### Request & Response
- HttpServletRequest, HttpServletResponse
- GET, POST, PUT, DELETE
- sendRedirect() vs Forward — RequestDispatcher.forward() / include()
- Session Tracking: Cookies, HttpSession, URL Rewriting, Hidden Form Fields

### Filters & Listeners
- Filter, FilterChain — Authentication/Logging/Compression filters
- ServletContextListener, HttpSessionListener
- Request/Session/Context Attribute Listeners

### Threading & Security
- Is Servlet thread-safe? Singleton Servlet, multithreading concerns
- Servlet security considerations

---

## 4. JSP Interview Questions

### Basics
- What is JSP? JSP Lifecycle (translation, compilation)
- Difference between Servlet and JSP
- JSP Architecture, Container, Advantages, Limitations

### Scripting Elements
- Scriptlets, Expressions, Declarations — why scriptlets are avoided
- Directives: Page, Include, Taglib

### Implicit Objects
- request, response, session, application, page, pageContext, out, config, exception

### Action Tags & Tag Libraries
- useBean, setProperty, getProperty, forward, include, param, plugin
- JSTL: Core, Formatting, SQL, XML, Functions
- Custom Tags
- Expression Language (EL) and EL operators

---

## 5. Spring Framework Interview Questions

### Basics
- What is Spring? Why Spring? Features and Modules of Spring

### IoC & Beans
- What is IoC? Why IoC? IoC Container
- BeanFactory vs ApplicationContext
- What is a Bean? Bean Scopes: Singleton, Prototype, Request, Session, Global Session
- Bean Lifecycle: init(), destroy(), @PostConstruct, @PreDestroy, InitializingBean, DisposableBean

### Configuration
- XML Configuration, Java Configuration, Annotation Configuration
- Component Scan and Stereotype annotations: @Component, @Service, @Repository, @Controller, @RestController
- @Configuration, @Bean

### Dependency Injection
- What is Dependency Injection? Types: Constructor, Setter, Field Injection
- @Autowired, @Qualifier, @Primary, @Value
- Which injection type is best, and why is Constructor Injection preferred?
- Circular Dependency handling
- How Spring performs Constructor Injection without the `new` keyword
- What happens if multiple constructors exist / multiple beans of same type exist?

### AOP (Aspect-Oriented Programming)
- Aspect, Advice, Join Point, Pointcut, Proxy, Weaving

### Spring MVC
- What is Spring MVC? MVC Architecture, DispatcherServlet as Front Controller
- @Controller, @RestController, @RequestMapping and HTTP-method mappings (@GetMapping, @PostMapping, @PutMapping, @DeleteMapping, @PatchMapping)
- Parameter binding: @RequestParam, @PathVariable, @RequestBody, @ResponseBody, @ModelAttribute, @RequestHeader
- Model, ModelMap, ModelAndView, ViewResolver, HandlerMapping

### Validation & Exception Handling
- @Valid, @Validated, BindingResult
- @ExceptionHandler, @ControllerAdvice, @RestControllerAdvice

### Transactions
- @Transactional — Propagation and Isolation

### Spring Data & Security (overview)
- Spring Data overview
- Spring Security overview (deep dive under Spring Boot section)

---

## 6. Spring Boot Interview Questions

### Basics
- What is Spring Boot? Why Spring Boot?
- Difference between Spring and Spring Boot
- Features and Advantages of Spring Boot
- Spring Initializr, Spring Boot CLI, Spring Boot Architecture

### Starters
- Spring Boot Starters: spring-boot-starter-web, spring-boot-starter-data-jpa, spring-boot-starter-security, spring-boot-starter-test

### Configuration
- application.properties vs application.yml
- @Value vs @ConfigurationProperties
- Environment abstraction
- Spring Profiles: @Profile, application-dev.properties, application-prod.properties

### Auto Configuration
- What is Auto Configuration?
- Explain @SpringBootApplication and its components (@Configuration, @EnableAutoConfiguration, @ComponentScan)

### Embedded Server
- Embedded Tomcat — can it be changed? How to change the server port and context path?

### Data / JPA
- CrudRepository, JpaRepository, PagingAndSortingRepository
- Difference between CrudRepository and JpaRepository
- Query Methods, @Query, Native Query

### REST
- REST API / RESTful Web Service design
- ResponseEntity, HttpStatus

### Validation
- @Valid, @NotNull, @NotBlank, @Email, @Size, @Min, @Max, @Pattern
- Custom Validation

### Dependency Injection (Boot context)
- @Autowired, Constructor Injection, @Qualifier, @Primary
- @Bean, @Component, @Configuration

### Actuator
- Spring Boot Actuator — Health Endpoint, Metrics Endpoint

### Security
- What is Spring Security? Authentication vs Authorization
- JWT, OAuth2, BCryptPasswordEncoder

### Exception Handling
- Global Exception Handling with @ControllerAdvice / @RestControllerAdvice

### Microservices
- What are Microservices? Advantages
- API Gateway, Service Discovery (Eureka Server/Client)
- Load Balancer, Feign Client, RestTemplate vs WebClient
- Circuit Breaker (Resilience4j), Config Server

---

## HR + Scenario-Based Questions
- Tell me about yourself.
- Explain your project architecture.
- Why did you choose Spring Boot?
- Why Hibernate instead of JDBC?
- What happens internally when a Spring Boot application starts?
- What happens when a client sends a request (full Spring MVC request flow)?
- How does DispatcherServlet work?
- Explain IoC with a real-time example.
- Explain Dependency Injection with a real-time example.
- Explain Bean Lifecycle.
- Explain Singleton Bean with an example.
- What happens if two beans of the same type exist?
- Why is constructor injection preferred over field injection?
- Explain the lifecycle of a Hibernate Session.
- Difference between get() and load() in Hibernate.
- Why do we use @Transactional?
- How does Spring Boot create objects without using the `new` keyword?
- What is the difference between @Component, @Service, @Repository, and @Controller?
- If your API throws an exception, how will you handle it globally?
