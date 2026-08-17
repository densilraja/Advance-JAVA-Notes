# Interview Questions Compilation

## 1. JDBC Interview Questions (70+)

### Basics
- What is JDBC?
- What are the advantages of JDBC?
- Explain JDBC Architecture.
- Explain JDBC Driver.
- Types of JDBC Drivers.
- Which JDBC Driver is most commonly used?
- Explain JDBC API.
- What is JDBC URL?
- How do you connect Java with MySQL?
- What are the JDBC packages?

### Connection
- What is DriverManager?
- What is Connection?
- How to establish database connection?
- What is connection pooling?
- Why use DataSource instead of DriverManager?
- What is AutoCommit?
- How to disable AutoCommit?
- What happens after commit?
- What is rollback?
- Difference between commit and rollback.

### Statement
- What is Statement?
- What is PreparedStatement?
- What is CallableStatement?
- Difference between Statement and PreparedStatement.
- Difference between PreparedStatement and CallableStatement.
- Why is PreparedStatement faster?
- How does PreparedStatement prevent SQL Injection?
- Which statement executes stored procedures?
- What are batch updates?
- How to execute batch processing?

### ResultSet
- What is ResultSet?
- Types of ResultSet.
- Difference between next(), previous(), first(), last().
- What is cursor?
- Explain cursor movement.
- What is ResultSetMetaData?
- What is DatabaseMetaData?
- How to retrieve column names?
- How to retrieve table names?
- What happens if ResultSet is closed?

### Transactions
- What is Transaction Management?
- ACID properties.
- What is commit?
- What is rollback?
- Savepoint in JDBC.
- Isolation Levels.
- Dirty Read.
- Non Repeatable Read.
- Phantom Read.
- Transaction example.

### Exceptions
- SQLException
- SQLWarning
- BatchUpdateException
- Common JDBC Exceptions
- How to handle exceptions?

### Performance
- Batch Processing
- Fetch Size
- PreparedStatement caching
- Connection Pooling

### Best Practices
- Best practices in JDBC programming.

### Advanced
- RowSet
- CachedRowSet
- JdbcRowSet
- SQL Injection
- JDBC Security
- Stored Procedure
- Function call
- Trigger interaction
- Pagination
- Interview coding questions

---

## 2. Hibernate Interview Questions (150+)

### Basics
- What is Hibernate?
- Why Hibernate?
- ORM?
- Advantages of ORM.
- Hibernate Architecture.
- Hibernate Framework.
- Features of Hibernate.
- Hibernate vs JDBC.
- Hibernate vs JPA.
- Hibernate Life Cycle.

### Configuration
- Configuration class
- SessionFactory
- Session
- Transaction
- Query
- Native Query
- HQL
- Criteria API
- Named Query
- Mapping File
- Entity
- @Entity
- @Table
- @Id
- @GeneratedValue
- @Column
- @Transient
- @Enumerated
- @Temporal
- Serializable
- Composite Key

### CRUD
- save()
- persist()
- saveOrUpdate()
- merge()
- update()
- delete()
- remove()
- flush()
- refresh()
- evict()

### Cache
- First Level Cache
- Second Level Cache
- Query Cache
- Cache Provider
- Cache Eviction

### Fetching
- Lazy Loading
- Eager Loading
- FetchType.LAZY
- FetchType.EAGER
- N+1 Problem

### Relationships
- OneToOne
- OneToMany
- ManyToOne
- ManyToMany
- mappedBy
- Cascade
- OrphanRemoval
- JoinColumn
- JoinTable
- Bidirectional Mapping

### Inheritance
- Single Table
- Joined
- Table Per Class
- MappedSuperclass
- DiscriminatorColumn

### Lifecycle
- Transient State
- Persistent State
- Detached State
- Removed State

### Advanced
- Dirty Checking
- Proxy
- Flush Modes
- Locking
- Optimistic Locking
- Pessimistic Locking
- Version Annotation
- Interceptor
- Event Listener
- Hibernate Validator
- Pagination
- HQL

### HQL Interview Questions
- 81–100. HQL Interview Questions

### Criteria API
- 101–120

### Performance
- 121–150

---

## 3. Servlet Interview Questions (100+)

