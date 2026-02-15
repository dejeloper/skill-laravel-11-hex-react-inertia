---
title: Inertia Lazy Props
impact: MEDIUM
impactDescription: Optimizes page loads by deferring expensive props until needed.
tags: inertia, performance, lazy-props, optimization, partial-reloads
category: inertia
---

# Inertia Lazy Props

**Impact: MEDIUM**

Use Inertia::lazy() and Inertia::defer() to load expensive data only when needed, improving initial page load performance.

## Pragmatic Guardrail

- Use lazy props for data not immediately visible.
- Combine with defer for conditional loading.
- Avoid lazy loading critical above-the-fold content.

## Incorrect

```php
// Loading all data on every request
class DashboardController extends Controller
{
    public function index()
    {
        return Inertia::render('Dashboard/Index', [
            'stats' => $this->calculateStats(), // Always loaded
            'recentPosts' => Post::latest()->take(5)->get(),
            'userActivity' => $this->getUserActivity(), // Expensive, always loaded
            'notifications' => auth()->user()->unreadNotifications, // Always loaded
        ]);
    }
}
```

## Correct

```php
// Using lazy and defer for optimization
class DashboardController extends Controller
{
    public function index()
    {
        return Inertia::render('Dashboard/Index', [
            'stats' => $this->calculateStats(), // Critical, load immediately
            'recentPosts' => Post::latest()->take(5)->get(),
            'userActivity' => Inertia::lazy(fn () => $this->getUserActivity()),
            'notifications' => Inertia::defer(fn () => auth()->user()->unreadNotifications),
        ]);
    }
}
```

```tsx
// Frontend handling lazy props
import { usePage } from '@inertiajs/react';

export default function Dashboard() {
    const { props } = usePage();

    // Lazy props are loaded when accessed
    const loadUserActivity = () => {
        // Accessing lazy prop triggers AJAX request
        console.log(props.userActivity);
    };

    return (
        <div>
            <Stats stats={props.stats} />
            <RecentPosts posts={props.recentPosts} />

            <button onClick={loadUserActivity}>Load User Activity</button>

            {/* Defer props are loaded automatically on page load */}
            <Notifications notifications={props.notifications} />
        </div>
    );
}
```

## AI Agent Guidance

1. Identify expensive operations in controller props.
2. Use Inertia::lazy() for data loaded on user interaction.
3. Use Inertia::defer() for data needed after initial render.
4. Keep critical above-the-fold data as regular props.
5. Test lazy loading behavior in feature tests.

## Related Rules

- perf_select_columns
- inertia_shared_data
- perf_prevent_lazy_loading

## Benefits

- Faster initial page loads.
- Reduced server load for unused data.
- Better user experience with progressive loading.
