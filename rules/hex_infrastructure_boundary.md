---
title: Infrastructure Layer Boundary
impact: HIGH
impactDescription: Keep persistence and external integrations outside Domain/Application layers.
tags: hexagonal, infrastructure, eloquent, api, boundaries
category: hexagonal
---

# Infrastructure Layer Boundary

**Impact: HIGH**

Eloquent models, repositories, and any external APIs should reside only in the Infrastructure layer. This keeps Domain and Application layers simple and focused on business logic, avoiding unnecessary complexity.

## Why It Matters

- Prevents business logic from being scattered across persistence code.
- Makes testing UseCases simple (no DB needed).
- Eases swapping Eloquent or external APIs for mocks or other implementations.
- Avoids accidental side-effects in domain operations.

## Correct

```php
// Infrastructure/Repositories/EloquentPostRepository.php
final class EloquentPostRepository implements PostRepositoryInterface
{
    public function save(Post $post): Post {
        $eloquent = new EloquentPost();
        $eloquent->fill([...]);
        $eloquent->save();
        return Post::reconstituteFromModel($eloquent);
    }
}
```

## Incorrect

```php
// Domain/Posts/Post.php
use Illuminate\Database\Eloquent\Model;

class Post extends Model {
    public function savePost() {
        $this->save(); // ❌ persistence in domain
    }
}
```

## Pragmatic Guardrail

- For simple CRUD, skip Domain entities entirely and use Eloquent models in controllers.
- Prefer extraction when business logic grows beyond trivial CRUD.

## AI Agent Guidance

1. Keep Eloquent models and external clients inside Infrastructure.
2. Expose repository interfaces to Application/Domain as needed.
3. Prevent `Illuminate\*` imports in `app/Domain/**` and `app/Application/**`.
4. Use Feature tests for integration and Unit tests for UseCases with mocked ports.

## Related Rules

- hex_domain_framework_independence
- hex_usecase_boundary
- infra_explicit_loading
