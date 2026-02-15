---
title: Mocking Strategy
impact: LOW
impactDescription: Defines when and how to use mocks vs fakes in hexagonal architecture testing.
tags: [testing, mocking, fakes, repositories, hexagonal]
category: testing
---

# Mocking Strategy

**Impact: LOW**

Use appropriate mocking techniques for testing UseCases and domain logic.

## Pragmatic Guardrail

- Mock interfaces, use fakes for complex behavior.
- Test UseCases with mocked repositories.
- Use real implementations for integration tests.

## Incorrect

```php
// ❌ Mocking concrete classes
test('post creation', function () {
    $mock = Mockery::mock(PostRepository::class); // ❌ Concrete class
    $mock->shouldReceive('save')->andReturn(new Post(1, 'Title'));

    $usecase = new CreatePostUseCase($mock);
    // ...
});
```

## Correct

```php
// ✅ Mock interfaces
test('post creation saves post', function () {
    $mockRepo = Mockery::mock(PostRepositoryInterface::class);
    $mockRepo->shouldReceive('save')
        ->once()
        ->andReturn(new Post(1, 'Test Title', 'Content'));

    $usecase = new CreatePostUseCase($mockRepo);
    $result = $usecase->execute(new CreatePostCommand('Test Title', 'Content'));

    expect($result->title->value)->toBe('Test Title');
});

// Fake implementation for complex scenarios
class FakePostRepository implements PostRepositoryInterface
{
    private array $posts = [];

    public function save(Post $post): Post
    {
        $this->posts[$post->id] = $post;
        return $post;
    }

    public function findById(int $id): ?Post
    {
        return $this->posts[$id] ?? null;
    }
}

test('complex post workflow', function () {
    $repo = new FakePostRepository();
    $usecase = new PublishPostUseCase($repo);

    // Setup fake data
    $post = new Post(1, 'Title', 'Content');
    $repo->save($post);

    // Test workflow
    $usecase->execute(1);

    $updated = $repo->findById(1);
    expect($updated->status->value)->toBe('published');
});
```

## AI Agent Guidance

1. Mock interfaces in unit tests
2. Use fakes for complex domain logic
3. Test UseCases in isolation
4. Use real implementations for feature tests

## Related Rules

- test_usecase_unit
- domain_repository_interfaces
- hex_ports

## Benefits

- Fast, isolated unit tests
- Testable domain logic
- Clear test boundaries
- Easy to maintain test doubles
