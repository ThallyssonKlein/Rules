# Proxy Pattern Rule

**Category:** Structural

Provide a surrogate or placeholder for another object to control access to it.

## When to Use

- Remote proxy: represent an object in another address space (HTTP/gRPC client behind the interface).
- Virtual proxy: defer creation of an expensive object until it is needed (lazy loading).
- Protection proxy: check caller permissions before delegating.
- Smart reference: add housekeeping on access (rate limiting, reference counting, copy-on-write).

## When NOT to Use

- Direct access is already fast, safe and local.
- The goal is to add responsibilities — that is Decorator.
- The indirection would hide real costs (network trips, lazy initialization) from callers; make them visible in the type or name (`Remote*`, `Lazy*`, a documented checked exception).

## Hard Rules

1. **Apply Proxy only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** `java.lang.reflect.Proxy` and EJB/CDI interceptors already generate proxies for transactions and security — do not stack your own on top. Write a proxy by hand only for protection, lazy-loading or smart-reference concerns.

```java
// ✅ Correct — protection proxy: same interface, access checked in one place
public class AuthorizedDocumentService implements DocumentService {
    private final DocumentService delegate;
    private final Session session;

    public AuthorizedDocumentService(DocumentService delegate, Session session) {
        this.delegate = delegate;
        this.session = session;
    }

    @Override
    public void delete(String id) {
        if (!session.canDelete()) {
            throw new IllegalStateException("User is not allowed to delete documents");
        }
        delegate.delete(id);
    }
}

// ❌ Wrong — every caller repeats the permission check before calling delete
if (session.canDelete()) { documentService.delete(id); }
```

## Related Patterns

- Adapter (different interface)
- Decorator (adds behavior, composes recursively)

## Why

Patterns buy flexibility with indirection. Use Proxy when the flexibility it provides is actually needed today — not "just in case".
