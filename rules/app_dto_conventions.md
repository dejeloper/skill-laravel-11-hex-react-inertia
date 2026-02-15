---
title: DTO Conventions
impact: HIGH
impactDescription: Ensures consistent data transfer between layers with immutability and type safety.
tags: [application, dto, immutability, data-transfer]
category: application
---

# DTO Conventions

**Impact: HIGH**

Define conventions for Data Transfer Objects (DTOs) in the Application layer for mapping Domain entities to UI/API responses.

## Pragmatic Guardrail

- Use DTOs when Domain entities expose too much or need transformation for UI.
- For simple CRUD, use API Resources or inline arrays instead of DTOs.
- Prefer `readonly class` for immutability in PHP 8.3+.

## Incorrect

```php
// ❌ Direct entity exposure
class PostController extends Controller
{
    public function show(Post $post)
    {
        return Inertia::render('Posts/Show', [
            'post' => $post // ❌ Exposes all entity data
        ]);
    }
}
```

## Correct

```php
// ✅ DTO for controlled data transfer
readonly class PostDTO
{
    public function __construct(
        public int $id,
        public string $title,
        public string $content,
        public string $authorName,
        public Carbon $publishedAt
    ) {}
}

class PostController extends Controller
{
    public function show(Post $post)
    {
        $dto = new PostDTO(
            $post->id,
            $post->title->value,
            $post->content,
            $post->author->name,
            $post->publishedAt
        );

        return Inertia::render('Posts/Show', ['post' => $dto]);
    }
}
```

## AI Agent Guidance

1. Create DTOs in `app/Application/{Feature}/DTOs/`
2. Use `readonly class` for immutability
3. Map from Domain entities, not Eloquent models
4. Use for Inertia props or API responses

## Related Rules

- domain_entities
- inertia_typescript_props
- hex_usecase_boundary

## Benefits

- Controlled data exposure
- Type safety between layers
- Easier refactoring of Domain entities
- Consistent API contracts
