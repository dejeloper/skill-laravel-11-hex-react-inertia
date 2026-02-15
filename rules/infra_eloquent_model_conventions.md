---
title: Eloquent Model Conventions
impact: MEDIUM
impactDescription: Defines conventions for Eloquent models within the hexagonal architecture.
tags: [infrastructure, eloquent, models, hexagonal, conventions]
category: infrastructure
---

# Eloquent Model Conventions

**Impact: MEDIUM**

Establish conventions for Eloquent models used as adapters in the Infrastructure layer.

## Pragmatic Guardrail

- Models live only in Infrastructure.
- Use for persistence, not business logic.
- Casts for Value Objects, relationships for aggregates.

## Incorrect

```php
// ❌ Model with business logic
class Post extends Model
{
    protected $fillable = ['title', 'content'];

    public function publish(): void // ❌ Business logic in model
    {
        $this->status = 'published';
        $this->save();
    }
}
```

## Correct

```php
// ✅ Pure persistence model
class PostModel extends Model
{
    protected $table = 'posts';
    protected $fillable = ['title', 'content', 'status', 'user_id'];
    protected $casts = [
        'status' => PostStatusCast::class, // Value Object cast
        'published_at' => 'datetime',
    ];

    public function user()
    {
        return $this->belongsTo(UserModel::class);
    }
}

// Repository handles mapping
class EloquentPostRepository implements PostRepositoryInterface
{
    public function save(Post $post): Post
    {
        $data = [
            'title' => $post->title->value,
            'content' => $post->content,
            'status' => $post->status->value,
        ];

        $model = PostModel::updateOrCreate(['id' => $post->id], $data);
        return Post::fromModel($model);
    }
}
```

## AI Agent Guidance

1. Place models in `app/Infrastructure/Persistence/Eloquent/Models/`
2. Name: `{Entity}Model`
3. Use casts for Value Objects
4. Keep business logic out, only persistence

## Related Rules

- hex_infrastructure_boundary
- domain_value_objects
- anti_eloquent_in_domain

## Benefits

- Clear separation of concerns
- Reusable persistence logic
- Easy testing with repositories
- Framework-specific optimizations
