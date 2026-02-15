---
title: Pest Testing Conventions
impact: MEDIUM
impactDescription: Ensures consistent, readable test code following Pest best practices.
tags: testing, pest, conventions, describe, it, datasets, expectations
category: testing
---

# Pest Testing Conventions

**Impact: MEDIUM**

Follow Pest conventions for readable, maintainable test suites.

## Pragmatic Guardrail

- Use describe/it blocks for test organization.
- Use datasets() for parameterized tests.
- Chain expectations for readability.
- Use beforeEach() for common setup.
- Follow naming conventions: describe('feature', fn() => it('does something')).

## Incorrect

```php
// ❌ Traditional PHPUnit style
class UserTest extends TestCase
{
    public function test_user_can_be_created()
    {
        $user = User::factory()->create();
        $this->assertEquals('John', $user->name);
    }

    public function test_user_can_be_updated()
    {
        $user = User::factory()->create();
        $user->update(['name' => 'Jane']);
        $this->assertEquals('Jane', $user->name);
    }
}
```

## Correct

```php
// ✅ Pest conventions
describe('User', function () {
    beforeEach(fn() => $this->user = User::factory()->create());

    it('can be created', function () {
        expect($this->user->name)->toBeString();
    });

    it('can be updated', function () {
        $this->user->update(['name' => 'Jane']);

        expect($this->user->fresh()->name)->toBe('Jane');
    });
});

// ✅ Parameterized tests with datasets
describe('Post status', function () {
    dataset('statuses', [
        'draft',
        'published',
        'archived'
    ]);

    it('can have status {status}', function ($status) {
        $post = Post::factory()->create(['status' => $status]);

        expect($post->status)->toBe($status);
    });
});

// ✅ Chained expectations
test('user has valid attributes', function () {
    $user = User::factory()->create();

    expect($user)
        ->name->toBeString()
        ->email->toBeEmail()
        ->created_at->toBeInstanceOf(Carbon::class);
});
```

## AI Agent Guidance

1. Use describe() blocks to group related tests.
2. Use it() for individual test cases.
3. Use datasets() for parameterized testing.
4. Chain expectations with fluent API.
5. Use beforeEach() for common setup.

## Related Rules

- test_feature_tests
- test_usecase_unit
- ai_predictable_structure_and_naming

## Benefits

- More readable test code.
- Better test organization.
- Easier maintenance and debugging.
- Consistent codebase style.
