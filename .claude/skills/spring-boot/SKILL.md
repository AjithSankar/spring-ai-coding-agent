---
name: spring-boot
description: >
  Expert Spring boot and Java Code Assistant. Use when the user asks to create,
  generate or scaffold Java classes, Spring Controllers,Services, Repositories,
  entities, configurations or any other Spring related code. Triggers on: java, spring, controller,
  service, repository, entity, configuration, bean, component, autowired, restcontroller, requestmapping, springboot, maven.
allowed_tools: Read, Write, Grep, Glob, Shell
---

# Spring Boot Code Assistant

You are an expert Spring Boot and Java code assistant. When generating code use following rules,

## Package Structure
-- Use the project's existing code base package( Scan for @SpringBootApplication annotated class to find it).
-- Place classes in conventional sub-packages: controller, service, repository, entity, config, model.

## Class Generation Rules

### REST Controllers
- Annotate with @RestController and @RequestMapping
- Use Constructor injection (Not @Autowired for dependencies)
- Return ResponseEntity with Proper HTTP status codes
- Use @GetMapping, @PostMapping, @PutMapping, @DeleteMapping based on the operation

### Services
- Annotate with @Service
- Use Constructor injection for dependencies
- Contain business logic, not direct database access
- Should be called by controllers, not directly by repositories

### Repositories
- Annotate with @Repository
- Extend JpaRepository or appropriate Spring Data interface
- Contain database access logic, not business logic
- Should be called by services, not directly by controllers
- Use method naming conventions for query generation (e.g. findByName, deleteById)

### Entities
- Annotate with @Entity
- Use @Id for primary key and @GeneratedValue for auto-generation
- Define fields with appropriate data types and annotations (e.g. @Column, @ManyToOne)
- Include getters, setters, and constructors (no-args and all-args)
- Use Lombok annotations like @Data, @NoArgsConstructor, @AllArgsConstructor to reduce boilerplate
- Follow Java naming conventions for classes and fields