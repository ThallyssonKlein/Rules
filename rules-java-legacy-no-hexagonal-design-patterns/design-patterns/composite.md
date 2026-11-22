# Composite Pattern Rule

**Category:** Structural

Compose objects into tree structures to represent part-whole hierarchies, letting clients treat individual objects and compositions uniformly.

## When to Use

- You represent part-whole hierarchies (menus, file systems, permission groups, UI trees, rule sets).
- Clients should ignore the difference between a single element and a group of elements.

## When NOT to Use

- The structure is flat or has a fixed depth — a plain array is enough.
- You must restrict which component types a composite may hold: the pattern makes the design overly general and pushes checks to run time.
- Leaves would be forced to implement child-management methods they cannot support.

## Hard Rules

1. **Apply Composite only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Use Composite for genuine tree structures (permissions, menus, pricing rules, org units) where callers must treat a single element and a group uniformly.

```java
// ✅ Correct — a single element and a group are used through the same interface
public interface Permission {
    boolean isGrantedTo(User user);
}

public class SinglePermission implements Permission {
    private final String name;

    public SinglePermission(String name) {
        this.name = name;
    }

    @Override
    public boolean isGrantedTo(User user) {
        return user.getPermissions().contains(name);
    }
}

public class PermissionGroup implements Permission {
    private final List<Permission> children;

    public PermissionGroup(List<Permission> children) {
        this.children = Collections.unmodifiableList(new ArrayList<>(children));
    }

    @Override
    public boolean isGrantedTo(User user) {
        return children.stream().allMatch(child -> child.isGrantedTo(user));
    }
}

// ❌ Wrong — callers check "is this a group or a single one?" before every use
if (permission instanceof PermissionGroup) { /* iterate children */ } else { /* ... */ }
```

## Related Patterns

- Decorator (similar structure, different intent)
- Iterator and Visitor (traverse/operate on composites)
- Flyweight (share leaf nodes)
- Chain of Responsibility (parent links as successor chain)

## Why

Patterns buy flexibility with indirection. Use Composite when the flexibility it provides is actually needed today — not "just in case".
