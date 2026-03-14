---
applyTo: "**/*.ts"
---

# NestJS / TypeScript Clean Code Rules

## Architecture

- **Controllers are thin.** Controllers handle only HTTP concerns: route parameters, request/response mapping, status codes. All business logic lives in services.
- **Services do one thing per method.** Each public service method represents one business operation. Decompose complex operations into private helper methods or delegate to other services.
- **Modules are cohesive.** Each module groups related controllers, services, and providers. Don't put unrelated functionality in the same module.

## Parameters and DTOs

- **Use DTOs for function parameters.** `createUser(dto: CreateUserDto)` not `createUser(name: string, email: string, age: number, role: string)`. Every endpoint with a request body uses a DTO.
- **Name DTOs by action.** `CreateUserDto`, `UpdateUserDto`, `UserResponseDto`, `PaginationQueryDto`.
- **Validate with class-validator.** Use decorators (`@IsString()`, `@IsEmail()`, `@Min()`) on DTO properties. Use the `ValidationPipe` globally — never validate manually in controllers or services.

## Error Handling

- **Use NestJS built-in exceptions.** `NotFoundException`, `BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `ConflictException`. Never throw generic `Error`.
- **Never return null from services.** If a resource is not found, throw `NotFoundException`. If input is invalid, throw `BadRequestException`.
- **Use Exception Filters for centralized error handling.** Cross-cutting error transformations go in filters, not in individual catch blocks.
- **Wrap third-party errors.** Catch database errors, HTTP client errors, etc., and rethrow as NestJS exceptions with domain context.

## Cross-Cutting Concerns

- **Use Interceptors** for logging, caching, response transformation. Don't embed these in service methods.
- **Use Guards** for authentication and authorization. Don't check permissions inside service methods.
- **Use Pipes** for data transformation and validation. Don't parse or coerce types manually.

## Naming Conventions

- **Files:** kebab-case with suffix: `user.service.ts`, `create-user.dto.ts`, `jwt-auth.guard.ts`, `logging.interceptor.ts`.
- **Classes:** PascalCase with suffix: `UserService`, `UserController`, `JwtAuthGuard`, `ValidationPipe`, `LoggingInterceptor`.
- **Interfaces:** Descriptive without `I` prefix: `UserRepository`, `CacheConfig`, `JwtPayload`.
- **Enums:** PascalCase name, PascalCase members: `enum UserRole { Admin, Editor, Viewer }`.
- **Constants:** SCREAMING_SNAKE_CASE: `MAX_LOGIN_ATTEMPTS`, `DEFAULT_PAGE_SIZE`.

## TypeScript Specifics

- **Use `interface` for object shapes.** Prefer `interface` over `type` for DTOs, entities, and configuration objects.
- **Use `type` for unions and intersections.** `type Result = Success | Failure`.
- **Explicit return types on public methods.** Every public method in a service or controller must declare its return type.
- **Use `readonly` where possible.** DTO properties, configuration values, and injected dependencies should be `readonly`.
- **Prefer `const` over `let`.** Use `let` only when reassignment is truly needed. Never use `var`.
- **Use strict null checks.** Never use the non-null assertion operator (`!`) as a shortcut. Handle nullability properly.

## Dependency Injection

- **Inject through constructors.** Use `@Inject()` or constructor parameter injection. Never import and instantiate services manually.
- **Program to interfaces.** Inject abstract tokens, not concrete implementations, when multiple implementations are possible.
