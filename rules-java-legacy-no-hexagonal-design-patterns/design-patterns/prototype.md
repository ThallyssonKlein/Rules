# Prototype Pattern Rule

**Category:** Creational

Specify the kinds of objects to create using a prototypical instance, and create new objects by copying it.

## When to Use

- The classes to instantiate are specified at run time.
- You want to avoid a hierarchy of factories parallel to the product hierarchy.
- Instances have only a few combinations of state, so cloning pre-configured prototypes is easier than building them each time.

## When NOT to Use

- Objects are easily built by a constructor or factory — cloning adds friction.
- Objects hold circular references, handles, sockets or other non-copyable members: deep vs. shallow copy becomes error-prone.
- Plain data objects: use a copy constructor or an immutable class instead of a Prototype hierarchy.

## Hard Rules

1. **Apply Prototype only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Avoid `Cloneable`/`clone()` (shallow by default, fragile contract). Use a copy constructor or a copy factory that deep-copies mutable fields. Prefer immutable value classes so no copy is needed at all.

```java
// ✅ Correct — a copy constructor creates an independent instance from a pre-configured one
public class SearchFilter {
    private String category;
    private int maxPrice;
    private final List<String> tags;

    public SearchFilter(String category, int maxPrice, List<String> tags) {
        this.category = category;
        this.maxPrice = maxPrice;
        this.tags = new ArrayList<>(tags);
    }

    public SearchFilter(SearchFilter other) {
        this(other.category, other.maxPrice, other.tags);
    }

    public void setMaxPrice(int maxPrice) {
        this.maxPrice = maxPrice;
    }
}

SearchFilter cheapFilter = new SearchFilter(defaultFilter);
cheapFilter.setMaxPrice(CHEAP_PRICE_LIMIT);

// ❌ Wrong — Cloneable/clone() that shares the same mutable list between copies
public class SearchFilter implements Cloneable { private List<String> tags; }
```

## Related Patterns

- Abstract Factory (competitor; prototypes can replace factory subclasses)
- Composite and Decorator (cloning whole trees)
- Singleton (prototype registries)

## Why

Patterns buy flexibility with indirection. Use Prototype when the flexibility it provides is actually needed today — not "just in case".
