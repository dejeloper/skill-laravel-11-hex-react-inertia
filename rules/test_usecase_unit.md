---
title: UseCase Unit Tests
impact: HIGH
impactDescription: Ensures business logic correctness and proper side effect handling.
tags: testing, unit-tests, usecases, mocks, side-effects, pest
category: testing
---

# UseCase Unit Tests

**Impact: HIGH**

Write unit tests for UseCases/Actions to verify business logic and side effects.

## Pragmatic Guardrail

- Unit test UseCases with mocked repositories/interfaces.
- Focus on business logic, not infrastructure details.
- Verify side effects: events dispatched, jobs queued, emails sent.
- Use in-memory implementations for simple dependencies.
- Test edge cases and error conditions.

## Incorrect

```php
// ❌ Testing with real database
test('create user usecase', function () {
    $data = ['email' => 'test@example.com', 'name' => 'Test'];

    $usecase = new CreateUserUseCase();
    $user = $usecase->execute($data);

    // ❌ Testing database state
    expect(User::find($user->id))->not->toBeNull();
});
```

## Correct

```php
// ✅ Testing with mocks
test('create user usecase dispatches event', function () {
    Event::fake();

    $userRepository = Mockery::mock(UserRepositoryInterface::class);
    $userRepository->shouldReceive('create')
        ->once()
        ->andReturn(new User(['id' => 1, 'email' => 'test@example.com']));

    $usecase = new CreateUserUseCase($userRepository);
    $user = $usecase->execute(['email' => 'test@example.com', 'name' => 'Test']);

    // ✅ Testing side effects
    Event::assertDispatched(UserCreated::class, function ($event) use ($user) {
        return $event->user->id === $user->id;
    });
});

// ✅ Testing error conditions
test('create user fails with invalid data', function () {
    $userRepository = Mockery::mock(UserRepositoryInterface::class);

    $usecase = new CreateUserUseCase($userRepository);

    expect(fn() => $usecase->execute(['invalid' => 'data']))
        ->toThrow(ValidationException::class);
});
```

## AI Agent Guidance

1. Mock external dependencies (repositories, services, queues).
2. Focus on business logic and side effects.
3. Test happy path and error scenarios.
4. Use Event::fake(), Queue::fake() for side effects.
5. Verify method calls and return values.

## Related Rules

- test_feature_tests
- hex_usecase_boundary
- app_explicit_side_effects

## Benefits

- Fast execution (no database/network calls).
- Isolated testing of business logic.
- Early detection of logic errors.
- Clear verification of side effects.
