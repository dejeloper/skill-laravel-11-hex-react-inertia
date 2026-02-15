---
title: Error Handling Strategy
impact: HIGH
impactDescription: Ensures consistent error handling across layers with proper HTTP responses and Inertia integration.
tags: [application, error-handling, exceptions, http-responses, inertia]
category: application
---

# Error Handling Strategy

**Impact: HIGH**

Define how to handle domain exceptions and map them to appropriate HTTP responses and Inertia error displays.

## Pragmatic Guardrail

- Use custom domain exceptions for business rule violations.
- Map exceptions to HTTP status codes in Exception Handler.
- Display user-friendly messages in Inertia, log technical details.

## Incorrect

```php
// ❌ Generic exceptions in UseCase
class PublishPostUseCase
{
    public function execute(int $postId): void
    {
        $post = $this->posts->findById($postId);
        if (!$post->canBePublished()) {
            throw new \Exception('Post cannot be published'); // ❌ Generic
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
    public function __construct(string $reason)
    {
        parent::__construct("Post cannot be published: $reason");
    }
}

class PublishPostUseCase
{
    public function execute(int $postId): void
    {
        $post = $this->posts->findById($postId);
        if (!$post->canBePublished()) {
            throw new PostCannotBePublishedException('Draft status required');
        }
        // ...
    }
}

// In App/Exceptions/Handler.php
public function render($request, Throwable $exception)
{
    if ($exception instanceof PostCannotBePublishedException) {
        if ($request->inertia()) {
            return Inertia::render('Errors/Generic', [
                'message' => 'Unable to publish post. Please check requirements.'
            ])->toResponse($request)->setStatusCode(422);
        }
        return response()->json(['error' => $exception->getMessage()], 422);
    }
    return parent::render($request, $exception);
}
```

## AI Agent Guidance

1. Create custom exceptions in `app/Domain/{Feature}/Exceptions/`
2. Extend `\DomainException` for business errors
3. Map exceptions in `App/Exceptions/Handler.php`
4. Use Inertia error pages for SPA-like experience

## Related Rules

- domain_exceptions
- inertia_error_pages
- hex_usecase_boundary

## Benefits

- Clear error communication
- Proper HTTP status codes
- User-friendly error messages
- Centralized error handling
