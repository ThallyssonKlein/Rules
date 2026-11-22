# Adapter Pattern Rule

**Category:** Structural

Convert the interface of a class into another interface clients expect.

## When to Use

- You want to use an existing class (SDK, legacy module, third-party API) whose interface does not match the one you need.
- You want to create a reusable class that cooperates with unrelated or unforeseen classes.
- At an architectural boundary: wrap an external SDK behind a port so the domain never imports it.

## When NOT to Use

- You can change the original interface directly or a small refactor removes the mismatch.
- You only need to change responsibilities, not the interface — that is Decorator.
- The adaptee behavior must be overridden deeply: an object adapter makes this harder.

## Hard Rules

1. **Apply Adapter only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Typical legacy use: wrap a vendored jar, a legacy SOAP/EJB 2.x client or a third-party SDK so the rest of the module depends on an interface the module owns, not on the vendor's types.

```java
// ✅ Correct — the adapter converts the vendor shape into the module's own interface
public interface BranchLookup {
    Optional<Branch> findByCode(String code);
}

public class LegacyBranchClientAdapter implements BranchLookup {
    private final LegacyBranchClient client;

    public LegacyBranchClientAdapter(LegacyBranchClient client) {
        this.client = client;
    }

    @Override
    public Optional<Branch> findByCode(String code) {
        LegacyBranchRecord record = client.fetchBranch(code);
        return record == null
                ? Optional.<Branch>empty()
                : Optional.of(new Branch(record.getCd(), record.getNm()));
    }
}

// ❌ Wrong — every Service imports the vendor class and re-maps its fields
LegacyBranchRecord record = legacyBranchClient.fetchBranch(code);
String name = record.getNm();
```

## Related Patterns

- Bridge (similar structure, designed up-front)
- Decorator (same interface, new behavior)
- Proxy (same interface, controlled access)

## Why

Patterns buy flexibility with indirection. Use Adapter when the flexibility it provides is actually needed today — not "just in case".
