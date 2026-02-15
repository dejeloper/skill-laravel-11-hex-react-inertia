---
title: Domain Events
impact: HIGH
impactDescription: Captures business facts as immutable events dispatched from UseCases.
tags: [domain, events, decoupling, side-effects, hexagonal]
category: domain
---

# Domain Events

**Impact: HIGH**

Domain events represent business facts that occurred. They decouple side effects from core business logic and enable event-driven architectures.

## Pragmatic Guardrail

- Use for significant business changes (PostPublished, UserRegistered, OrderShipped).
- Keep events as simple data containers (POPOs) without behavior.
- Dispatch from UseCases after successful business operations.

## Incorrect

```php
// Side effects mixed in UseCase
final class PublishPostUseCase
{
    public function execute(int $postId): void
    {
        $post = $this->posts->findById($postId);
        $post->publish();
        $this->posts->save($post);

        // ❌ Side effect directly in business logic
        Mail::to($post->author)->send(new PostPublishedMail($post));
        $this->cache->forget("post:{$postId}");
    }
}
```

## Correct

```php
// Domain event as POPO
readonly class PostPublished
{
    public function __construct(
        public readonly int $postId,
        public readonly int $authorId,
        public readonly \DateTimeImmutable $publishedAt,
    ) {}
}

// UseCase dispatches event
final class PublishPostUseCase
{
    public function __construct(
        private PostRepositoryInterface $posts,
        private EventDispatcherInterface $events,
    ) {}

    public function execute(int $postId): void
    {
        $post = $this->posts->findById($postId);
        $post->publish();
        $this->posts->save($post);

        $this->events->dispatch(new PostPublished(
            $postId,
            $post->authorId,
            $post->publishedAt,
        ));
    }
}

// Listener handles side effects
class SendPostPublishedNotification
{
    public function handle(PostPublished $event): void
    {
        $post = $this->posts->findById($event->postId);
        Mail::to($post->author)->send(new PostPublishedMail($post));
    }
}
```

## AI Agent Guidance

1. Identify business events worth reacting to (state changes, milestones).
2. Create readonly event class in `app/Domain/{Feature}/Events/`.
3. Include all relevant data in constructor (avoid lazy loading).
4. Dispatch from UseCase after successful operation.
5. Create listeners for side effects (email, cache invalidation, integrations).

## Related Rules

- app_explicit_side_effects
- hex_usecase_boundary
- hex_domain_framework_independence

## Benefits

- Business logic stays pure and testable.
- Side effects are explicit and decoupled.
- Event sourcing and audit trails become possible.
