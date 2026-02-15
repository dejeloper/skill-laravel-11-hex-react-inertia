---
title: Inertia Error Pages
impact: MEDIUM
impactDescription: Defines custom error pages and error boundary handling for Inertia.js applications.
tags: [inertia, error-pages, error-boundary, ux, react]
category: inertia
---

# Inertia Error Pages

**Impact: MEDIUM**

Implement custom error pages and React error boundaries for a seamless SPA experience with Inertia.

## Pragmatic Guardrail

- Use custom error pages for 403, 404, 419, 500.
- Implement React Error Boundary for client-side errors.
- Keep error pages consistent with app design.

## Incorrect

```php
// ❌ Laravel default error pages
// No custom handling for Inertia
```

## Correct

```php
// In routes/web.php
Route::inertia('/403', 'Errors/Forbidden')->name('errors.forbidden');
Route::inertia('/404', 'Errors/NotFound')->name('errors.not-found');
Route::inertia('/419', 'Errors/PageExpired')->name('errors.expired');
Route::inertia('/500', 'Errors/ServerError')->name('errors.server');

// In App/Exceptions/Handler.php
public function render($request, Throwable $exception)
{
    if ($request->inertia()) {
        return match ($exception::class) {
            AuthorizationException::class => Inertia::render('Errors/Forbidden', [
                'message' => 'You are not authorized to access this resource.'
            ])->toResponse($request)->setStatusCode(403),
            NotFoundHttpException::class => Inertia::render('Errors/NotFound', [
                'message' => 'The page you are looking for does not exist.'
            ])->toResponse($request)->setStatusCode(404),
            TokenMismatchException::class => Inertia::render('Errors/PageExpired', [
                'message' => 'Your session has expired. Please refresh the page.'
            ])->toResponse($request)->setStatusCode(419),
            default => Inertia::render('Errors/ServerError', [
                'message' => 'Something went wrong. Please try again later.'
            ])->toResponse($request)->setStatusCode(500),
        };
    }

    return parent::render($request, $exception);
}

// resources/js/Components/ErrorBoundary.tsx
import { Component, ReactNode } from 'react';

interface Props {
    children: ReactNode;
}

interface State {
    hasError: boolean;
    error?: Error;
}

class ErrorBoundary extends Component<Props, State> {
    constructor(props: Props) {
        super(props);
        this.state = { hasError: false };
    }

    static getDerivedStateFromError(error: Error): State {
        return { hasError: true, error };
    }

    componentDidCatch(error: Error, errorInfo: ErrorInfo) {
        console.error('Error caught by boundary:', error, errorInfo);
    }

    render() {
        if (this.state.hasError) {
            return <div className="error-boundary">
                <h2>Something went wrong</h2>
                <button onClick={() => window.location.reload()}>Reload Page</button>
            </div>;
        }

        return this.props.children;
    }
}

export default ErrorBoundary;
```

## AI Agent Guidance

1. Create error page components in `resources/js/Pages/Errors/`
2. Handle exceptions in `App/Exceptions/Handler.php`
3. Use Error Boundary in `App.tsx` or root component
4. Include helpful messages and recovery options

## Related Rules

- app_error_handling
- inertia_page_components
- inertia_shared_data

## Benefits

- Consistent error experience
- No full page reloads
- Better UX for SPA
- Centralized error handling
