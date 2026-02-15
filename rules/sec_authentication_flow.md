---
title: Authentication Flow with Inertia
impact: MEDIUM
impactDescription: Defines authentication patterns for Inertia.js applications with proper session management.
tags: [security, authentication, inertia, session, guards]
category: security
---

# Authentication Flow with Inertia

**Impact: MEDIUM**

Implement authentication flows that work seamlessly with Inertia.js and React components.

## Pragmatic Guardrail

- Use Laravel's built-in auth with Inertia adaptations.
- Handle session expiry gracefully.
- Share auth state via HandleInertiaRequests.

## Incorrect

```php
// ❌ No auth middleware on Inertia routes
Route::inertia('/dashboard', 'Dashboard/Index'); // ❌ Unprotected
```

## Correct

```php
// ✅ Protected routes with auth middleware
Route::middleware('auth')->group(function () {
    Route::inertia('/dashboard', 'Dashboard/Index')->name('dashboard');
    Route::inertia('/profile', 'Profile/Edit')->name('profile.edit');
});

// In app/Http/Middleware/HandleInertiaRequests.php
public function share(Request $request): array
{
    return array_merge(parent::share($request), [
        'auth' => [
            'user' => $request->user() ? [
                'id' => $request->user()->id,
                'name' => $request->user()->name,
                'email' => $request->user()->email,
            ] : null,
        ],
        'flash' => [
            'message' => fn () => $request->session()->get('message'),
            'error' => fn () => $request->session()->get('error'),
        ],
    ]);
}

// In resources/js/Pages/Auth/Login.tsx
import { useForm } from '@inertiajs/react';

export default function Login() {
    const { data, setData, post, processing, errors } = useForm({
        email: '',
        password: '',
        remember: false,
    });

    const submit = (e: React.FormEvent) => {
        e.preventDefault();
        post('/login');
    };

    return (
        <form onSubmit={submit}>
            <input
                type="email"
                value={data.email}
                onChange={e => setData('email', e.target.value)}
                required
            />
            {errors.email && <div className="error">{errors.email}</div>}
            {/* ... password field */}
            <button type="submit" disabled={processing}>Login</button>
        </form>
    );
}
```

## AI Agent Guidance

1. Use `auth` middleware on protected routes
2. Share user data in HandleInertiaRequests
3. Handle 419 errors for session expiry
4. Use Inertia form helpers for login/register

## Related Rules

- inertia_shared_data
- sec_rate_limiting
- inertia_error_pages

## Benefits

- Secure route protection
- Seamless auth state sharing
- Consistent login/logout flow
- Proper session handling
