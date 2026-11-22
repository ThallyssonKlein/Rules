# Visitor Pattern Rule

**Category:** Behavioral

Represent an operation to be performed on the elements of an object structure without changing their classes.

## When to Use

- An object structure has many classes with different interfaces and operations depend on the concrete class.
- Many unrelated operations must be performed over the structure without polluting element classes.
- The element hierarchy is stable but new operations are added often.

## When NOT to Use

- The element hierarchy changes often: each new element forces a change in the visitor interface and every concrete visitor.
- It forces elements to expose internals so visitors can work, breaking encapsulation.
- Operations are few and stable: a plain method on each element is simpler than double dispatch.

## Hard Rules

1. **Apply Visitor only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Without sealed types or pattern matching, Visitor is the only way to get compile-time-checked dispatch over a closed hierarchy. Use it only when the hierarchy is stable and the operations change often; otherwise a method on the element is simpler.

```java
// ✅ Correct — double dispatch over a stable hierarchy; adding an operation needs no change to the elements
public interface DocumentVisitor<R> {
    R visitParagraph(Paragraph paragraph);
    R visitPicture(Picture picture);
}

public interface Block {
    <R> R accept(DocumentVisitor<R> visitor);
}

public class Paragraph implements Block {
    private final String value;

    public Paragraph(String value) {
        this.value = value;
    }

    public String getValue() {
        return value;
    }

    @Override
    public <R> R accept(DocumentVisitor<R> visitor) {
        return visitor.visitParagraph(this);
    }
}

// ❌ Wrong — instanceof chains repeated wherever the hierarchy is traversed
if (block instanceof Paragraph) { /* ... */ } else if (block instanceof Picture) { /* ... */ }
```

## Related Patterns

- Composite (visitors traverse composites)
- Interpreter (evaluate ASTs)

## Why

Patterns buy flexibility with indirection. Use Visitor when the flexibility it provides is actually needed today — not "just in case".
