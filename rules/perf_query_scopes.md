---
title: Query Scopes
impact: MEDIUM
impactDescription: Creates reusable query logic to reduce duplication and improve maintainability.
tags: performance, query-scopes, dry, reusability, eloquent
category: performance
---

# Query Scopes

**Impact: MEDIUM**

Implement query scopes for reusable query logic and better code organization.

## Pragmatic Guardrail

- Use local scopes for common query patterns.
- Use global scopes sparingly for cross-cutting concerns.
- Name scopes with descriptive verbs (active, published, recent).
- Chain scopes for complex queries.
- Use dynamic scopes when parameters are needed.

## Incorrect

```php
// ❌ Duplicated query logic
class PostController extends Controller
{
    public function published()
    {
        return Post::where('status', 'published')
                   ->where('published_at', '<=', now())
                   ->get();
    }

    public function recent()
    {
        return Post::where('status', 'published')
                   ->where('published_at', '<=', now())
                   ->where('created_at', '>=', now()->subDays(7))
                   ->get();
    }
}
```

## Correct

```php
// ✅ Local scopes for reusability
class Post extends Model
{
    public function scopePublished($query)
    {
        return $query->where('status', 'published')
                    ->where('published_at', '<=', now());
    }

    public function scopeRecent($query, $days = 7)
    {
        return $query->where('created_at', '>=', now()->subDays($days));
    }
}

// Usage in controllers
class PostController extends Controller
{
    public function published()
    {
        return Post::published()->get();
    }

    public function recent()
    {
        return Post::published()->recent()->get();
    }
}

// ✅ Global scope for cross-cutting concerns
class ActiveScope implements Scope
{
    public function apply(Builder $builder, Model $model)
    {
        $builder->where('active', true);
    }
}

class User extends Model
{
    protected static function booted()
    {
        static::addGlobalScope(new ActiveScope);
    }
}
```

## AI Agent Guidance

1. Identify repeated query patterns.
2. Create local scopes for model-specific logic.
3. Use global scopes only for universal filters.
4. Chain scopes for complex queries.
5. Test scope combinations.

## Related Rules

- perf_select_columns
- domain_entities
- infra_explicit_loading

## Benefits

- Reduces code duplication.
- Improves query maintainability.
- Enables query composition.
- Better separation of concerns.
