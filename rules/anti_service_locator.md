---
title: Anti Service Locator
impact: LOW
impactDescription: Avoids service locator pattern in favor of explicit dependency injection.
tags: [anti-patterns, service-locator, dependency-injection, di, container]
category: anti-patterns
---

# Anti Service Locator

**Impact: LOW**

Avoid using Laravel's service container as a service locator; prefer explicit dependency injection.

## Pragmatic Guardrail

- Use constructor injection for dependencies.
- Avoid `app()`, `resolve()`, `make()` in application code.
- Service locator is acceptable in framework bootstrap code.

## Incorrect

```php
// ❌ Service locator in UseCase
class CreatePostUseCase
{
    public function execute(CreatePostCommand $cmd): Post
    {
        $validator = app(Validator::class); // ❌ Service locator
        $validator->make($cmd->toArray(), [
            'title' => 'required|string',
        ]);

        $post = Post::create($cmd->title, $cmd->content);
        $repo = app(PostRepositoryInterface::class); // ❌ Service locator
        return $repo->save($post);
    }
}
```

## Correct

```php
// ✅ Explicit dependency injection
class CreatePostUseCase
{
    public function __construct(
        private PostRepositoryInterface $posts,
        private ValidatorFactory $validatorFactory
    ) {}

    public function execute(CreatePostCommand $cmd): Post
    {
        $validator = $this->validatorFactory->make($cmd->toArray(), [
            'title' => 'required|string',
        ]);

        if ($validator->fails()) {
            throw new ValidationException($validator);
        }

        $post = Post::create($cmd->title, $cmd->content);
        return $this->posts->save($post);
    }
}

// In service provider or container
$this->app->when(CreatePostUseCase::class)
    ->needs(ValidatorFactory::class)
    ->give(fn () => app(Validator::class));
```

## AI Agent Guidance

1. Inject dependencies via constructor
2. Use interfaces for testability
3. Avoid `app()` calls in domain/application code
4. Configure bindings in service providers

## Related Rules

- hex_ports
- ai_thin_entrypoints
- app_explicit_side_effects

## Benefits

- Clear dependencies
- Testable code
- Easier refactoring
- Framework independence
