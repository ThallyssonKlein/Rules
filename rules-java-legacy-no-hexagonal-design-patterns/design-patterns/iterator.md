# Iterator Pattern Rule

**Category:** Behavioral

Provide a way to access the elements of an aggregate sequentially without exposing its underlying representation.

## When to Use

- You access an aggregate's contents without exposing its internal structure.
- You support multiple simultaneous traversals.
- You want a uniform interface for traversing different structures.

## When NOT to Use

- The language already provides it: use `Iterable`, `Iterator` and `Stream` (or a paged Dao query) — do not hand-roll an Iterator class.
- The collection is a plain array and `map`/`filter`/`reduce` express the intent.
- Traversing a deep recursive structure with an external iterator needs explicit stack bookkeeping; a recursive generator is simpler.

## Hard Rules

1. **Apply Iterator only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Java already provides the pattern: `Iterable`, `Iterator` and `Stream`. Implement `Iterator` by hand only for a custom aggregate, and never expose its internal collection.

```java
// ✅ Correct — the aggregate is Iterable; callers traverse without knowing its structure
public class FolderNode implements Iterable<FolderNode> {
    private final String name;
    private final List<FolderNode> children;

    public FolderNode(String name, List<FolderNode> children) {
        this.name = name;
        this.children = Collections.unmodifiableList(new ArrayList<>(children));
    }

    public String getName() {
        return name;
    }

    @Override
    public Iterator<FolderNode> iterator() {
        return children.iterator();
    }
}

for (FolderNode child : root) {
    LOGGER.info("[FolderReport] child: " + child.getName());
}

// ❌ Wrong — a getChildren() that returns the internal mutable list, or a hand-rolled iterator with an explicit stack for a simple traversal
```

## Related Patterns

- Composite (iterators traverse trees)
- Factory Method (polymorphic iterators)
- Memento (iteration state)

## Why

Patterns buy flexibility with indirection. Use Iterator when the flexibility it provides is actually needed today — not "just in case".
