---
title: Inertia TypeScript Props
impact: MEDIUM
impactDescription: Types props in React components for better developer experience and type safety.
tags: inertia, typescript, props, type-safety, react
category: inertia
---

# Inertia TypeScript Props

**Impact: MEDIUM**

Type Inertia page props with TypeScript interfaces to catch errors at compile time and improve developer experience.

## Pragmatic Guardrail

- Use interfaces for complex prop structures.
- Keep types in sync with Laravel controller responses.
- Use JSDoc for simple cases if not using TypeScript.

## Incorrect

```tsx
// Untyped props
export default function PostShow({ post, comments }) {
    return (
        <div>
            <h1>{post.title}</h1>
            <p>{post.content}</p>

            {comments.map((comment) => (
                <div key={comment.id}>
                    <p>{comment.body}</p>
                    <small>By {comment.author.name}</small>
                </div>
            ))}
        </div>
    );
}
```

## Correct

```tsx
// Typed props with interfaces
interface Post {
    id: number;
    title: string;
    content: string;
    published_at: string;
}

interface Comment {
    id: number;
    body: string;
    author: {
        name: string;
        email: string;
    };
}

interface PageProps {
    post: Post;
    comments: Comment[];
}

export default function PostShow({ post, comments }: PageProps) {
    return (
        <div>
            <h1>{post.title}</h1>
            <p>{post.content}</p>

            {comments.map((comment) => (
                <div key={comment.id}>
                    <p>{comment.body}</p>
                    <small>By {comment.author.name}</small>
                </div>
            ))}
        </div>
    );
}
```

## AI Agent Guidance

1. Define interfaces for complex data structures.
2. Match TypeScript types with Laravel/PHP types.
3. Use PageProps interface for Inertia page components.
4. Generate types from Laravel API responses when possible.
5. Use union types for status fields and enums.

## Related Rules

- inertia_page_components
- inertia_form_handling
- domain_value_objects

## Benefits

- Compile-time error detection.
- Better IDE autocomplete and refactoring.
- Improved code maintainability and documentation.
