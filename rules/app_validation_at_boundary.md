---
title: Validation at HTTP Boundary
impact: HIGH
impactDescription: Keeps controllers and UseCases clean by validating external input at the edge.
tags: [application, validation, form-request, boundary, http]
category: application
---

# Validation at HTTP Boundary

**Impact: HIGH**

Validate external input with FormRequests before it reaches UseCases. UseCases should receive trusted, validated data.

## Pragmatic Guardrail

- Prefer FormRequests for consistency and reuse.
- Allow inline validation only in very small, temporary CRUD endpoints.
- Keep business invariants in domain/application logic, not in request schemas.

## Incorrect

```php
public function store(Request $request, CreatePostUseCase $useCase)
{
    $request->validate([
        'title' => 'required|string|max:255',
        'body' => 'required|string|min:100',
    ]);

    if (strlen($request->input('title')) < 5) {
        throw new \Exception('Title too short');
    }

    $post = $useCase->execute($request->all());
}
```

## Correct

```php
// StorePostRequest.php
public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:255'],
        'body' => ['required', 'string', 'min:100'],
        'category_id' => ['nullable', 'exists:categories,id'],
    ];
}

// PostController.php
public function store(StorePostRequest $request, CreatePostUseCase $useCase)
{
    $post = $useCase->execute($request->validated());

    return to_route('posts.show', $post->id);
}
```

## AI Agent Guidance

1. Create a FormRequest for every non-trivial write endpoint.
2. Pass only `$request->validated()` into UseCases.
3. Keep controller methods focused on orchestration.
4. Add Feature tests for validation errors and success paths.

## Related Rules

- ai_thin_entrypoints
- app_authorization_policies_or_usecases
- hex_usecase_boundary

## Benefits

- Cleaner and more maintainable controllers.
- Less duplicated validation logic.
- More predictable UseCase contracts.
