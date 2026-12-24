---
description: "Use before choosing or applying a design pattern (Factory, Strategy, Observer...) or a refactor that needs one."
---

# Design Patterns Overview Rule

Design patterns are tools, not goals. Apply one only to solve a concrete, present problem.

## Hard Rules

1. **Never apply a pattern indiscriminately.**
   Patterns buy flexibility with extra indirection. Introduce one only when that flexibility is actually needed now. Before adding a pattern, state the problem it solves in one sentence.

2. **Prefer the simplest Java 8 construct first.**
   Lambdas and method references, `java.util.function` types, `Comparator`, enums with behavior, `Optional`, streams, immutable classes, constructor injection and container-managed beans (EJB/CDI) replace many classic patterns: Strategy → lambda or `Comparator`, Observer → listener interface, CDI event or JMS topic, Chain of Responsibility → `javax.servlet.Filter` / EJB interceptors, Decorator → `java.io`-style wrappers or interceptors, Iterator → `Iterable`/`Stream`, State → enum with behavior, Singleton → one container-managed instance (EJB `@Singleton`), Builder → constructor or static factory method (use a Builder only for several optional fields), Prototype → copy constructor (never `clone()`), Template Method → composition. Java 8 has no records or sealed types, so Visitor and the immutable-class shape stay available where they fit.

3. **Check both lists before choosing.**
   Each pattern has its own file in `.claude/patterns/` (e.g. `.claude/patterns/strategy.md`), which is **not** loaded automatically. Before choosing a pattern, read that file on demand (only the ones you are considering). Each has a **When to Use** and a **When NOT to Use** section. Both must be consulted.

4. **Start with Factory Method / static factory methods and evolve.**
   Move to Abstract Factory, Prototype or Builder only when more flexibility is proven necessary.

5. **Do not combine patterns without a reason.**
   Every added pattern is another thing a reader must learn.

## Catalog

| Category | Patterns |
| --- | --- |
| Creational | abstract-factory, builder, factory-method, prototype, singleton |
| Structural | adapter, bridge, composite, decorator, facade, flyweight, proxy |
| Behavioral | chain-of-responsibility, command, interpreter, iterator, mediator, memento, observer, state, strategy, template-method, visitor |

## Why

Source: *Design Patterns: Elements of Reusable Object-Oriented Software* (Gamma, Helm, Johnson, Vlissides). The book itself warns that patterns "should not be applied indiscriminately" and "only when the flexibility they afford is actually needed".
