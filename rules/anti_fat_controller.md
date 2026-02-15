---
title: Fat Controllers
impact: HIGH
impactDescription: Prevents bloated controllers that mix concerns and become hard to maintain.
tags: [anti-patterns, controllers, refactoring, usecases, single-responsibility]
category: anti-patterns
---

# Fat Controllers

**Impact: HIGH**

Avoid controllers with business logic, complex queries, or multiple responsibilities.

## Pragmatic Guardrail

- Controllers should only adapt HTTP requests to UseCases.
- Limit controllers to 20-30 lines per action.
- Extract business logic to UseCases/Actions.
- Use Form Requests for validation.
- Use API Resources for response transformation.

## Incorrect

```php
// ❌ Fat controller with business logic
class PostController extends Controller
{
    public function store(Request $request)
    {
        // ❌ Validation mixed with business logic
        $request->validate([
            'title' => 'required|min:3',
            'content' => 'required',
        ]);

        // ❌ Business logic in controller
        $post = new Post();
        $post->title = $request->title;
        $post->content = $request->content;
        $post->user_id = auth()->id();
        $post->slug = Str::slug($request->title);
        $post->save();

        // ❌ Side effects in controller
        Mail::to($post->user->email)->send(new PostCreated($post));

        return redirect()->route('posts.show', $post);
    }
}
```

## Correct

```php
// ✅ Thin controller as adapter
class PostController extends Controller
{
    public function store(CreatePostRequest $request, CreatePostUseCase $usecase)
    {
        $post = $usecase->execute($request->validated());

        return redirect()->route('posts.show', $post)
                        ->with('success', 'Post created successfully');
    }
}

// ✅ UseCase handles business logic
class CreatePostUseCase
{
    public function __construct(private PostRepositoryInterface $posts) {}

    public function execute(array $data): Post
    {
        $post = Post::create([
            'title' => $data['title'],
            'content' => $data['content'],
            'user_id' => auth()->id(),
            'slug' => Str::slug($data['title']),
        ]);

        $this->posts->save($post);

        event(new PostCreated($post));

        return $post;
    }
}

// ✅ Form Request handles validation
class CreatePostRequest extends FormRequest
{
    public function rules()
    {
        return [
            'title' => 'required|min:3',
            'content' => 'required',
        ];
    }
}
```

## AI Agent Guidance

1. Identify controllers with >30 lines per method.
2. Look for business logic, queries, or side effects in controllers.
3. Extract validation to Form Requests.
4. Move business logic to UseCases/Actions.
5. Use API Resources for responses.

## Related Rules

- hex_controller_adapter_only
- app_validation_at_boundary
- app_explicit_side_effects

## Benefits

- Better separation of concerns.
- Easier testing of business logic.
- More maintainable controllers.
- Clear responsibility boundaries.
