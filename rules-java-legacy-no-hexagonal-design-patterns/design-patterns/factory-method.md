# Factory Method Pattern Rule

**Category:** Creational

Define an interface for creating an object, but let subclasses decide which class to instantiate.

## When to Use

- A class cannot anticipate the class of the objects it must create.
- A class wants its subclasses to specify the objects it creates.
- You want to localize the knowledge of which helper class is the delegate.

## When NOT to Use

- You would subclass the creator only to change which class is instantiated — prefer a static factory method with a `switch` over an enum, or a registry (`Map<Kind, Supplier<Product>>`).
- Only one concrete product exists and none is planned.
- Calling the factory method inside the creator's constructor: the subclass override is not ready yet; create lazily instead.

## Hard Rules

1. **Apply Factory Method only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** A static factory method with a `switch` over an enum, or a `Map<Kind, Supplier<Product>>`, replaces most creator subclasses. Java 8 has no `switch` expressions — use a classic `switch` statement with `return` per case.

```java
// ✅ Correct — a plain factory method; the choice of class lives in one place
public enum ExportFormat { PDF, CSV }

public final class ExporterFactory {
    private ExporterFactory() { }

    public static Exporter create(ExportFormat format) {
        switch (format) {
            case PDF:
                return new PdfExporter();
            case CSV:
                return new CsvExporter();
            default:
                throw new IllegalArgumentException("Unsupported export format: " + format);
        }
    }
}

// ❌ Wrong — an abstract creator with one subclass per format only to change what is instantiated
public abstract class ExporterCreator { public abstract Exporter create(); }
public class PdfExporterCreator extends ExporterCreator { public Exporter create() { return new PdfExporter(); } }
```

## Related Patterns

- Abstract Factory (often implemented with factory methods)
- Template Method (factory methods are usually called inside template methods)
- Prototype (avoids factory subclass hierarchies)

## Why

Patterns buy flexibility with indirection. Use Factory Method when the flexibility it provides is actually needed today — not "just in case".
