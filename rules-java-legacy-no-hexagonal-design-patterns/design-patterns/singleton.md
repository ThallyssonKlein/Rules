# Singleton Pattern Rule

**Category:** Creational

Ensure a class has only one instance and provide a global point of access to it.

## When to Use

- There must be exactly one instance and clients need a well-known access point (e.g. a connection pool, a configuration registry).
- The sole instance should be extensible by subclassing without changing client code.

## When NOT to Use

- Almost always in application code: it introduces global state, hides dependencies and makes tests hard to isolate.
- The dependency can be injected instead — let the container manage one instance (EJB `@Singleton`, a CDI scoped bean) or pass it through the constructor; avoid static state that is hard to reset in tests.
- You might need more than one instance later (per tenant, per test).

## Hard Rules

1. **Apply Singleton only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** In a container, a singleton is a container-managed bean (EJB 3.1 `@Singleton`, or a CDI `@ApplicationScoped` bean if the server supports it) — never hand-roll one inside a managed component. Outside the container, prefer a single-element `enum` or the initialization-on-demand holder idiom; avoid double-checked locking. Singletons must not hold per-request state.

```java
// ✅ Correct — container-managed singleton, injected where needed
@Singleton
public class ExchangeRateCache {
    private final ConcurrentMap<String, BigDecimal> rates = new ConcurrentHashMap<>();

    public Optional<BigDecimal> find(String currency) {
        return Optional.ofNullable(rates.get(currency));
    }
}

// ✅ Correct — outside the container: initialization-on-demand holder, thread-safe and lazy
public final class ConfigRegistry {
    private ConfigRegistry() { }

    private static final class Holder {
        private static final ConfigRegistry INSTANCE = new ConfigRegistry();
    }

    public static ConfigRegistry getInstance() {
        return Holder.INSTANCE;
    }
}

// ❌ Wrong — lazy static field with an unsynchronized null check, or a singleton that stores request or user state
private static ConfigRegistry instance;
public static ConfigRegistry getInstance() { if (instance == null) { instance = new ConfigRegistry(); } return instance; }
```

## Related Patterns

- Abstract Factory, Builder, Prototype (their managers are often singletons)
- Facade and State (often singletons)

## Why

Patterns buy flexibility with indirection. Use Singleton when the flexibility it provides is actually needed today — not "just in case".
