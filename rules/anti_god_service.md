---
title: God Services
impact: HIGH
impactDescription: Prevents services that do too much and become hard to test and maintain.
tags: [anti-patterns, services, refactoring, single-responsibility, usecases]
category: anti-patterns
---

# God Services

**Impact: HIGH**

Avoid services with too many responsibilities or methods.

## Pragmatic Guardrail

- Services should have 3-5 public methods maximum.
- Limit service classes to 150-200 lines.
- Extract related methods to separate services.
- Use UseCases for complex business operations.
- Prefer composition over large inheritance hierarchies.

## Incorrect

```php
// ❌ God service doing everything
class UserService
{
    public function createUser(array $data) { /* ... */ }
    public function updateUser(User $user, array $data) { /* ... */ }
    public function deleteUser(User $user) { /* ... */ }
    public function sendWelcomeEmail(User $user) { /* ... */ }
    public function generateUserReport() { /* ... */ }
    public function processUserPayment(User $user) { /* ... */ }
    public function updateUserPreferences(User $user) { /* ... */ }
    public function banUser(User $user) { /* ... */ }
    public function unbanUser(User $user) { /* ... */ }
    public function sendPasswordReset(User $user) { /* ... */ }
    // ... 10+ more methods
}
```

## Correct

```php
// ✅ Focused services with single responsibility
class UserManagementService
{
    public function create(User $user, array $data): User
    {
        // Only user CRUD operations
    }

    public function update(User $user, array $data): User
    {
        // Only user updates
    }

    public function delete(User $user): void
    {
        // Only user deletion
    }
}

class UserNotificationService
{
    public function sendWelcomeEmail(User $user): void
    {
        // Only email notifications
    }

    public function sendPasswordReset(User $user): void
    {
        // Only password reset emails
    }
}

class UserReportService
{
    public function generateUserReport(): Collection
    {
        // Only report generation
    }
}

// ✅ UseCases for complex operations
class BanUserUseCase
{
    public function __construct(
        private UserManagementService $userService,
        private UserNotificationService $notificationService
    ) {}

    public function execute(User $user, string $reason): void
    {
        $this->userService->ban($user);
        $this->notificationService->sendBanNotification($user, $reason);
    }
}
```

## AI Agent Guidance

1. Count public methods in service classes (>5 is a warning).
2. Check line count (>200 lines indicates refactoring needed).
3. Identify methods that don't belong together.
4. Extract cohesive methods to new services.
5. Convert complex operations to UseCases.

## Related Rules

- hex_usecase_boundary
- app_explicit_side_effects
- domain_entities

## Benefits

- Easier testing and maintenance.
- Clear responsibility boundaries.
- Better code reusability.
- Reduced coupling between components.
