# Chain of Responsibility Pattern Rule

**Category:** Behavioral

Avoid coupling the sender of a request to its receiver by giving more than one object a chance to handle it.

## When to Use

- More than one object may handle a request and the handler is not known in advance.
- You want to issue a request to one of several objects without naming the receiver.
- The set of handlers should be specified dynamically (middleware pipelines, validation, approval flows).

## When NOT to Use

- Every request must be handled: nothing guarantees receipt, a request can fall off the end of the chain.
- The order is fixed and known — a plain sequence of function calls is clearer.
- Debugging flow across many handlers would outweigh the decoupling.

## Hard Rules

1. **Apply Chain of Responsibility only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** In Java EE the `javax.servlet.Filter` chain and EJB interceptors (`@AroundInvoke`) are already this pattern — use them instead of building your own pipeline for cross-cutting concerns (auth, logging, auditing).

```java
// ✅ Correct — each filter handles one concern and passes the request on
public class AuthFilter implements Filter {
    private static final Logger LOGGER = Logger.getLogger(AuthFilter.class.getName());

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        if (httpRequest.getUserPrincipal() == null) {
            LOGGER.warning("[AuthFilter] unauthenticated request rejected");
            ((HttpServletResponse) response).sendError(HttpServletResponse.SC_UNAUTHORIZED);
            return;
        }
        chain.doFilter(request, response);
    }

    @Override
    public void init(FilterConfig filterConfig) { }

    @Override
    public void destroy() { }
}

// ❌ Wrong — one giant servlet method with nested if/else for auth, auditing and validation
protected void doPost(HttpServletRequest request, HttpServletResponse response) {
    if (needsAuth(request)) { /* ... */ } else { /* ... */ }
}
```

## Related Patterns

- Composite (parent links as successor chain)
- Command (requests as objects)
- Template Method (decide to handle or forward)

## Why

Patterns buy flexibility with indirection. Use Chain of Responsibility when the flexibility it provides is actually needed today — not "just in case".
