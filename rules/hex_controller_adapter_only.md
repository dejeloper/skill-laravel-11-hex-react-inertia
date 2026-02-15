---
title: Controller Adapter Responsibility
impact: CRITICAL
impactDescription: Keeps HTTP concerns separate from application logic, preventing fat controllers while preserving Laravel productivity.
tags: [controllers, architecture, adapters, inertia]
category: hexagonal
---

# Controller Adapter Responsibility

**Impact: CRITICAL**

Controllers act as HTTP adapters. Their main job is to translate web requests into application actions and return responses.

This rule is intentionally pragmatic: Laravel controllers may contain light orchestration, but business decisions should live elsewhere when complexity grows.

---

## Pragmatic Guardrail

Controllers SHOULD NOT:

- Contain business rules or domain decisions.
- Execute multi-step workflows involving several models.
- Handle transactions directly (unless trivial).
- Trigger complex side effects.

Controllers SHOULD:

1. Receive input.
2. Delegate validation to FormRequest.
3. Call an Application Action / UseCase when business logic exists.
4. Return an HTTP, Inertia, or API response.

---

## Guidance (Preferred Approach)

A good controller action typically looks like:

```
Request → FormRequest → Action/UseCase → Response
```

Keep methods predictable and easy to scan.

Light orchestration is acceptable:

- mapping request data
- selecting view props
- choosing redirects

---

## Pragmatic Exceptions (Allowed)

Controllers MAY contain direct Eloquent usage when:

- The feature is simple CRUD.
- Logic is mostly presentation or filtering.
- No meaningful business behavior exists yet.

Example: index pages, simple filters, dashboards.

If conditionals, workflows, or side effects grow, extract a UseCase.

---

## Why It Matters

- Prevents controllers from becoming maintenance hotspots.
- Keeps business logic reusable outside HTTP.
- Makes feature tests simpler and clearer.
- Gives AI agents a predictable entrypoint structure.
- Preserves Laravel velocity without enforcing unnecessary abstraction.

---

## Incorrect

```php
class PostController extends Controller
{
    public function store(Request $request)
    {
        $data = $request->validate([...]);

        $post = Post::create($data);

        if (strlen($post->body) > 500) {
            $post->status = 'featured';
            $post->save();

            Notification::send($post->author, new FeaturedPostNotification($post));
        }

        return redirect()->route('posts.show', $post);
    }
}
```

Problems:

- Business rules in controller.
- Side effects mixed with HTTP flow.
- Controller responsible for workflow decisions.

---

## Correct (Application Action)

```php
class PostController extends Controller
{
    public function store(
        StorePostRequest $request,
        CreatePostAction $action
    ) {
        $post = $action->execute($request->validated());

        return to_route('posts.show', $post);
    }
}
```

The controller adapts HTTP input and delegates behavior.

---

## Correct (Pragmatic CRUD Example)

```php
class PostController extends Controller
{
    public function index()
    {
        $posts = Post::latest()->paginate(15);

        return Inertia::render('Posts/Index', [
            'posts' => $posts,
        ]);
    }
}
```

This is acceptable because no business logic exists.

---

## AI Agent Guidance

When generating controllers:

1. Start simple.
2. Use direct Eloquent for simple reads.
3. Extract an Action/UseCase when:
    - multiple decisions appear,
    - multiple models are coordinated,
    - side effects are triggered,
    - method grows beyond ~30 lines.

Do not create actions blindly.

---

## Related Rules

- hex_domain_framework_independence
- hex_usecase_boundary
- app_validation_at_boundary
