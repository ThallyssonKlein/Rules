# State Pattern Rule

**Category:** Behavioral

Allow an object to alter its behavior when its internal state changes.

## When to Use

- Behavior depends on state and must change at run time.
- Operations contain large multipart conditionals that depend on the object's state.

## When NOT to Use

- There are two or three states and a few transitions — an `enum` with a `switch` is simpler.
- Fixed transitions: a transition table is enough, though less flexible for arbitrary actions.
- State classes would multiply with little behavior in each.

## Hard Rules

1. **Apply State only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** For a few states, an `enum` with a `switch` is enough. Use a state interface with one class per state only when each state carries substantial, distinct behavior. Java 8 has no sealed types, so keep state classes package-private or final.

```java
// ✅ Correct — the state is an enum whose constants own the allowed transitions
public enum OrderStatus {
    CREATED {
        @Override
        public OrderStatus next() {
            return PAID;
        }
    },
    PAID {
        @Override
        public OrderStatus next() {
            return SHIPPED;
        }
    },
    SHIPPED {
        @Override
        public OrderStatus next() {
            throw new IllegalStateException("Order already shipped");
        }
    };

    public abstract OrderStatus next();
}

// ❌ Wrong — separate booleans (isPaid, isShipped, isCancelled) that can contradict each other
if (order.isPaid() && !order.isShipped() && !order.isCancelled()) { /* ... */ }
```

## Related Patterns

- Flyweight (share stateless State objects)
- Singleton (State objects are often single instances)

## Why

Patterns buy flexibility with indirection. Use State when the flexibility it provides is actually needed today — not "just in case".
