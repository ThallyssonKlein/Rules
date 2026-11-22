# Mediator Pattern Rule

**Category:** Behavioral

Define an object that encapsulates how a set of objects interact, promoting loose coupling.

## When to Use

- A set of objects communicates in well-defined but complex ways, producing tangled interdependencies.
- An object is hard to reuse because it refers to many others.
- Behavior distributed among several classes should be customizable without much subclassing.

## When NOT to Use

- There are only two collaborators — let them talk directly.
- The mediator absorbs every rule and becomes a monolith: keep it a coordinator, not a dumping ground.
- A simple event or callback is enough.

## Hard Rules

1. **Apply Mediator only when at least one "When to Use" condition is true.** If none applies, use the simpler alternative.
2. **If any "When NOT to Use" condition applies, do not introduce the pattern.** Prefer static methods, interfaces and composition.
3. **Name the pattern in the class name only when it adds meaning** (e.g. `CachedUserDao`, not `UserDaoDecoratorImpl`).

## Java Example

**Java 8 note:** In a layered module the Service (or a dedicated coordinator) is the natural mediator: collaborating components report to it and never reference each other directly.

```java
// ✅ Correct — components know only the mediator; the mediator coordinates them
public class CheckoutCoordinator {
    private final ShippingCalculator shippingCalculator;
    private final PaymentValidator paymentValidator;

    public CheckoutCoordinator(ShippingCalculator shippingCalculator, PaymentValidator paymentValidator) {
        this.shippingCalculator = shippingCalculator;
        this.paymentValidator = paymentValidator;
    }

    public CheckoutSummary onAddressChanged(Checkout checkout, Address address) {
        BigDecimal shippingCost = shippingCalculator.calculate(address);
        return checkout.withAddress(address, shippingCost);
    }

    public CheckoutSummary onPaymentChanged(Checkout checkout, Payment payment) {
        paymentValidator.validate(payment);
        return checkout.withPayment(payment);
    }
}

// ❌ Wrong — the address handler holds references to the payment handler and the summary builder and calls them directly
public class AddressHandler { private PaymentHandler paymentHandler; private SummaryBuilder summaryBuilder; }
```

## Related Patterns

- Facade (unidirectional vs. multidirectional)
- Observer (colleagues can notify the mediator through it)

## Why

Patterns buy flexibility with indirection. Use Mediator when the flexibility it provides is actually needed today — not "just in case".
