---
title: AI Thin Entrypoints
impact: HIGH
impactDescription: Keeps controllers, jobs, and commands focused on orchestration for predictable and testable flows.
tags: [ai, architecture, controllers, jobs, commands]
category: ai
---

# AI Thin Entrypoints

**Impact: HIGH**

Entrypoints (controllers, jobs, and commands) should coordinate input/output only. Business decisions and heavy side effects must live in UseCases, domain services, listeners, or dedicated jobs.

## Pragmatic Guardrail

- Keep simple mapping and response composition in entrypoints.
- Extract logic when conditionals, workflows, or side effects appear.
- Do not move trivial CRUD reads into a UseCase by default.

## Why It Matters

- Ensures AI agents can predict application flow easily.
- Reduces hidden side effects in models or controllers.
- Keeps entrypoints consistent and testable.
- Prevents accidental coupling between layers.

## Incorrect

```php
class PostController extends Controller
{
    public function store(Request $request)
    {
        // ❌ Domain logic here
        $slug = Str::slug($request->title);
        $post = Post::create([...$request->all(), 'slug' => $slug]);
        $post->notifySubscribers(); // side-effect in controller
        return redirect()->route('posts.index');
    }
}
```

## Correct

```php
class PostController extends Controller
{
    public function store(StorePostRequest $request, CreatePostUseCase $useCase)
    {
        // ✅ Only orchestrates input and output
        $post = $useCase->execute($request->validated());
        return redirect()->route('posts.index');
    }
}
```

UseCases encapsulate domain logic; jobs/listeners handle side effects.

## AI Agent Guidance

1. Start with thin entrypoints and explicit dependencies.
2. Keep only request mapping, validation handoff, and response formatting.
3. Extract to UseCase when multiple decisions or model coordination appears.
4. Move emails/notifications/integrations to listeners or queued jobs.

## Related Rules

- hex_controller_adapter_only
- app_validation_at_boundary
- app_explicit_side_effects

## Benefits

- Clear, predictable flow for humans and AI.
- Easier automated testing.
- Simplifies AI-assisted code generation.
- Minimizes hidden complexity in entrypoints.
