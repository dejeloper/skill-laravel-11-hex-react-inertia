---
title: Rate Limiting
impact: HIGH
impactDescription: Protects against abuse and ensures fair resource usage.
tags: security, rate-limiting, throttling, abuse-prevention, performance
category: security
---

# Rate Limiting

**Impact: HIGH**

Implement rate limiting on sensitive endpoints to prevent abuse, brute force attacks, and resource exhaustion.

## Pragmatic Guardrail

- Apply to authentication endpoints (login, register).
- Use for expensive operations (email sending, file uploads).
- Configure appropriate limits based on use case.
- Provide clear error responses for rate limited requests.

## Incorrect

```php
// ❌ No rate limiting on login endpoint
class AuthController extends Controller
{
    public function login(Request $request)
    {
        $credentials = $request->only('email', 'password');

        if (Auth::attempt($credentials)) {
            return redirect()->intended();
        }

        return back()->withErrors(['email' => 'Invalid credentials']);
    }
}
```

## Correct

```php
// ✅ Rate limited login
class AuthController extends Controller
{
    public function login(Request $request)
    {
        $request->validate([
            'email' => 'required|email',
            'password' => 'required',
        ]);

        if (RateLimiter::tooManyAttempts($this->throttleKey($request), 5)) {
            $seconds = RateLimiter::availableIn($this->throttleKey($request));

            return back()->withErrors([
                'email' => "Too many login attempts. Please try again in {$seconds} seconds."
            ]);
        }

        if (Auth::attempt($request->only('email', 'password'))) {
            RateLimiter::clear($this->throttleKey($request));
            return redirect()->intended();
        }

        RateLimiter::hit($this->throttleKey($request));

        return back()->withErrors(['email' => 'Invalid credentials']);
    }

    protected function throttleKey(Request $request): string
    {
        return Str::lower($request->input('email')) . '|' . $request->ip();
    }
}
```

```php
// ✅ Middleware approach
Route::middleware(['throttle:login'])->group(function () {
    Route::post('/login', [AuthController::class, 'login']);
});
```

## AI Agent Guidance

1. Identify endpoints needing rate limiting (auth, API, expensive operations).
2. Use Laravel's RateLimiter facade for custom logic.
3. Configure throttle middleware for simple cases.
4. Test rate limiting behavior in feature tests.

## Related Rules

- sec_authorization_gates
- perf_pagination
- inertia_form_handling

## Benefits

- Protection against brute force attacks.
- Fair resource distribution.
- Better user experience with clear feedback.
- Prevention of accidental or malicious abuse.
