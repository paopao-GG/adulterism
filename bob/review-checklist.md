# Bob's Review Checklist (2025 Edition)

Detailed criteria for code review. This file is loaded on-demand when Bob needs specifics.

> Sources: [OWASP Code Review Guide](https://owasp.org/www-project-code-review-guide/), [TypeScript Best Practices 2025](https://dev.to/mitu_mariam/typescript-best-practices-in-2025-57hb), [React Performance Optimization 2025](https://dev.to/alex_bobes/react-performance-optimization-15-best-practices-for-2025-17l9), [Node.js Don't Block Event Loop](https://nodejs.org/en/docs/guides/dont-block-the-event-loop)

---

## DRY (Don't Repeat Yourself)

### Red Flags
- Same code block appears 2+ times
- Similar logic with minor variations (should be parameterized)
- Magic strings/numbers repeated without constants
- Copy-pasted error handling
- Duplicated validation logic
- Same API calls with different parameters (should be a function)

### Acceptable Exceptions
- Test code (some duplication aids readability)
- Generated code (don't hand-edit)
- Intentional denormalization for performance
- When abstraction would require more code than duplication

---

## YAGNI (You Aren't Gonna Need It)

### Red Flags
- Interfaces with single implementations (and no plans for more)
- Configuration options with only one valid value
- Abstract factories for one concrete type
- "Plugin systems" with one plugin
- Feature flags that will never be toggled
- Commented-out code "for later"
- TODO comments older than 3 months
- Parameters that are always passed the same value
- Unused function parameters
- Overly generic solutions to specific problems

### Acceptable Exceptions
- Library/SDK code designed for external use
- Explicit product requirements for extensibility
- Compliance/audit requirements

---

## KISS (Keep It Simple, Stupid)

### Red Flags
- Nested ternaries (more than 2 levels)
- Callback hell (more than 3 levels)
- "Clever" one-liners that sacrifice readability
- Custom implementations of stdlib functionality
- Unnecessary indirection layers
- Premature optimization without benchmarks
- Design patterns applied without clear benefit
- Microservices for monolith-appropriate workloads
- Generic type gymnastics for simple data
- Regex when string methods suffice

### Acceptable Exceptions
- Genuine performance requirements (with benchmarks)
- Domain complexity that can't be simplified
- Regulatory/compliance requirements

---

## Security (OWASP 2025)

### Critical (BLOCKER if found)
- Hardcoded credentials/secrets
- SQL injection vulnerabilities (string concatenation in queries)
- XSS vulnerabilities (unsanitized user input in HTML/DOM)
- Command injection (user input in shell commands)
- Path traversal (user input in file paths)
- Insecure deserialization
- Missing authentication on sensitive endpoints
- Exposed internal errors to users
- Missing server-side validation (client-only validation)

### Warning (SUGGESTION)
- Missing rate limiting on auth endpoints
- Overly permissive CORS
- Sensitive data in logs
- Missing input validation at system boundaries
- Weak randomness for security purposes (`Math.random()` for tokens)
- Missing HTTPS enforcement
- JWT stored in localStorage (use httpOnly cookies)
- Missing CSRF protection on state-changing endpoints

### 2025 Focus Areas
- **Dependency security**: Check for known vulnerabilities in dependencies
- **Supply chain**: Verify package integrity, use lockfiles
- **Secure-by-Design**: Security should be architectural, not bolted on

---

## TypeScript (2025 Patterns)

### Configuration (tsconfig.json)
Check that these strict options are enabled:
- `strict: true` (baseline)
- `noUncheckedIndexedAccess: true` (catches undefined array access)
- `exactOptionalPropertyTypes: true` (stricter optional handling)

### Red Flags
- `any` type (use `unknown` for truly dynamic data)
- Type assertions (`as`) without runtime validation
- Non-null assertions (`!`) without guards
- Missing return types on exported functions
- `// @ts-ignore` without explanation
- `// @ts-expect-error` that no longer errors
- Loose union types where discriminated unions fit

### Modern Patterns to Use
- **`satisfies` operator**: Type checking while preserving inference
  ```typescript
  const config = { port: 3000 } satisfies ServerConfig;
  ```
- **Template literal types**: For dynamic string patterns
  ```typescript
  type Route = `/${string}`;
  ```
- **Discriminated unions**: For state machines
  ```typescript
  type State = { status: 'loading' } | { status: 'success'; data: T };
  ```
- **`readonly`**: For immutable data structures
- **Branded types**: For type-safe IDs
  ```typescript
  type UserId = string & { readonly brand: unique symbol };
  ```

### Anti-Patterns
- Using `enum` for string unions (use `as const` instead)
- Class inheritance for composition problems
- Overly complex generics that hurt readability

---

## React (2025 Patterns)

### Performance
- **React Compiler (React 19+)**: Auto-memoization is available, but doesn't fix architectural issues
- **Don't premature optimize**: Measure before using `useMemo`/`useCallback`
- **Bundle size**: Use code-splitting with `React.lazy()` for heavy components
- **Tree shaking**: Use proper import patterns (`import { x } from 'lib'` not `import * as lib`)

### Error Boundaries
- **Page-level**: Wrap top-level routes
- **Critical components**: Wrap auth, payment, data fetching
- **Third-party integrations**: Wrap external libraries
- **Don't overuse**: Too granular = unnecessary re-renders

### State Management
- **Local first**: Use local state before reaching for global
- **Question if you need a state library**: Context API + useReducer often enough
- **Co-locate state**: Keep state close to where it's used

### Red Flags
- Props drilling through 4+ levels (use context or composition)
- `useEffect` for derived state (use `useMemo` or compute inline)
- `useEffect` with missing dependencies
- Inline object/array creation in render (causes re-renders)
- Large components (>300 lines)
- Missing `key` prop or using index as key for dynamic lists

### Next.js Specific
- Client components importing server-only code
- Missing `'use client'` directive
- Unnecessary client components (could be server)
- Large client bundles from improper code splitting

---

## Node.js (Event Loop)

### BLOCKER: Event Loop Blocking

These operations block the event loop and kill performance:

1. **Vulnerable Regular Expressions (ReDoS)**
   ```javascript
   // BAD: Exponential backtracking
   const regex = /^(a+)+$/;
   ```

2. **Large JSON Operations**
   ```javascript
   // BAD: Blocks for large objects
   JSON.parse(largeString);
   JSON.stringify(largeObject);
   ```

3. **Synchronous I/O**
   ```javascript
   // BAD: Never use sync methods in production
   fs.readFileSync();
   fs.writeFileSync();
   ```

4. **CPU-Intensive Loops**
   ```javascript
   // BAD: Blocks the event loop
   for (let i = 0; i < 1000000; i++) { /* heavy computation */ }
   ```

### Solutions
- Use **Worker Threads** for CPU-intensive work
- Use **Child Processes** for separate scripts
- Use **streaming** for large data (`fs.createReadStream`)
- Break work into **chunks** with `setImmediate()`
- Calculate large object sizes from headers, not `Buffer.byteLength()`

### Async Patterns
- Use `async/await` consistently (not callback pyramids)
- Always handle promise rejections
- Use `Promise.all()` for parallel operations
- Use `Promise.allSettled()` when partial failure is acceptable

---

## Naming

### Red Flags
- Single letter variables (except `i`, `j` in loops, `e` for events)
- Misleading names (function does more/less than name implies)
- Inconsistent conventions (camelCase mixed with snake_case)
- Generic names (`data`, `info`, `item`, `temp`, `result`)
- Abbreviations that aren't universally known
- Boolean variables without `is`/`has`/`should`/`can` prefix
- Functions without verb prefix
- React components that don't start with capital letter

### Good Patterns
- `getUserById` not `getUser` (specific)
- `isAuthenticated` not `authenticated` (boolean clarity)
- `handleSubmit` not `submit` (event handler clarity)
- `formatCurrency` not `currency` (function clarity)
- `useAuth` for hooks (hook convention)

---

## Error Handling

### Red Flags
- Empty catch blocks
- Catching and ignoring errors
- Generic error messages to users ("Something went wrong")
- Missing error boundaries (React)
- No fallback for failed fetches
- Throwing strings instead of Error objects
- Missing finally blocks for cleanup
- No timeout on external calls
- `catch (e) { throw e }` (pointless catch)

### Questions to Ask
- What happens if this fails?
- Is the error message actionable for users?
- Are errors logged appropriately (with context, without sensitive data)?
- Is there retry logic where needed?
- Are transient failures handled differently from permanent ones?

---

## Testing Considerations

### Red Flags
- No tests for new functionality
- Tests that don't assert anything meaningful
- Tests that are tightly coupled to implementation
- Missing edge case coverage
- Flaky tests (timing-dependent)
- Tests that require specific environment setup
- Mocking everything (test nothing)
- 100% coverage with no useful assertions

### Questions to Ask
- What happens with empty input?
- What happens with null/undefined?
- What happens at boundaries (0, max int, empty string)?
- What happens when external services fail?
- Are error paths tested?

---

## Code Organization

### Red Flags
- Functions longer than 50 lines
- Files longer than 500 lines
- Deeply nested conditionals (>3 levels)
- Circular dependencies
- God objects/functions that do everything
- Mixed concerns in single file
- Business logic in UI components
- Database queries in API handlers (no service layer)

### Good Patterns
- One responsibility per file
- Clear separation of concerns
- Predictable file structure
- Co-located tests
- Feature-based organization over layer-based (for large apps)

---

## Framework-Specific Quick Reference

### Express/Fastify
- Async error handling middleware
- Request validation (Zod, Joi, etc.)
- Rate limiting on public endpoints
- Helmet for security headers

### Prisma/ORMs
- N+1 query detection (use `include` properly)
- Transaction usage for multi-step operations
- Migration files for schema changes

### Supabase
- RLS policies for data access
- No hardcoded service role key in client code
- Proper auth state handling

### Tailwind CSS
- Avoid inline styles when Tailwind class exists
- Use design system tokens (not arbitrary values like `text-[17px]`)
- Extract repeated class combinations to components
