# Command Pattern Rule

**Category:** Behavioral

Encapsulate a request as an object, letting you parameterize clients, queue or log requests, and support undoable operations.

## When to Use

- You need an object-oriented replacement for callbacks.
- Requests must be queued, scheduled, logged or executed at a different time.
- You must support undo/redo or transactional behavior.

## When NOT to Use

- The action is simple, parameterless and not undoable — call a function.
- Undo is implemented by re-running inverse operations that can drift: store mementos or full state instead.
- A use case class already is the command; do not wrap it again.

## Hard Rules

1. **Apply Command only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** A command is a small object (or a `Runnable`/`Callable` lambda) that carries a request. Use it for undo/redo, queues or audit trails. In a container, hand a serializable command to JMS and let an MDB execute it instead of spawning threads.

```java
// ✅ Correct — commands as small immutable objects, executed by a single handler
public interface InventoryCommand {
    void execute();
}

public class AdjustStockCommand implements InventoryCommand {
    private final StockDao stockDao;
    private final String itemId;
    private final int delta;

    public AdjustStockCommand(StockDao stockDao, String itemId, int delta) {
        this.stockDao = stockDao;
        this.itemId = itemId;
        this.delta = delta;
    }

    @Override
    public void execute() {
        stockDao.adjust(itemId, delta);
    }
}

// ❌ Wrong — a Command class hierarchy with execute()/undo() for a one-line, non-undoable action
public abstract class BaseCommand { public abstract void execute(); public abstract void undo(); }
```

## Related Patterns

- Composite (macro commands)
- Memento (state needed to undo)
- Prototype (copy commands into history)

## Why

Patterns buy flexibility with indirection. Use Command when the flexibility it provides is actually needed today — not "just in case".
