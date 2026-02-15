---
title: Feature Tests
impact: HIGH
impactDescription: Ensures end-to-end functionality and prevents regressions in critical user flows.
tags: testing, feature-tests, pest, http, integration, factories
category: testing
---

# Feature Tests

**Impact: HIGH**

Write feature tests as the primary testing strategy for HTTP request/response cycles.

## Pragmatic Guardrail

- Use feature tests for critical user flows (auth, CRUD, business logic).
- Test complete HTTP cycles: request → validation → business logic → database → response.
- Use factories for test data, avoid hardcoded values.
- Focus on behavior over implementation details.
- Skip feature tests for pure domain logic (use unit tests instead).

## Incorrect

```php
// ❌ Testing implementation details
test('user can create post', function () {
    $user = User::factory()->create();

    actingAs($user)
        ->post('/posts', ['title' => 'Test'])
        ->assertRedirect();

    // ❌ Checking database directly
    expect(Post::count())->toBe(1);
});
```

## Correct

```php
// ✅ Testing complete user flow
test('user can create post', function () {
    $user = User::factory()->create();

    actingAs($user)
        ->post('/posts', [
            'title' => 'Test Post',
            'content' => 'Test content'
        ])
        ->assertRedirect('/posts')
        ->assertSessionHas('success');

    // ✅ Testing through the UI/API
    get('/posts')
        ->assertSee('Test Post');
});

// ✅ Testing validation
test('post creation requires title', function () {
    $user = User::factory()->create();

    actingAs($user)
        ->post('/posts', ['content' => 'No title'])
        ->assertSessionHasErrors('title');
});
```

## AI Agent Guidance

1. Identify critical user flows (login, registration, CRUD operations).
2. Create feature tests for each flow using Pest syntax.
3. Use factories to create test data.
4. Test complete request/response cycles.
5. Assert on user-visible outcomes, not implementation details.

## Related Rules

- test_database_strategy
- test_pest_conventions
- app_validation_at_boundary

## Benefits

- Catches integration bugs early.
- Prevents regressions in user flows.
- Documents expected application behavior.
- Builds confidence in deployments.
