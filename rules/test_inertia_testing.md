---
title: Inertia Testing
impact: LOW
impactDescription: Defines testing patterns specific to Inertia.js page components and props.
tags: [testing, inertia, props, components, pest]
category: testing
---

# Inertia Testing

**Impact: LOW**

Test Inertia page components and prop handling with Pest.

## Pragmatic Guardrail

- Test props passed to Inertia::render()
- Test page component rendering
- Use assertInertia() for response testing

## Incorrect

```php
// ❌ No testing of Inertia responses
test('post creation works', function () {
    $response = post('/posts', ['title' => 'Test']);
    $response->assertStatus(302); // ❌ Only HTTP status
});
```

## Correct

```php
// ✅ Test Inertia props and redirects
test('post creation renders success page', function () {
    $user = User::factory()->create();

    $response = actingAs($user)
        ->post('/posts', [
            'title' => 'Test Post',
            'content' => 'Content'
        ]);

    $response->assertRedirect('/posts/1');

    // Test the redirected page has correct props
    get('/posts/1')
        ->assertInertia(fn ($page) => $page
            ->component('Posts/Show')
            ->has('post')
            ->where('post.title', 'Test Post')
        );
});

// Test page component (if using React Testing Library)
test('post show page renders correctly', function () {
    // This would be in a separate JS test file
    // Using Vitest or Jest with React Testing Library
    const post = {
        id: 1,
        title: 'Test Post',
        content: 'Content',
        author: { name: 'John' }
    };

    render(<Show post={post} />);

    expect(screen.getByText('Test Post')).toBeInTheDocument();
    expect(screen.getByText('Content')).toBeInTheDocument();
});
```

## AI Agent Guidance

1. Use `assertInertia()` for testing responses
2. Test component props with `has()` and `where()`
3. Test page components separately with JS tests
4. Verify correct component names

## Related Rules

- test_feature_tests
- inertia_page_components
- inertia_typescript_props

## Benefits

- Confidence in Inertia integration
- Test UI data flow
- Catch prop-related bugs
- End-to-end feature testing
