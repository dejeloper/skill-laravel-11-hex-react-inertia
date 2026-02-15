---
title: Selective Column Loading
impact: MEDIUM
impactDescription: Reduces memory usage and improves performance by loading only needed columns.
tags: performance, select, columns, memory, optimization
category: performance
---

# Selective Column Loading

**Impact: MEDIUM**

Use select() to load only the columns you need, especially for Inertia props and large datasets.

## Pragmatic Guardrail

- Select specific columns for list views and API responses.
- Keep all columns for detail views unless memory is critical.
- Balance between performance and code complexity.
- Use when transferring data to frontend.

## Incorrect

```php
// ❌ Loading all columns unnecessarily
class PostController extends Controller
{
    public function index()
    {
        $posts = Post::with('author')->get();

        return Inertia::render('Posts/Index', [
            'posts' => $posts // Loads ALL post columns + author data
        ]);
    }
}
```

## Correct

```php
// ✅ Selective column loading
class PostController extends Controller
{
    public function index()
    {
        $posts = Post::select('id', 'title', 'slug', 'published_at')
            ->with(['author' => function ($query) {
                $query->select('id', 'name');
            }])
            ->get();

        return Inertia::render('Posts/Index', [
            'posts' => $posts
        ]);
    }
}
```

## AI Agent Guidance

1. Identify what data is actually used in the view/component.
2. Use select() for list/index endpoints.
3. Include foreign keys for relationships.
4. Test that selected columns are sufficient for the use case.

## Related Rules

- perf_pagination
- inertia_lazy_props
- infra_explicit_loading

## Benefits

- Reduced memory usage and faster queries.
- Smaller JSON payloads to frontend.
- Better performance for large datasets.
- Clear contract of what data is available.
