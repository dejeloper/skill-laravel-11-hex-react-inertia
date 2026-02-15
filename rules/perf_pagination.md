---
title: Pagination Standards
impact: HIGH
impactDescription: Ensures efficient data retrieval and user experience for large datasets.
tags: performance, pagination, ui, inertia, react
category: performance
---

# Pagination Standards

**Impact: HIGH**

Implement consistent pagination patterns for controllers and Inertia.js integration.

## Pragmatic Guardrail

- Use paginate() for API endpoints and Inertia controllers.
- Use simplePaginate() for large datasets when page numbers aren't needed.
- Always include pagination metadata in responses.
- Use cursor pagination for real-time data.
- Set reasonable per_page defaults (15-50).

## Incorrect

```php
// ❌ No pagination - loads all records
class UserController extends Controller
{
    public function index()
    {
        return Inertia::render('Users/Index', [
            'users' => User::all() // ❌ Memory issues
        ]);
    }
}
```

## Correct

```php
// ✅ Proper pagination for Inertia
class UserController extends Controller
{
    public function index(Request $request)
    {
        return Inertia::render('Users/Index', [
            'users' => User::paginate(15)
                ->through(fn($user) => [
                    'id' => $user->id,
                    'name' => $user->name,
                    'email' => $user->email,
                ])
        ]);
    }
}

// ✅ API pagination with metadata
class ApiUserController extends Controller
{
    public function index(Request $request)
    {
        return User::paginate($request->per_page ?? 15);
    }
}

// ✅ Cursor pagination for real-time data
class PostController extends Controller
{
    public function index()
    {
        return Inertia::render('Posts/Index', [
            'posts' => Post::latest()->cursorPaginate(20)
        ]);
    }
}
```

## AI Agent Guidance

1. Use paginate() for Inertia controllers.
2. Use through() to transform data efficiently.
3. Include pagination metadata in responses.
4. Use cursorPaginate() for infinite scroll.
5. Set per_page limits to prevent abuse.

## Related Rules

- perf_chunking
- perf_select_columns
- inertia_typescript_props

## Benefits

- Prevents memory exhaustion.
- Improves page load times.
- Better user experience with large datasets.
- Consistent API responses.
