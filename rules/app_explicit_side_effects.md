---
title: Explicit Side Effects
impact: HIGH
impactDescription: Makes side effects visible, testable, and predictable by avoiding hidden model magic.
tags: [application, events, jobs, side-effects, listeners]
category: application
---

# Explicit Side Effects

**Impact: HIGH**

Side effects (emails, notifications, logs, external sync) must be explicit from UseCases or application services, typically through events/listeners or queued jobs.

## Pragmatic Guardrail

- Avoid Eloquent model event hooks for business side effects.
- For trivial CRUD with no side effects, keep it simple.
- As soon as side effects appear, make them explicit and testable.

## Incorrect

```php
class Post extends Model
{
    protected static function booted()
    {
        static::created(function ($post) {
            Mail::to($post->author)->send(new PostCreated($post));
        });
    }
}
```

## Correct

```php
// UseCase
$post = $this->posts->save($post);
event(new PostCreated($post));

// Listener
class SendPostCreatedEmail
{
    public function handle(PostCreated $event): void
    {
        Mail::to($event->post->author)->send(new PostCreatedMail($event->post));
    }
}
```

## AI Agent Guidance

1. Keep side effects out of Eloquent model lifecycle callbacks.
2. Dispatch explicit events from UseCases after business decisions.
3. Handle integrations in listeners/jobs and queue when appropriate.
4. Test event dispatch and listener behavior independently.

## Related Rules

- ai_thin_entrypoints
- hex_usecase_boundary
- app_validation_at_boundary

## Benefits

- Better traceability and debuggability.
- Easier unit and feature testing.
- Lower risk of accidental side effects.
