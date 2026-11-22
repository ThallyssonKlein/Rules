# Strategy Pattern Rule

**Category:** Behavioral

Define a family of algorithms, encapsulate each one, and make them interchangeable.

## When to Use

- Many related classes differ only in behavior.
- You need variants of an algorithm (pricing, sorting, routing, retry policy).
- An algorithm uses data that clients should not know about.
- A class has large conditionals that select among behaviors.

## When NOT to Use

- Only one algorithm exists or the variation is a single parameter.
- A function parameter suffices: in Java 8 prefer passing a lambda or a `java.util.function` type over a one-method class.
- Clients must understand the differences between strategies to choose; if they cannot, selection logic belongs elsewhere.
- It would add classes and context-to-strategy parameter passing that most strategies ignore.

## Hard Rules

1. **Apply Strategy only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** In Java 8 a lambda, a method reference or a `Comparator`/`Function` replaces a one-method strategy class. Promote it to a named interface only when it carries real behavior or needs a name in the domain.

```java
// ✅ Correct — the algorithm is a value passed in
public enum SortOrder {
    PRICE(Comparator.comparing(Product::getPrice)),
    NAME(Comparator.comparing(Product::getName));

    private final Comparator<Product> comparator;

    SortOrder(Comparator<Product> comparator) {
        this.comparator = comparator;
    }

    public Comparator<Product> getComparator() {
        return comparator;
    }
}

List<Product> sorted = products.stream()
        .sorted(order.getComparator())
        .collect(Collectors.toList());

// ❌ Wrong — an if/else chain on a String "sortType", or one class per trivial comparator
if ("price".equals(sortType)) { /* ... */ } else if ("name".equals(sortType)) { /* ... */ }
```

## Related Patterns

- Template Method (inheritance vs. delegation)
- Flyweight (stateless strategies can be shared)
- Decorator (skin vs. guts)

## Why

Patterns buy flexibility with indirection. Use Strategy when the flexibility it provides is actually needed today — not "just in case".