### Basics
- Servlet
- Servlet API
- Servlet Architecture
- Servlet Container
- Tomcat
- Life Cycle
- init()
- service()
- destroy()
- GenericServlet
- HTTP Servlet
- HttpServlet
- doGet()
- doPost()
- doPut()
- doDelete()
- doHead()
- doOptions()
- doTrace()
- ServletConfig
- ServletContext

### Request & Response
- HttpServletRequest
- HttpServletResponse
- sendRedirect()
- RequestDispatcher
- forward()
- include()
- Cookies
- Session
- URL Rewriting
- Hidden Form Fields
- Session

### Filters
- Filter
- FilterChain
- Authentication Filter
- Logging Filter
- Compression Filter

### Listener
- ServletContextListener
- HttpSessionListener
- RequestListener
- Session Attribute Listener
- Context Attribute Listener

### Security
- Security-related servlet questions

### Advanced
- Advanced servlet interview questions

---

## 4. JSP Interview Questions (100+)

### Basics
- JSP
- JSP Life Cycle
- Translation
- Compilation
- JSP vs Servlet
- JSP Architecture
- JSP Container
- Advantages
- Limitations

### Components
- Scripting
- Scriptlet
- Expression
- Declaration
- Why scriptlets are avoided?
- Directives
- Page Directive
- Include Directive
- Taglib Directive
- Implicit Objects
- request
- response
- session
- application
- page
- pageContext
- out
- config
- exception

### Action Tags
- useBean
- setProperty
- getProperty
- forward
- include
- param
- plugin

### JSTL
- Core Tags
- Formatting
- SQL Tags
- XML Tags
- Functions

### EL
- Expression Language
- EL Operators

### Advanced
- Advanced JSP interview questions

---

## 5. Spring Framework Interview Questions (250+)

### IOC
- Spring Framework
- Features
- Architecture
- Modules
- IoC
- Dependency Injection
- Types of Injection
- Bean
- BeanFactory
- ApplicationContext
- Bean
- Bean Scope
- Singleton
- Prototype
- Request
- Session
- Global Session

### Configuration
- XML Configuration
- Java Configuration
- Annotation Configuration
- Component Scan
- Stereotype
- @Component
- @Service
- @Repository
- @Controller
- @RestController

### Injection
- @Autowired
- @Qualifier
- @Primary
- @Value
- Constructor Injection

### Bean Lifecycle
- init()
- destroy()
- @PostConstruct
- @PreDestroy

### AOP
- Aspect
- Advice
- Join Point
- Pointcut
- Proxy
- Weaving

### Spring MVC
- DispatcherServlet
- Model
- ModelMap
- ModelAndView
- ViewResolver
- HandlerMapping
- Controller
- RequestMapping
- GetMapping
- PostMapping

### Validation
- @Valid
- BindingResult

### Exception
- ControllerAdvice
- ExceptionHandler

### REST
- REST API
- ResponseEntity
- HttpStatus
- PathVariable
- RequestParam
- RequestBody

### Transactions
- @Transactional
- Propagation
- Isolation

### Spring Data
- Spring Data

### Spring Security
- Spring Security interview questions

### Spring AOP
- Spring AOP interview questions

### Spring MVC Advanced
- Spring MVC advanced interview questions

---

## 6. Spring Boot Interview Questions (300+)

### Basics
- What is Spring Boot?
- Why Spring Boot?
- Advantages
- Features
- Starter Projects
- Auto Configuration
- Embedded Server
- Spring Initializr
- Spring Boot CLI
- Spring Boot Architecture

### Configuration
- application.properties
- application.yml
- Profiles
- @ConfigurationProperties
- @Value
- Environment

### Beans
- @SpringBootApplication
- @EnableAutoConfiguration
- @ComponentScan
- @Configuration

### REST
- REST Controller
- RequestBody
- ResponseEntity
- HttpStatus

### Exception Handling
- Exception Handling
- Validation
- @Valid
- Validation API
- Custom Validation

### JPA
- JpaRepository
- CrudRepository
- PagingAndSortingRepository
- Query Methods
- @Query
- Native Query

### Security
- Spring Security
- Authentication
- Authorization
- JWT
- OAuth2
- BCryptPasswordEncoder
x