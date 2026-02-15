---
title: UseCase Boundary
impact: HIGH
impactDescription: Keeps application workflows explicit without introducing unnecessary abstraction for trivial CRUD.
tags: usecase, application, boundary, workflow, pragmatic
category: hexagonal
---

# UseCase Boundary

**Impact: HIGH**

UseCases orchestrate meaningful business workflows: coordinating repositories, entities, transactions, and side effects.

## Pragmatic Guardrail

- Use a UseCase when business decisions or multi-step workflows exist.
- Skip UseCases for trivial CRUD reads/writes with no real business behavior.
- Keep one intent per UseCase (`PublishPostUseCase`, `ApproveInvoiceUseCase`).

## Incorrect

```php
// Controller with embedded workflow
public function publish(Post $post)
{
    if (! auth()->user()->can('publish', $post)) {
        abort(403);
    }

    $post->status = 'published';
    $post->published_at = now();
    $post->save();

    Mail::to($post->author)->send(new PostPublishedMail($post));

    return to_route('posts.show', $post);
}
```

## Correct

```php
final readonly class PublishPostUseCase
{
    public function __construct(private PostRepositoryInterface $posts) {}

    public function execute(int $postId): void
    {
        $post = $this->posts->findById($postId);
        $post->publish();
        $this->posts->save($post);

        event(new PostPublished($post));
    }
}
```

```php
// Trivial CRUD without UseCase (acceptable)
public function show(Post $post)
{
    return Inertia::render('Posts/Show', ['post' => $post]);
}
```

## AI Agent Guidance

1. Decide first if behavior is trivial CRUD or real business workflow.
2. Create a UseCase for multi-step orchestration and domain decisions.
3. Keep controllers as adapters and call one UseCase per action.
4. Prefer explicit command DTOs when input shape is non-trivial.

## Related Rules

- hex_controller_adapter_only
- hex_domain_framework_independence
- app_explicit_side_effects

## Benefits

- Reusable business logic outside HTTP layer.
- Smaller, testable controller actions.
- Better boundaries between Application and Infrastructure.
