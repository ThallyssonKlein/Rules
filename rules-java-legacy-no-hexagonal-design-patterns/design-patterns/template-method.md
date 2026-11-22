# Template Method Pattern Rule

**Category:** Behavioral

Define the skeleton of an algorithm in an operation, deferring some steps to subclasses.

## When to Use

- Implement the invariant parts of an algorithm once and let subclasses supply the variable parts.
- Common behavior among subclasses should be factored out to avoid duplication.
- You want to control extension points with hook operations.

## When NOT to Use

- The variation can be a function passed in — use Strategy and favor composition over inheritance.
- Control flow becomes hard to trace (Hollywood principle) and subclass authors cannot tell mandatory steps from optional hooks.
- Subclasses override most steps: the skeleton adds no value.

## Hard Rules

1. **Apply Template Method only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Prefer composition (lambdas, injected collaborators) over an abstract base class with overridable steps. Servlet `doGet`/`doPost` and `HttpServlet.service` are already template methods — do not stack your own base servlets on top without a clear need.

```java
// ✅ Correct — fixed algorithm, variable steps injected
public interface SyncSteps<T> {
    T fetch();
    void persist(T data);
}

public class SyncRunner {
    private static final Logger LOGGER = Logger.getLogger(SyncRunner.class.getName());

    public <T> void sync(SyncSteps<T> steps) {
        T data = steps.fetch();
        steps.persist(data);
        LOGGER.info("[SyncRunner] sync completed");
    }
}

// ❌ Wrong — an abstract BaseSyncJob with many overridable hooks that subclasses must know how to combine
public abstract class BaseSyncJob { protected void beforeSync() { } protected abstract void fetch(); protected void afterSync() { } }
```

## Related Patterns

- Factory Method (often called inside template methods)
- Strategy (delegation to vary the whole algorithm)

## Why

Patterns buy flexibility with indirection. Use Template Method when the flexibility it provides is actually needed today — not "just in case".
