---
title: Inertia Shared Data
impact: HIGH
impactDescription: Manages global data sharing between backend and frontend securely.
tags: inertia, shared-data, middleware, security, global-state
category: inertia
---

# Inertia Shared Data

**Impact: HIGH**

Use HandleInertiaRequests middleware to share global data (authenticated user, flash messages, app config) with all Inertia pages.

## Pragmatic Guardrail

- Share only necessary data for UI rendering.
- Avoid sharing sensitive information that could be accessed via JavaScript.
- Use selective sharing for performance on large datasets.

## Incorrect

```php
// Controller - sharing data manually in each method
class PostController extends Controller
{
    public function index()
    {
        return Inertia::render('Posts/Index', [
            'posts' => Post::all(),
            'user' => auth()->user(), // ❌ repeated in every controller
            'flash' => session('flash'), // ❌ repeated
        ]);
    }

    public function show(Post $post)
    {
        return Inertia::render('Posts/Show', [
            'post' => $post,
            'user' => auth()->user(), // ❌ repeated
            'flash' => session('flash'), // ❌ repeated
        ]);
    }
}
```

## Correct

```php
// app/Http/Middleware/HandleInertiaRequests.php
class HandleInertiaRequests extends Middleware
{
    public function share(Request $request): array
    {
        return [
            'auth' => [
                'user' => $request->user() ? [
                    'id' => $request->user()->id,
                    'name' => $request->user()->name,
                    'email' => $request->user()->email,
                    // Avoid sensitive data like passwords, tokens
                ] : null,
            ],
            'flash' => [
                'message' => session('message'),
                'error' => session('error'),
            ],
            'ziggy' => fn () => $request->isMethod('GET') ? [
                'url' => $request->url(),
                'port' => $request->getPort(),
            ] : null,
        ];
    }
}

// Controller - only page-specific data
class PostController extends Controller
{
    public function index()
    {
        return Inertia::render('Posts/Index', [
            'posts' => Post::with('author')->get(),
        ]);
    }
}
```

## AI Agent Guidance

1. Configure HandleInertiaRequests middleware for global data.
2. Share user data selectively (avoid passwords, tokens, sensitive fields).
3. Include flash messages for notifications.
4. Add app config that frontend needs (feature flags, settings).
5. Use lazy loading for expensive shared data.

## Related Rules

- inertia_page_components
- sec_mass_assignment
- inertia_ziggy_routes

## Benefits

- DRY principle for global data sharing.
- Consistent data availability across all pages.
- Better security by avoiding sensitive data exposure.
