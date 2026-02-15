---
title: Domain Framework Independence
impact: CRITICAL
impactDescription: Keeps business rules isolated from Laravel so domain logic remains stable, testable, and portable as the application evolves.
tags: architecture, domain, boundaries, hexagonal
category: hexagonal
---

# Domain Framework Independence

**Impact: CRITICAL**

The Domain layer represents business concepts and rules. It must remain independent from Laravel, Eloquent, HTTP, and infrastructure concerns.

This is a guardrail, not a purity contest: only move code into Domain when it contains real business behavior.

---

## Pragmatic Guardrail

Inside `app/Domain/**`:

### ❌ Never depend on

- `Illuminate\*` namespaces
- Eloquent models or query builders
- Laravel facades (`DB`, `Auth`, `Cache`, etc.)
- HTTP concepts (`Request`, controllers, middleware)
- framework helpers (`auth()`, `request()`, `now()`, `route()`)

Domain code must run with plain PHP only.

---

## What SHOULD live in Domain

- Entities with business behavior
- Value Objects enforcing business invariants
- Domain exceptions
- Domain events (business facts)
- Pure domain services (if needed)

If a class mostly coordinates persistence or framework behavior, it does **not** belong in Domain.

---

## Pragmatic Exceptions (Allowed)

This rule should NOT force unnecessary architecture.

It is acceptable to skip Domain abstractions when:

- The feature is simple CRUD with no meaningful business rules.
- The model is primarily data storage.
- Creating a domain layer would add indirection without value.

In those cases, keep logic in Infrastructure (Eloquent + UseCase).

---

## Why It Matters

- Prevents framework leakage into business rules.
- Makes core logic testable without Laravel bootstrapping.
- Reduces accidental coupling and future refactor cost.
- Helps AI agents maintain clean boundaries automatically.

---

## Incorrect

```php
namespace App\Domain\Posts;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Str;

class Post extends Model
{
    public function publish(): void
    {
        $this->slug = Str::slug($this->title);
        $this->save();
    }
}
```

Problems:

- Domain depends on Eloquent.
- Persistence mixed with behavior.
- Framework helper used in core logic.

---

## Correct (Domain Entity)

```php
namespace App\Domain\Posts\Entities;

final class Post
{
    private ?\DateTimeImmutable $publishedAt = null;

    public function publish(): void
    {
        if ($this->publishedAt !== null) {
            throw new \DomainException('Post already published.');
        }

        $this->publishedAt = new \DateTimeImmutable();
    }

    public function isPublished(): bool
    {
        return $this->publishedAt !== null;
    }
}
```

Persistence and mapping are handled by Infrastructure.

---

## Correct (Pragmatic Case — No Domain Layer Needed)

```php
// Infrastructure layer (acceptable for simple CRUD)
class Post extends Model
{
    protected $fillable = ['title', 'body'];
}
```

If no real business rules exist, introducing a Domain entity adds unnecessary complexity.

---

## AI Agent Guidance

When generating or refactoring code:

1. Ask first: “Is there real business behavior here?”
2. If YES → create/extend a Domain entity.
3. If NO → keep logic in Infrastructure/Eloquent.
4. Never import Laravel classes into Domain.

Avoid creating domain objects just to mirror database tables.

---

## Related Rules

- hex_controller_adapter_only
- hex_usecase_boundary
- hex_infrastructure_boundary
