# Builder Pattern Rule

**Category:** Creational

Separate the construction of a complex object from its representation so the same construction process can create different representations.

## When to Use

- The algorithm for creating a complex object must be independent of the parts and how they are assembled.
- The construction process must allow different representations of the object being built.
- Construction is multi-step, with optional parts, ordering rules or validation before the final object exists.

## When NOT to Use

- The object can be built in one shot — use a constructor with named arguments.
- There are only a few optional fields — a constructor or a static factory method is enough.
- The products share no structure, so the builder adds classes without adding clarity.

## Hard Rules

1. **Apply Builder only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Java has no named or default arguments, so a Builder is justified earlier than in newer languages — but only for objects with several optional fields. For one to three fields, a constructor or a static factory method is enough. When a library imposes a builder (`HttpRequest`, `StringBuilder`, `Calendar.Builder`), use it as-is.

```java
// ✅ Correct — immutable object with several optional fields built step by step
public final class ReportRequest {
    private final String branchCode;
    private final LocalDate from;
    private final LocalDate to;
    private final boolean includeInactive;

    private ReportRequest(Builder builder) {
        this.branchCode = builder.branchCode;
        this.from = builder.from;
        this.to = builder.to;
        this.includeInactive = builder.includeInactive;
    }

    public static Builder builder(String branchCode) {
        return new Builder(branchCode);
    }

    public static final class Builder {
        private final String branchCode;
        private LocalDate from = LocalDate.MIN;
        private LocalDate to = LocalDate.MAX;
        private boolean includeInactive = false;

        private Builder(String branchCode) {
            this.branchCode = branchCode;
        }

        public Builder from(LocalDate from) {
            this.from = from;
            return this;
        }

        public Builder to(LocalDate to) {
            this.to = to;
            return this;
        }

        public Builder includeInactive(boolean includeInactive) {
            this.includeInactive = includeInactive;
            return this;
        }

        public ReportRequest build() {
            return new ReportRequest(this);
        }
    }
}

ReportRequest request = ReportRequest.builder(branchCode).from(startDate).includeInactive(true).build();

// ❌ Wrong — a telescoping constructor with positional arguments that are easy to swap
new ReportRequest(branchCode, null, null, true);
```

## Related Patterns

- Abstract Factory (families in one shot vs. step-by-step construction)
- Composite (Builder often assembles trees)

## Why

Patterns buy flexibility with indirection. Use Builder when the flexibility it provides is actually needed today — not "just in case".
