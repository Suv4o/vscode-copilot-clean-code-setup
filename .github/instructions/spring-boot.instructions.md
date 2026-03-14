---
applyTo: "**/*.java"
---

# Java / Spring Boot Clean Code Rules

## Architecture

- **Controllers are thin.** Controllers handle HTTP mapping, request validation annotations, and response status codes only. Delegate to services immediately. A controller method should be 3–5 lines: validate, call service, return response.
- **Services do one thing per public method.** Each public method represents one business operation. Complex logic is decomposed into private helper methods or delegated to other services.
- **Use `@Transactional` at the service layer.** Never manage transactions in controllers or repositories.
- **Organize packages by feature, not by layer.** `com.app.user` containing `UserController`, `UserService`, `UserRepository` is preferred over `com.app.controllers`, `com.app.services`.

## Parameters and DTOs

- **Use request/response DTOs.** `createUser(CreateUserRequest request)` not `createUser(String name, String email, int age, String role)`. Never expose entity objects directly in controller signatures.
- **Name DTOs by purpose.** `CreateUserRequest`, `UpdateUserRequest`, `UserResponse`, `UserSummaryResponse`.
- **Use Jakarta validation annotations.** `@NotBlank`, `@Email`, `@Size`, `@Min`, `@Max` on DTO fields. Use `@Valid` in controller parameters. Never validate manually in service methods.
- **Map between DTOs and entities.** Use explicit mapping methods or a mapper (MapStruct). Never pass entities through controller boundaries.

## Error Handling

- **Use `@RestControllerAdvice` for global exception handling.** Map custom exceptions to HTTP status codes and error response bodies in one central place.
- **Define custom exceptions.** `UserNotFoundException extends RuntimeException`, `InsufficientFundsException`, `DuplicateEmailException`. Each exception maps to a specific HTTP status.
- **Never return null from services.** Use `Optional<T>` for queries that might not find a result. Use `orElseThrow(() -> new UserNotFoundException(id))` to convert to exceptions.
- **Use `Optional` correctly.** `Optional` is for return types, not for fields, parameters, or collections. Never call `get()` without `isPresent()` — use `orElseThrow`, `orElse`, `map`, `ifPresent`.
- **Catch and wrap third-party exceptions.** Database exceptions, HTTP client errors, and external service failures become domain-specific exceptions with meaningful messages.

## Naming Conventions

- **Controllers:** `UserController`, `OrderController` (annotated with `@RestController`).
- **Services:** Interface `UserService`, implementation `DefaultUserService` or `UserServiceImpl`.
- **Repositories:** `UserRepository extends JpaRepository<User, Long>`.
- **DTOs:** `CreateUserRequest`, `UpdateUserRequest`, `UserResponse`.
- **Entities:** Simple domain nouns: `User`, `Order`, `Product`, `Payment`.
- **Configuration:** `SecurityConfig`, `CorsConfig`, `SwaggerConfig`.
- **Constants:** `SCREAMING_SNAKE_CASE` as `static final` fields: `MAX_RETRY_ATTEMPTS`, `DEFAULT_PAGE_SIZE`.
- **Methods:** Verbs: `createUser`, `findActiveUsers`, `calculateTotal`, `validateInput`.
- **Repository query methods:** Descriptive: `findByEmailAndActiveTrue()`, `countByStatusIn(List<Status> statuses)`.

## SOLID in Spring Boot

- **Single Responsibility.** Each service class handles one domain area. `UserService` handles users, `PaymentService` handles payments. Never a `UtilityService` that does everything.
- **Open/Closed.** Use Spring profiles, `@ConditionalOnProperty`, and strategy patterns to add behavior without modifying existing classes.
- **Interface Segregation.** Don't create bloated service interfaces. If a consumer only needs read operations, provide a `UserQueryService` separate from `UserCommandService`.
- **Dependency Inversion.** Inject interfaces, not implementations. Use `@Qualifier` when multiple implementations exist.

## Java Specifics

- **Use enums over integer constants.** `enum OrderStatus { PENDING, PROCESSING, SHIPPED }` not `static final int STATUS_PENDING = 0`.
- **Use `var` for local variables** when the type is obvious from the right side: `var users = userRepository.findAll()`. Don't use `var` when the type is ambiguous.
- **Prefer streams over explicit loops** for collection transformations, but keep stream chains readable (max 3–4 operations). Extract complex predicates and mappers into named methods.
- **Use records for DTOs** (Java 16+): `record UserResponse(Long id, String name, String email) {}`.
- **Use sealed classes** for closed type hierarchies (Java 17+) where appropriate.
- **Prefer `List.of()`, `Map.of()`, `Set.of()`** for immutable collections over `Arrays.asList()` or `Collections.unmodifiable*`.

## Testing

- **`@WebMvcTest` for controller tests.** Test HTTP layer in isolation with `MockMvc`. Mock services with `@MockBean`.
- **`@DataJpaTest` for repository tests.** Test queries with an embedded database.
- **`@SpringBootTest` only for integration tests.** Full context startup is slow — use sparingly.
- **Use `@MockBean` to replace beans** in the Spring context for focused testing.
- **Test method naming:** `shouldReturnUserWhenIdExists`, `shouldThrowNotFoundWhenUserMissing`, `shouldCreateUserWithValidInput`.
