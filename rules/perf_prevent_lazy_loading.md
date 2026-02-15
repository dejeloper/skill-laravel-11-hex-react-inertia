---
title: Prevent Lazy Loading
impact: HIGH
impactDescription: Eliminates N+1 query problems and improves application performance.
tags: performance, n+1, lazy-loading, eager-loading, relationships
category: performance
---

# Prevent Lazy Loading

**Impact: HIGH**

Prevent N+1 query problems by using eager loading and explicit relationship loading.

## Pragmatic Guardrail

- Use with() for eager loading in controllers.
- Use load() for conditional loading in UseCases.
- Disable lazy loading in production with Model::preventLazyLoading().
- Use loadMissing() to avoid duplicate loading.
- Monitor queries with Laravel Debugbar.

## Incorrect

```php
// ❌ N+1 queries in loop
class PostController extends Controller
{
    public function index()
    {
        $posts = Post::all();

        return Inertia::render('Posts/Index', [
            'posts' => $posts->map(function ($post) {
                return [
                    'id' => $post->id,
                    'title' => $post->title,
                    'author' => $post->user->name, // ❌ Lazy loading
                    'comments_count' => $post->comments->count(), // ❌ Lazy loading
                ];
            })
        ]);
    }
}
```

## Correct

```php
// ✅ Eager loading prevents N+1
class PostController extends Controller
{
    public function index()
    {
        $posts = Post::with('user', 'comments')->get();

        return Inertia::render('Posts/Index', [
            'posts' => $posts->map(function ($post) {
                return [
                    'id' => $post->id,
                    'title' => $post->title,
                    'author' => $post->user->name,
                    'comments_count' => $post->comments->count(),
                ];
            })
        ]);
    }
}

// ✅ Conditional loading in UseCases
class PublishPostUseCase
{
    public function execute(Post $post)
    {
        $post->loadMissing('user', 'comments');

        // Process post...
    }
}

// ✅ Prevent lazy loading in production
class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        if (app()->environment('production')) {
            Model::preventLazyLoading();
        }
    }
}
```

## AI Agent Guidance

1. Use with() in controllers for known relationships.
2. Use load() in UseCases for conditional loading.
3. Enable preventLazyLoading() in production.
4. Monitor N+1 queries with Debugbar.
5. Use loadMissing() to avoid duplicates.

## Related Rules

- perf_select_columns
- perf_chunking
- infra_explicit_loading

## Benefits

- Eliminates N+1 query problems.
- Improves response times significantly.
- Reduces database load.
- Better performance monitoring.
