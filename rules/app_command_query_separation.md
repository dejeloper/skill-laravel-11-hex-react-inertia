---
title: Command Query Separation
impact: HIGH
impactDescription: Separates write operations (Commands) from read operations (Queries) for better CQRS implementation.
tags: [application, cqrs, commands, queries, separation]
category: application
---

# Command Query Separation

**Impact: HIGH**

Implement lightweight CQRS by separating Commands (write operations) from Queries (read operations) in the Application layer.

## Pragmatic Guardrail

- Use CQRS when read/write models diverge significantly.
- For simple apps, keep Commands and Queries in the same UseCase.
- Separate when queries become complex or need different optimization.

## Incorrect

```php
// ❌ Mixed read/write in same UseCase
class PostUseCase
{
    public function getPost(int $id): PostDTO
    {
        return $this->posts->findById($id);
    }

    public function createPost(CreatePostCommand $cmd): Post
    {
        $post = Post::create($cmd->title, $cmd->content);
        return $this->posts->save($post);
    }
}
```

## Correct

```php
// ✅ Separated Commands and Queries
class CreatePostCommand
{
    public function __construct(
        public readonly string $title,
        public readonly string $content
    ) {}
}

class GetPostQuery
{
    public function __construct(
        public readonly int $id
    ) {}
}

// Commands/ directory
class CreatePostUseCase
{
    public function execute(CreatePostCommand $cmd): Post
    {
        $post = Post::create($cmd->title, $cmd->content);
        return $this->posts->save($post);
    }
}

// Queries/ directory
class GetPostQueryHandler
{
    public function handle(GetPostQuery $query): PostDTO
    {
        $post = $this->posts->findById($query->id);
        return new PostDTO($post->id, $post->title, $post->content);
    }
}
```

## AI Agent Guidance

1. Place Commands in `app/Application/{Feature}/Commands/`
2. Place Queries in `app/Application/{Feature}/Queries/`
3. Use separate handlers for Commands vs Queries
4. Commands return domain objects, Queries return DTOs

## Related Rules

- hex_usecase_boundary
- app_dto_conventions
- domain_entities

## Benefits

- Clear separation of concerns
- Optimized read/write paths
- Easier testing and maintenance
- Foundation for full CQRS if needed
