---
title: Mass Assignment Protection
impact: CRITICAL
impactDescription: Prevents unauthorized data modification through proper model protection.
tags: security, mass-assignment, fillable, guarded, validation
category: security
---

# Mass Assignment Protection

**Impact: CRITICAL**

Protect models from mass assignment vulnerabilities by explicitly defining fillable/guarded fields and using validated data.

## Pragmatic Guardrail

- Use fillable for most cases (whitelist approach).
- Use guarded only for admin models with many safe fields.
- Never use empty guarded array in production.
- Always use validated() data from FormRequests.

## Incorrect

```php
// Vulnerable - no protection
class User extends Model
{
    // ❌ No fillable/guarded - all fields assignable
}

// Or worse - empty guarded (allows everything)
class Post extends Model
{
    protected $guarded = []; // ❌ Dangerous in production
}
```

```php
// Controller allowing mass assignment
class UserController extends Controller
{
    public function update(Request $request, User $user)
    {
        $user->update($request->all()); // ❌ Unvalidated mass assignment
    }
}
```

## Correct

```php
// Secure model with fillable
class User extends Model
{
    protected $fillable = [
        'name',
        'email',
        'password',
    ];

    // Sensitive fields like 'is_admin' are NOT fillable
}
```

```php
// Controller using validated data
class UserController extends Controller
{
    public function update(UpdateUserRequest $request, User $user)
    {
        $user->update($request->validated());
    }
}

// FormRequest with validation
class UpdateUserRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users,email,' . $this->user->id,
        ];
    }
}
```

## AI Agent Guidance

1. Define fillable array for every model with assignable fields.
2. Exclude sensitive fields (is_admin, role, balance, etc.) from fillable.
3. Use FormRequest validated() instead of request->all().
4. Test mass assignment protection in feature tests.

## Related Rules

- app_validation_at_boundary
- sec_authorization_gates
- hex_infrastructure_boundary

## Benefits

- Prevents unauthorized field modification.
- Clear contract of assignable data.
- Security by default with explicit field control.
