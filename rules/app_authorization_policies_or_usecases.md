---
title: Authorization at Boundary (Policies or UseCases)
impact: HIGH
impactDescription: Enforces authorization in backend boundaries, preventing UI-only access control.
tags: [application, authorization, policies, gates, security]
category: application
---

# Authorization at Boundary

**Impact: HIGH**

Authorization must be enforced at the HTTP boundary (Policies/Gates) or inside UseCases. Never rely on frontend-only checks.

## Pragmatic Guardrail

- Use Policies for model-centric permissions.
- Use Gates/UseCase checks for non-resource actions.
- Keep authorization close to the action entrypoint.

## Why It Matters

- Keeps UI simple and focused on presentation.
- Prevents security bypasses if someone calls the backend directly.
- Makes rules reusable and testable independently from frontend.

## Incorrect

```tsx
// ❌ In React component
if (currentUser.role !== 'admin') {
    return <p>Access denied</p>;
}
```

```php
// ❌ In controller but scattered
if (auth()->user()->role !== 'admin') {
    abort(403);
}
```

## Correct

```php
// ✅ Use Policy
$this->authorize('update', $post);
```

```php
// ✅ Or inside UseCase
class UpdatePostUseCase {
    public function execute(UpdatePostCommand $command) {
        if (! Gate::allows('update-post', $command->user)) {
            throw new AuthorizationException();
        }
        // proceed
    }
}
```

## AI Agent Guidance

1. Add policy/gate check before state changes.
2. Keep UI checks for UX only, never as security boundary.
3. In UseCases, fail fast with `AuthorizationException`.
4. Cover allowed/denied paths in Feature tests.

## Related Rules

- app_validation_at_boundary
- hex_controller_adapter_only
- hex_usecase_boundary

## Benefits

- Single source of truth for authorization.
- UI stays lightweight and focused.
- Backend consistently protects all entry points.
