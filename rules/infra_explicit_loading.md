---
title: Explicit Eager Loading
impact: HIGH
impactDescription: Prevents N+1 queries and keeps data access predictable for Inertia pages and APIs.
tags: infrastructure, eloquent, performance, eager-loading, n-plus-one
category: infrastructure
---

# Explicit Eager Loading

**Impact: HIGH**

Do not rely on accidental lazy loading. Always load required relationships explicitly with `with()` or `load()`.

## Pragmatic Guardrail

- Use eager loading by default for list/detail endpoints.
- For very simple single-record reads, load only needed relations.
- Optimize heavy queries with `select()`, scopes, or joins when needed.

## Incorrect

```php
$posts = Post::all();

foreach ($posts as $post) {
    echo $post->author->name;
}
```

## Correct

```php
$posts = Post::with('author')->get();

foreach ($posts as $post) {
    echo $post->author->name;
}
```

## AI Agent Guidance

1. Inspect response props/resources and identify required relations.
2. Add explicit `with()` in repository/controller query.
3. Validate query count in tests or debug tools when possible.
4. Avoid accessing unloaded relations in loops/components.

## Related Rules

- hex_infrastructure_boundary
- perf_prevent_lazy_loading
- inertia_page_components

## Benefits

- Lower query count and faster endpoints.
- More predictable performance in production.
- Safer refactors for Inertia and API responses.
