---
title: Inertia Page Components
impact: HIGH
impactDescription: Structures React pages to receive Inertia props cleanly and separate UI concerns.
tags: inertia, react, pages, components, frontend, structure
category: inertia
---

# Inertia Page Components

**Impact: HIGH**

Inertia pages are React components that receive server-side props. They should focus on presentation and delegate business logic to reusable UI components.

## Pragmatic Guardrail

- Keep pages thin and focused on data presentation.
- Extract reusable logic into custom hooks or components.
- Use TypeScript for better prop typing and developer experience.

## Incorrect

```tsx
// resources/js/Pages/Posts/Index.tsx
import { useState } from 'react';

export default function Index({ posts, user }) {
    const [search, setSearch] = useState('');

    const filteredPosts = posts.filter((post) => post.title.toLowerCase().includes(search.toLowerCase()));

    return (
        <div>
            <input value={search} onChange={(e) => setSearch(e.target.value)} placeholder="Search posts..." />
            {filteredPosts.map((post) => (
                <div key={post.id}>
                    <h2>{post.title}</h2>
                    <p>By {post.author.name}</p>
                </div>
            ))}
        </div>
    );
}
```

## Correct

```tsx
// resources/js/Pages/Posts/Index.tsx
import PostList from '@/Components/posts/PostList';
import SearchInput from '@/Components/ui/SearchInput';

export default function Index({ posts, user }: PageProps) {
    return (
        <div>
            <h1>Posts</h1>
            <SearchInput placeholder="Search posts..." />
            <PostList posts={posts} />
        </div>
    );
}

// resources/js/Components/posts/PostList.tsx
export default function PostList({ posts }) {
    return (
        <div>
            {posts.map((post) => (
                <PostCard key={post.id} post={post} />
            ))}
        </div>
    );
}
```

## AI Agent Guidance

1. Create page components in `resources/js/Pages/{Feature}/` directory.
2. Keep pages focused on layout and prop passing.
3. Extract filtering/sorting logic to custom hooks.
4. Use shared components for common UI patterns.
5. Type props with TypeScript interfaces.

## Related Rules

- inertia_shared_data
- inertia_form_handling
- inertia_typescript_props

## Benefits

- Better component reusability and maintainability.
- Clear separation between page layout and UI logic.
- Easier testing of individual components.
