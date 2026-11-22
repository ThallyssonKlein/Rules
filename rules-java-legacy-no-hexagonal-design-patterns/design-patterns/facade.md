# Facade Pattern Rule

**Category:** Structural

Provide a unified interface to a set of interfaces in a subsystem.

## When to Use

- You want a simple default interface to a complex or evolving subsystem.
- There are many tight dependencies between clients and the implementation classes of a subsystem.
- You want to layer subsystems by defining an entry point for each layer.

## When NOT to Use

- The subsystem is small and clients interact with only one or two classes.
- The facade accumulates real logic and becomes a god object — logic belongs in the subsystem or in use cases.
- Clients need fine-grained control; a facade does not stop them from bypassing it, so do not pretend it hides everything.

## Hard Rules

1. **Apply Facade only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** In a legacy workspace a facade is useful to hide a tangle of vendored jars, EJB 2.x home/remote lookups or several Daos behind one small interface. Keep it free of business logic — it only delegates.

```java
// ✅ Correct — one simple entry point; the facade only delegates
public class OrderFacade {
    private final OrderService orderService;
    private final InvoiceService invoiceService;
    private final StockService stockService;

    public OrderFacade(OrderService orderService, InvoiceService invoiceService, StockService stockService) {
        this.orderService = orderService;
        this.invoiceService = invoiceService;
        this.stockService = stockService;
    }

    public Invoice placeOrder(OrderRequest request) {
        Order order = orderService.create(request);
        stockService.reserve(order);
        return invoiceService.issueFor(order);
    }
}

// ❌ Wrong — every request handler orchestrates the three services and knows the order of the calls
Order order = orderService.create(request);
stockService.reserve(order);
invoiceService.issueFor(order);
```

## Related Patterns

- Adapter (new interface for a subsystem vs. reuse of an existing interface)
- Mediator (multidirectional vs. unidirectional)
- Abstract Factory (create subsystem objects)
- Singleton (facades are often single instances)

## Why

Patterns buy flexibility with indirection. Use Facade when the flexibility it provides is actually needed today — not "just in case".
