---
title: Data Transformation for Inertia
impact: MEDIUM
impactDescription: Defines how to transform Domain data to Inertia props with proper naming and types.
tags: [inertia, data-transformation, props, camelcase, typescript]
category: inertia
---

# Data Transformation for Inertia

**Impact: MEDIUM**

Transform Domain entities to Inertia props with consistent naming conventions and TypeScript compatibility.

## Pragmatic Guardrail

- Use camelCase for JavaScript props.
- Transform in controllers or dedicated transformers.
- Align with TypeScript interfaces.

## Incorrect

```php
// ❌ Direct entity exposure with snake_case
class PostController extends Controller
{
    public function show(Post $post)
    {
        return Inertia::render('Posts/Show', [
            'post' => $post, // ❌ snake_case properties
            'author_name' => $post->author->name,
        ]);
    }
}
```

## Correct

```php
// ✅ Transformed data with camelCase
class PostController extends Controller
{
    public function show(Post $post)
    {
        return Inertia::render('Posts/Show', [
            'post' => [
                'id' => $post->id,
                'title' => $post->title->value,
                'content' => $post->content,
                'status' => $post->status->value,
                'publishedAt' => $post->publishedAt?->toISOString(),
                'author' => [
                    'id' => $post->author->id,
                    'name' => $post->author->name,
                ],
            ],
        ]);
    }
}

// Or use API Resource
class PostResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'content' => $this->content,
            'status' => $this->status,
            'publishedAt' => $this->published_at?->toISOString(),
            'author' => new UserResource($this->author),
        ];
    }
}
```

## AI Agent Guidance

1. Transform data in controllers before Inertia::render()
2. Use camelCase for JavaScript compatibility
3. Flatten nested objects appropriately
4. Use API Resources for reusable transformations

## Related Rules

- inertia_typescript_props
- app_dto_conventions
- inertia_page_components

## Benefits

- Consistent prop naming
- TypeScript compatibility
- Better frontend integration
- Reusable transformation logic
