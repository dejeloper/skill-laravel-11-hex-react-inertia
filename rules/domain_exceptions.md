---
title: Domain Exceptions
impact: HIGH
impactDescription: Defines custom exceptions for domain business rules and error conditions.
tags: [domain, exceptions, business-rules, error-handling]
category: domain
---

# Domain Exceptions

**Impact: HIGH**

Create custom exceptions in the Domain layer to represent business rule violations and error conditions.

## Pragmatic Guardrail

- Use for business logic errors, not technical failures.
- Extend `\DomainException` for consistency.
- Include context in exception messages.

## Incorrect

```php
// ❌ Using built-in exceptions
class Post
{
    public function publish(): void
    {
        if ($this->status !== 'draft') {
            throw new \InvalidArgumentException('Post must be draft to publish'); // ❌ Not domain-specific
        }
        // ...
    }
}
```

## Correct

```php
// ✅ Custom domain exceptions
class PostCannotBePublishedException extends \DomainException
{
    public function __construct(string $currentStatus)
    {
        parent::__construct("Cannot publish post with status: $currentStatus. Must be draft.");
    }
}

class PostAlreadyPublishedException extends \DomainException
{
    public function __construct(int $postId)
    {
        parent::__construct("Post $postId is already published.");
    }
}

class Post
{
    public function publish(): void
    {
        if ($this->status->value !== 'draft') {
            throw new PostCannotBePublishedException($this->status->value);
        }
        // ...
    }
}
```

## AI Agent Guidance

1. Place exceptions in `app/Domain/{Feature}/Exceptions/`
2. Name clearly: `{Entity}{Action}Exception`
3. Include relevant context in constructor
4. Use in entity methods and UseCases

## Related Rules

- domain_entities
- app_error_handling
- hex_domain_framework_independence

## Benefits

- Clear business error communication
- Type-safe error handling
- Easier debugging and testing
- Framework-independent error modeling
