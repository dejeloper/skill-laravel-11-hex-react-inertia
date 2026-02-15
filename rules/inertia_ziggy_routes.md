---
title: Inertia Ziggy Routes
impact: HIGH
impactDescription: Uses Ziggy to generate frontend routes from Laravel named routes.
tags: inertia, ziggy, routes, frontend, navigation
category: inertia
---

# Inertia Ziggy Routes

**Impact: HIGH**

Use Ziggy to access Laravel named routes in JavaScript, ensuring frontend navigation stays in sync with backend route changes.

## Pragmatic Guardrail

- Never hardcode URLs in JavaScript.
- Use route names consistently across frontend and backend.
- Keep route parameters typed and validated.

## Incorrect

```tsx
// Hardcoded URLs
export default function PostCard({ post }) {
    return (
        <div>
            <h2>{post.title}</h2>
            <a href={`/posts/${post.id}`}>Read more</a>
            <a href={`/posts/${post.id}/edit`}>Edit</a>
        </div>
    );
}
```

```php
// Backend routes
Route::get('/posts/{post}', [PostController::class, 'show'])->name('posts.show');
Route::get('/posts/{post}/edit', [PostController::class, 'edit'])->name('posts.edit');
```

## Correct

```tsx
// Using Ziggy route helper
import { route } from 'ziggy-js';

export default function PostCard({ post }) {
    return (
        <div>
            <h2>{post.title}</h2>
            <a href={route('posts.show', post.id)}>Read more</a>
            <a href={route('posts.edit', post.id)}>Edit</a>
        </div>
    );
}
```

```php
// Backend routes with consistent naming
Route::get('/posts/{post}', [PostController::class, 'show'])->name('posts.show');
Route::get('/posts/{post}/edit', [PostController::class, 'edit'])->name('posts.edit');
```

## AI Agent Guidance

1. Install and configure Ziggy package.
2. Include Ziggy routes in HandleInertiaRequests middleware.
3. Use route() helper instead of hardcoded URLs.
4. Pass route parameters as objects for multiple params.
5. Keep route names consistent and descriptive.

## Related Rules

- inertia_shared_data
- ai_predictable_structure_and_naming
- inertia_page_components

## Benefits

- Automatic route URL generation.
- Refactoring-safe navigation.
- Consistent route naming across full-stack.
