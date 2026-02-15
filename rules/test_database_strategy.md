---
title: Database Testing Strategy
impact: MEDIUM
impactDescription: Ensures reliable and fast database testing with proper isolation.
tags: testing, database, sqlite, factories, seeders, refresh-database
category: testing
---

# Database Testing Strategy

**Impact: MEDIUM**

Use SQLite in-memory for fast, isolated database testing.

## Pragmatic Guardrail

- Use SQLite in-memory for all tests requiring database.
- Use RefreshDatabase trait for clean state between tests.
- Create test data with Factories, not hardcoded inserts.
- Use Seeders for shared test setup (roles, categories).
- Avoid DatabaseTransactions in feature tests (use RefreshDatabase).

## Incorrect

```php
// ❌ Using production database for tests
class ExampleTest extends TestCase
{
    use DatabaseTransactions; // ❌ Slow and stateful

    public function test_something()
    {
        // ❌ Hardcoded data
        DB::table('users')->insert([
            'email' => 'test@example.com',
            'name' => 'Test User'
        ]);

        // Test logic...
    }
}
```

## Correct

```php
// ✅ SQLite in-memory with factories
class ExampleTest extends TestCase
{
    use RefreshDatabase; // ✅ Clean state per test

    public function test_user_creation()
    {
        $user = User::factory()->create([
            'email' => 'test@example.com'
        ]);

        expect($user->fresh())->email->toBe('test@example.com');
    }
}

// ✅ Using seeders for shared data
class DatabaseSeeder extends Seeder
{
    public function run()
    {
        // Create roles for all tests
        Role::factory()->create(['name' => 'admin']);
        Role::factory()->create(['name' => 'user']);
    }
}

// ✅ Factory for complex relationships
class PostFactory extends Factory
{
    public function definition()
    {
        return [
            'title' => $this->faker->sentence,
            'content' => $this->faker->paragraph,
            'user_id' => User::factory(),
            'published_at' => now(),
        ];
    }
}
```

## AI Agent Guidance

1. Configure SQLite in-memory in phpunit.xml.
2. Use RefreshDatabase trait in test classes.
3. Create factories for all models.
4. Use seeders for shared reference data.
5. Avoid DatabaseTransactions in feature tests.

## Related Rules

- test_feature_tests
- test_usecase_unit
- infra_explicit_loading

## Benefits

- Fast test execution (no disk I/O).
- Complete isolation between tests.
- Consistent test data with factories.
- Easy to run in CI/CD pipelines.
