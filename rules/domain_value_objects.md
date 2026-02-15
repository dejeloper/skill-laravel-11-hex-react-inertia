---
title: Domain Value Objects
impact: HIGH
impactDescription: Enforces business invariants through immutable value objects with validation.
tags: [domain, value-objects, immutability, validation, php8]
category: domain
---

# Domain Value Objects

**Impact: HIGH**

Value objects represent immutable business values with built-in validation. They encapsulate complex validation logic and prevent invalid states.

## Pragmatic Guardrail

- Use for complex values needing validation (Email, Money, Address, Status).
- Keep simple primitives as strings/integers when validation is trivial.
- Leverage PHP 8.3 readonly classes for immutability.

## Incorrect

```php
// String with scattered validation
class UserController extends Controller
{
    public function updateEmail(Request $request, User $user)
    {
        $email = $request->input('email');

        if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
            throw new ValidationException('Invalid email');
        }

        if (User::where('email', $email)->exists()) {
            throw new ValidationException('Email already taken');
        }

        $user->email = $email;
        $user->save();
    }
}
```

## Correct

```php
// Value object with encapsulated validation
readonly class Email
{
    public function __construct(public string $value)
    {
        if (!filter_var($value, FILTER_VALIDATE_EMAIL)) {
            throw new InvalidEmailException($value);
        }
    }

    public function equals(Email $other): bool
    {
        return $this->value === $other->value;
    }
}

// Usage in entity
final class User
{
    public function __construct(
        private readonly int $id,
        private Email $email,
    ) {}

    public function changeEmail(Email $newEmail, UserRepository $repo): void
    {
        if ($repo->existsWithEmail($newEmail)) {
            throw new EmailAlreadyTakenException();
        }

        $this->email = $newEmail;
    }
}
```

## AI Agent Guidance

1. Identify values with business rules (email format, money constraints, status transitions).
2. Create readonly class in `app/Domain/{Feature}/ValueObjects/`.
3. Add validation in constructor with custom exceptions.
4. Implement comparison methods (equals, isGreaterThan, etc.).
5. Use Eloquent casts to map to/from database.

## Related Rules

- domain_entities
- hex_domain_framework_independence
- hex_infrastructure_boundary

## Benefits

- Invalid states impossible at runtime.
- Validation logic reusable and testable.
- Clear domain modeling with rich types.
