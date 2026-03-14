---
applyTo: "**/*.tsx,**/*.jsx"
---

# React / TypeScript Clean Code Rules

## Component Design

- **Components do one thing.** A component that fetches data, transforms it, and renders it is doing three things. Split into: a custom hook for data, a container for orchestration, and a presentational component for rendering.
- **Components stay small.** Aim for under 100 lines including JSX. When a component grows beyond 150 lines, extract sub-components and custom hooks.
- **Extract repeated JSX patterns into components.** If a JSX block appears more than once, it becomes its own component.
- **No side effects in render.** Components must be pure during rendering. Side effects belong exclusively in `useEffect`, event handlers, or custom hooks.

## Props (Function Arguments for Components)

- **Maximum 3–4 props.** If a component needs more, either group related props into an object, split the component, or use React Context for deeply shared state.
- **Define props with an interface.** Every component has a `ComponentNameProps` interface: `UserProfileProps`, `PaymentFormProps`.
- **Boolean props use prefixes.** `isLoading`, `hasError`, `shouldAutoFocus`, `canEdit`. Never bare adjectives like `loading` or `disabled` without a prefix (except standard HTML attributes).
- **Event handler props follow `onAction` pattern.** `onClick`, `onSubmit`, `onUserSelect`, `onFilterChange`.

## Custom Hooks

- **Hooks do one thing.** `useAuth()` manages authentication. `usePagination()` manages pagination. Never a hook that does both.
- **Hooks start with `use`.** `useAuth`, `useLocalStorage`, `useFetchUsers`, `useDebounce`.
- **Extract all non-trivial logic into hooks.** If a component has complex `useState` + `useEffect` combinations, extract them into a named custom hook.

## State Management

- **Use discriminated unions for async state.** Instead of separate `isLoading`, `error`, `data` variables:
  ```typescript
  type State =
    | { status: "idle" }
    | { status: "loading" }
    | { status: "success"; data: User[] }
    | { status: "error"; error: Error };
  ```
- **State variables are descriptive.** `[users, setUsers]`, `[isModalOpen, setIsModalOpen]`. Never `[data, setData]` or `[flag, setFlag]`.
- **Derive state, don't synchronize it.** If `fullName` can be computed from `firstName` and `lastName`, compute it. Don't store it in state and try to keep it in sync.

## Naming Conventions

- **Components:** PascalCase nouns: `UserProfile`, `NavigationBar`, `PaymentForm`.
- **Files:** PascalCase for components: `UserProfile.tsx`. camelCase for hooks: `useAuth.ts`. camelCase for utilities: `formatDate.ts`.
- **Handler implementations:** `handleAction` pattern: `handleClick`, `handleSubmit`, `handleUserSelect`.
- **Constants:** SCREAMING_SNAKE_CASE: `MAX_ITEMS_PER_PAGE`, `API_BASE_URL`.

## Error Handling

- **Use Error Boundaries** for declarative error handling in the component tree. Every major route or feature section should have its own Error Boundary.
- **Handle async errors explicitly.** Every `async` call in a `useEffect` or event handler must have error handling. Never let promises fail silently.
- **Show error UI, never null.** When an error occurs, render a meaningful fallback component, not `null` or a blank screen.

## Performance Patterns

- **Memoize expensive computations** with `useMemo`. Memoize callback references with `useCallback` only when passing them to child components that are wrapped in `React.memo`.
- **Don't over-memoize.** Only memoize when there's a measured or obvious performance benefit. Premature memoization adds complexity for no gain.
- **Lazy-load heavy components** with `React.lazy()` and `Suspense` for code splitting.

## TypeScript in React

- **Explicit return types on hooks.** Every custom hook declares its return type.
- **Use `interface` for props, `type` for unions.** `interface UserProfileProps` for component props. `type Theme = "light" | "dark"` for union types.
- **Never use `any`.** Use `unknown` when the type is truly unknown, then narrow it. Use generics for flexible types.
