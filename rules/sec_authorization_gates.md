---
title: Authorization Gates and Policies
impact: CRITICAL
impactDescription: Enforces proper authorization checks at backend boundaries.
tags: security, authorization, policies, gates, backend
category: security
---

# Authorization Gates and Policies

**Impact: CRITICAL**

Implement authorization checks in backend controllers and UseCases, never relying on frontend-only security.

## Pragmatic Guardrail

- Use Policies for model-specific permissions.
- Use Gates for general actions not tied to models.
- Check authorization before business logic execution.
- Keep authorization logic in backend only.

## Incorrect

```tsx
// ❌ Frontend-only authorization
export default function PostEdit({ post }) {
    if (currentUser.role !== 'admin' && currentUser.id !== post.author_id) {
        return <div>Access denied</div>;
    }
    // Component renders edit form
}
```

```php
// ❌ No authorization check
class PostController extends Controller
{
    public function update(Request $request, Post $post)
    {
        $post->update($request->validated());
        return back();
    }
}
```

## Correct

```php
// ✅ Policy for model authorization
class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->author_id || $user->hasRole('admin');
    }
}

// ✅ Controller with authorization
class PostController extends Controller
{
    public function update(UpdatePostRequest $request, Post $post)
    {
        $this->authorize('update', $post);

        $post->update($request->validated());
        return back();
    }
}

// ✅ UseCase with authorization
class UpdatePostUseCase
{
    public function execute(UpdatePostCommand $command): void
    {
        if (!Gate::allows('update-post', $command->user)) {
            throw new AuthorizationException();
        }

        // Business logic...
    }
}
```

## AI Agent Guidance

1. Create Policy classes for model permissions.
2. Use $this->authorize() in controllers.
3. Check authorization before expensive operations.
4. Test both allowed and denied scenarios.

## Related Rules

- app_authorization_policies_or_usecases
- sec_mass_assignment
- hex_controller_adapter_only

## Benefits

- Security enforced at backend boundary.
- Cannot be bypassed by frontend manipulation.
- Centralized authorization logic.
- Proper error handling for unauthorized access.
