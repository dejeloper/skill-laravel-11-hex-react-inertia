---
title: Domain Entities
impact: CRITICAL
impactDescription: Encapsulates business identity and rules in framework-independent entities.
tags: [domain, entities, business-rules, identity, hexagonal]
category: domain
---

# Domain Entities

**Impact: CRITICAL**

Domain entities represent business concepts with identity and encapsulated behavior. They enforce business rules and maintain state independently of persistence or framework concerns.

## Pragmatic Guardrail

- Create entities when business rules or identity matter (e.g., Post, User, Invoice).
- Skip entities for simple data bags with no behavior — use Eloquent models directly.
- Keep entities focused on one business concept; split if responsibilities grow.

## Incorrect

```php
// Eloquent model with business logic mixed in
class Post extends Model
{
    public function publish(): void
    {
        if ($this->status !== 'draft') {
            throw new \Exception('Cannot publish non-draft post');
        }

        $this->status = 'published';
        $this->published_at = now();
        $this->save();
    }
}
```

## Correct

```php
// Domain entity
final class Post
{
    private ?\DateTimeImmutable $publishedAt = null;

    public function __construct(
        private readonly int $id,
        private string $title,
        private string $content,
        private PostStatus $status,
    ) {}

    public function publish(): void
    {
        if (!$this->status->canTransitionTo(PublishedStatus::class)) {
            throw new CannotPublishException('Post cannot be published');
        }

        $this->publishedAt = new \DateTimeImmutable();
        $this->status = new PublishedStatus();
    }

    public function isPublished(): bool
    {
        return $this->publishedAt !== null;
    }
}
```

## AI Agent Guidance

1. Identify business concepts with identity and rules (not just data).
2. Create entity class in `app/Domain/{Feature}/Entities/`.
3. Encapsulate state changes and validations inside methods.
4. Use value objects for complex properties (email, money, status).
5. Keep entities immutable where possible; use readonly properties.

## Related Rules

- hex_domain_framework_independence
- domain_value_objects
- hex_usecase_boundary

## Benefits

- Business rules centralized and testable without database.
- Framework-independent core logic.
- Clear separation of concerns between domain and infrastructure.
