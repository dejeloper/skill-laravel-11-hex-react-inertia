---
title: Queue Jobs Conventions
impact: LOW
impactDescription: Defines conventions for background jobs and queue processing in UseCases.
tags: [performance, queues, jobs, background-processing, usecases]
category: performance
---

# Queue Jobs Conventions

**Impact: LOW**

Handle asynchronous operations through Jobs dispatched from UseCases.

## Pragmatic Guardrail

- Dispatch jobs from UseCases, not controllers.
- Use Jobs for side effects, not core business logic.
- Handle failures with proper retry/backoff.

## Incorrect

```php
// ❌ Job dispatch in controller
class PostController extends Controller
{
    public function publish(Request $request, Post $post)
    {
        $post->publish();
        $post->save();

        SendNotification::dispatch($post); // ❌ In controller
    }
}
```

## Correct

```php
// ✅ Job dispatch in UseCase
class PublishPostUseCase
{
    public function execute(int $postId): void
    {
        $post = $this->posts->findById($postId);
        $post->publish();
        $this->posts->save($post);

        // Dispatch job for side effect
        SendPostPublishedNotification::dispatch($post->id);
    }
}

// Job class
class SendPostPublishedNotification implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function __construct(public int $postId) {}

    public function handle(): void
    {
        $post = $this->posts->findById($this->postId);
        // Send notification...
    }

    public function failed(Throwable $exception): void
    {
        Log::error('Failed to send notification', [
            'post_id' => $this->postId,
            'error' => $exception->getMessage()
        ]);
    }
}
```

## AI Agent Guidance

1. Create Jobs in `app/Jobs/`
2. Dispatch from UseCases after core logic
3. Implement proper error handling
4. Use appropriate queue connections

## Related Rules

- app_explicit_side_effects
- app_error_handling
- hex_usecase_boundary

## Benefits

- Non-blocking operations
- Better user experience
- Reliable background processing
- Clear separation of concerns
