# Observer Pattern Rule

**Category:** Behavioral

Define a one-to-many dependency so that when one object changes state, all its dependents are notified automatically.

## When to Use

- An abstraction has two dependent aspects and you want to vary them independently.
- A change to one object requires changing an unknown or open-ended number of others.
- An object should notify others without assuming who they are (domain events, UI state).

## When NOT to Use

- Updates can cascade unexpectedly because observers do not know about each other.
- There is exactly one fixed listener — call it directly.
- Observers leak: every registration must have a matching unregistration tied to the owner's lifecycle (`@PreDestroy`, `destroy()`, a `finally` block) so listeners are removed on teardown.
- A cross-process or durable notification is needed — use a message broker, not an in-memory observer.

## Hard Rules

1. **Apply Observer only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** `java.util.Observable`/`Observer` are rigid (a class, not an interface) and deprecated in later JDKs — do not use them. Use a small listener interface, or `java.beans.PropertyChangeSupport`. In a Java EE module prefer CDI events or JMS topics when the server provides them. Always provide a way to unregister, and use `CopyOnWriteArrayList` when listeners can be added during notification.

```java
// ✅ Correct — the subject exposes a listener interface with register and unregister
public interface StockListener {
    void onStockChanged(String itemId, int quantity);
}

public class StockLevels {
    private final List<StockListener> listeners = new CopyOnWriteArrayList<>();

    public void addListener(StockListener listener) {
        listeners.add(listener);
    }

    public void removeListener(StockListener listener) {
        listeners.remove(listener);
    }

    public void update(String itemId, int quantity) {
        listeners.forEach(listener -> listener.onStockChanged(itemId, quantity));
    }
}

// ❌ Wrong — extending java.util.Observable, or a listener list that is never unregistered (leak)
public class StockLevels extends Observable { }
```

## Related Patterns

- Mediator (change manager)
- Singleton (change manager)

## Why

Patterns buy flexibility with indirection. Use Observer when the flexibility it provides is actually needed today — not "just in case".
