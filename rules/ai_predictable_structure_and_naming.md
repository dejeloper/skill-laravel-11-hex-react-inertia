---
title: Predictable Structure and Naming
impact: HIGH
impactDescription: Consistent names and folder layout improve readability, AI productivity, and safe refactoring.
tags: [ai, naming, structure, conventions, maintainability]
category: ai
---

# Predictable Structure and Naming

**Impact: HIGH**

Use consistent naming for classes, files, folders, and methods. Follow a repeatable feature structure so humans and AI can infer intent quickly.

## Pragmatic Guardrail

- Use conventions where they add speed and predictability.
- Avoid forcing deep folder nesting for tiny features.
- Keep naming explicit and stable across backend and frontend.

## Incorrect

```text
app/UseCases/PostCreate.php
app/DTOs/PostDTO.php
app/Http/PostController.php
resources/js/PostIndex.tsx
resources/js/UI/PostCard.tsx
```

## Correct

```text
app/Application/Posts/CreatePost/CreatePostUseCase.php
app/Application/Posts/DTOs/PostData.php
app/Infrastructure/Http/Controllers/PostController.php
resources/js/Pages/Posts/Index.tsx
resources/js/Components/posts/PostCard.tsx
```

## AI Agent Guidance

1. Name by intent first (`CreatePostUseCase`, `PostData`, `PostController`).
2. Keep feature folders aligned (`Posts/CreatePost/*`).
3. Use one naming style per layer and avoid synonyms for the same concept.
4. Match route/resource names with controller and page naming.

## Related Rules

- ai_thin_entrypoints
- hex_controller_adapter_only
- hex_usecase_boundary

## Benefits

- Faster onboarding and less ambiguity.
- Better AI-assisted code generation and refactoring.
- Lower risk of misplaced classes and inconsistent APIs.
