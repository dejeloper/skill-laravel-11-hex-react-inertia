---
title: Repository Interface Conventions
impact: HIGH
impactDescription: Defines conventions for repository interfaces (ports) in the Domain layer.
tags: [domain, repository, interfaces, ports, hexagonal]
category: domain
---

# Repository Interface Conventions

**Impact: HIGH**

Establish conventions for repository interfaces that act as ports between Domain and Infrastructure layers.

## Pragmatic Guardrail

- Define interfaces in Domain, implementations in Infrastructure.
- Use domain objects, not Eloquent models.
- Include only essential query methods.

## Incorrect

```php
// ❌ Interface in Infrastructure
interface PostRepositoryInterface
{
    public function find(int $id): ?Post; // ❌ Wrong layer
    public function save(Post $post): void;
    public function getAllPublished(): Collection; // ❌ Too specific
}
```

## Correct

```php
// ✅ Interface in Domain
interface PostRepositoryInterface
{
    public function save(Post $post): Post;
    public function findById(int $id): ?Post;
    public function findPublishedByAuthor(int $authorId): Collection;
    public function existsWithTitle(string $title): bool;
}

// ✅ Implementation in Infrastructure
final class EloquentPostRepository implements PostRepositoryInterface
{
    public function save(Post $post): Post
    {
        $model = PostModel::updateOrCreate(
            ['id' => $post->id],
            $post->toArray()
        );
        return Post::fromModel($model);
    }

    public function findById(int $id): ?Post
    {
        $model = PostModel::find($id);
        return $model ? Post::fromModel($model) : null;
    }

    // ... other methods
}
```

## AI Agent Guidance

1. Place interfaces in `app/Domain/{Feature}/Repositories/`
2. Name: `{Entity}RepositoryInterface`
3. Return domain objects, accept domain objects
4. Include common query patterns, not UI-specific queries

## Related Rules

- hex_ports
- hex_infrastructure_boundary
- domain_entities

## Benefits

- Clear contracts between layers
- Testable with mocks
- Framework-independent persistence
- Consistent repository patterns
