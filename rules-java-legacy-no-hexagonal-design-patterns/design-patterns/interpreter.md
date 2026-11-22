# Interpreter Pattern Rule

**Category:** Behavioral

Given a language, define a representation for its grammar along with an interpreter that uses it to interpret sentences.

## When to Use

- The grammar is simple and can be represented as an abstract syntax tree.
- Efficiency is not critical (small rule DSLs, filter expressions, pricing rules).

## When NOT to Use

- The grammar is complex: the class hierarchy explodes — use a parser generator or a library.
- Performance matters: translate to bytecode or a state machine instead of walking trees.
- A JSON/XML configuration or a small set of `enum` constants with behavior is enough.

## Hard Rules

1. **Apply Interpreter only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** Without sealed types, model the grammar as an interface with one small class per expression. Use it only for small, stable rule languages (filters, pricing, feature flags); for anything larger use an existing parser library already vendored in the module.

```java
// ✅ Correct — a small grammar as expression classes, each interpreting itself
public interface Rule {
    boolean matches(Map<String, String> item);
}

public class EqualsRule implements Rule {
    private final String field;
    private final String value;

    public EqualsRule(String field, String value) {
        this.field = field;
        this.value = value;
    }

    @Override
    public boolean matches(Map<String, String> item) {
        return value.equals(item.get(field));
    }
}

public class AndRule implements Rule {
    private final Rule left;
    private final Rule right;

    public AndRule(Rule left, Rule right) {
        this.left = left;
        this.right = right;
    }

    @Override
    public boolean matches(Map<String, String> item) {
        return left.matches(item) && right.matches(item);
    }
}

// ❌ Wrong — parsing rule strings with regexes and nested ifs spread across the application
```

## Related Patterns

- Composite (the AST is a composite)
- Flyweight (share terminals)
- Visitor (separate evaluation from nodes)
- Iterator (traverse the tree)

## Why

Patterns buy flexibility with indirection. Use Interpreter when the flexibility it provides is actually needed today — not "just in case".
