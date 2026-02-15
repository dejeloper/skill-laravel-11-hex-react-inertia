---
title: Eloquent in Domain Layer
impact: CRITICAL
impactDescription: Prevents tight coupling between domain logic and database implementation.
tags: [anti-patterns, domain, eloquent, coupling, hexagonal-architecture]
category: anti-patterns
---

# Eloquent in Domain Layer

**Impact: CRITICAL**

Avoid coupling domain entities to Eloquent models and database concerns.

## Pragmatic Guardrail

- Domain entities should be framework-independent POPOs.
- Use repositories/interfaces to abstract data access.
- Acceptable for simple CRUD operations in small applications.
- Extract to pure domain entities when business logic grows.
- Use Eloquent only in infrastructure layer.

## Incorrect

```php
// ❌ Domain logic coupled to Eloquent
class Order extends Model
{
    public function calculateTotal(): float
    {
        // ❌ Business logic in Eloquent model
        return $this->items->sum(function ($item) {
            return $item->price * $item->quantity;
        });
    }

    public function canBeCancelled(): bool
    {
        // ❌ Business rules mixed with persistence
        return $this->status !== 'shipped' &&
               $this->created_at->diffInHours(now()) < 24;
    }

    public function cancel()
    {
        // ❌ Side effects in domain model
        if (!$this->canBeCancelled()) {
            throw new DomainException('Cannot cancel order');
        }

        $this->status = 'cancelled';
        $this->save(); // ❌ Persistence in domain
    }
}
```

## Correct

```php
// ✅ Pure domain entity
readonly class Order
{
    public function __construct(
        public OrderId $id,
        public CustomerId $customerId,
        public OrderStatus $status,
        public OrderItems $items,
        public DateTimeImmutable $createdAt
    ) {}

    public function calculateTotal(): Money
    {
        return $this->items->calculateTotal();
    }

    public function canBeCancelled(): bool
    {
        return $this->status->canTransitionTo(OrderStatus::cancelled()) &&
               $this->createdAt->diff(new DateTimeImmutable()) < 24 * 3600;
    }

    public function cancel(): self
    {
        if (!$this->canBeCancelled()) {
            throw new CannotCancelOrderException($this->id);
        }

        return new self(
            $this->id,
            $this->customerId,
            OrderStatus::cancelled(),
            $this->items,
            $this->createdAt
        );
    }
}

// ✅ Eloquent model in infrastructure
class OrderModel extends Model
{
    protected $table = 'orders';

    public function toDomain(): Order
    {
        return new Order(
            OrderId::fromString($this->id),
            CustomerId::fromString($this->customer_id),
            OrderStatus::fromString($this->status),
            $this->items()->get()->map->toDomain(), // Convert to domain
            new DateTimeImmutable($this->created_at)
        );
    }

    public static function fromDomain(Order $order): self
    {
        return new self([
            'id' => $order->id->toString(),
            'customer_id' => $order->customerId->toString(),
            'status' => $order->status->toString(),
            'created_at' => $order->createdAt->format('Y-m-d H:i:s'),
        ]);
    }
}
```

## AI Agent Guidance

1. Identify business logic in Eloquent models.
2. Check for save()/update() calls in domain methods.
3. Look for database queries in business logic.
4. Extract pure domain entities with value objects.
5. Use repositories to abstract data access.

## Related Rules

- domain_entities
- domain_value_objects
- hex_domain_framework_independence

## Benefits

- Framework-independent domain logic.
- Easier testing without database.
- Clear separation of concerns.
- Better maintainability and evolution.
