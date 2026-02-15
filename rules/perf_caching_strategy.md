---
title: Caching Strategy
impact: LOW
impactDescription: Defines caching patterns for performance optimization in hexagonal architecture.
tags: [performance, caching, cache-tags, invalidation, hexagonal]
category: performance
---

# Caching Strategy

**Impact: LOW**

Implement caching at the Application layer with proper invalidation strategies.

## Pragmatic Guardrail

- Cache expensive queries, not simple lookups.
- Use cache tags for related data.
- Invalidate from UseCases, not models.

## Incorrect

```php
// ❌ Cache in model observers
class Post extends Model
{
    protected static function booted(): void
    {
        static::saved(function ($post) {
            Cache::forget("post:{$post->id}"); // ❌ Scattered invalidation
        });
    }
}
```

## Correct

```php
// ✅ Cache in repository with tags
class EloquentPostRepository implements PostRepositoryInterface
{
    public function findById(int $id): ?Post
    {
        return Cache::tags(['posts'])->remember(
            "post:{$id}",
            3600,
            fn () => $this->findWithoutCache($id)
        );
    }

    public function save(Post $post): Post
    {
        $saved = $this->saveWithoutCache($post);
        Cache::tags(['posts'])->flush(); // Clear all post caches
        return $saved;
    }
}

// In UseCase
class PublishPostUseCase
{
    public function execute(int $postId): void
    {
        $post = $this->posts->findById($postId);
        $post->publish();
        $this->posts->save($post); // Cache cleared here
        $this->events->dispatch(new PostPublished($post));
    }
}
```

## AI Agent Guidance

1. Cache in repository implementations
2. Use Cache::tags() for related data
3. Clear cache in save/update methods
4. Monitor cache hit rates

## Related Rules

- perf_select_columns
- app_explicit_side_effects
- hex_usecase_boundary

## Benefits

- Improved response times
- Reduced database load
- Consistent cache invalidation
- Easy to disable for debugging
