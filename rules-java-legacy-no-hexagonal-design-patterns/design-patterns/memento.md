# Memento Pattern Rule

**Category:** Behavioral

Without violating encapsulation, capture and externalize an object's internal state so it can be restored later.

## When to Use

- A snapshot of an object's state must be saved to restore it later (undo, drafts, checkpoints).
- A direct interface to the state would expose implementation details and break encapsulation.

## When NOT to Use

- State is large or snapshots are frequent: memory and copy costs add up, and the caretaker cannot see what it is storing.
- State is already an immutable value — keep the previous value; no memento class is needed.
- State is persisted in a database — use versioning or event sourcing.

## Hard Rules

1. **Apply Memento only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** An immutable value class is the memento. Keep it opaque to everyone but the originator, and never serialize snapshots into the HTTP session unless the module already does so.

```java
// ✅ Correct — immutable snapshots of the editor state are kept for undo
public final class EditorState {
    private final String text;
    private final int cursor;

    public EditorState(String text, int cursor) {
        this.text = text;
        this.cursor = cursor;
    }

    public String getText() {
        return text;
    }

    public int getCursor() {
        return cursor;
    }
}

public class Editor {
    private static final int MAX_HISTORY_SIZE = 50;

    private final Deque<EditorState> history = new ArrayDeque<>();
    private EditorState current = new EditorState("", 0);

    public void changeText(String text, int cursor) {
        if (history.size() == MAX_HISTORY_SIZE) {
            history.removeFirst();
        }
        history.addLast(current);
        current = new EditorState(text, cursor);
    }

    public void undo() {
        if (!history.isEmpty()) {
            current = history.removeLast();
        }
    }
}

// ❌ Wrong — undo by re-running inverse operations that can drift, or exposing mutable internals as the snapshot
```

## Related Patterns

- Command (uses mementos for undo)
- Iterator (iteration state)

## Why

Patterns buy flexibility with indirection. Use Memento when the flexibility it provides is actually needed today — not "just in case".
