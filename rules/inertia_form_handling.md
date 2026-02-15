---
title: Inertia Form Handling
impact: HIGH
impactDescription: Aligns Inertia.js useForm with Laravel FormRequests for seamless validation.
tags: inertia, forms, validation, react, useform
category: inertia
---

# Inertia Form Handling

**Impact: HIGH**

Use Inertia's useForm hook to handle forms, ensuring validation errors from Laravel FormRequests are properly displayed in React components.

## Pragmatic Guardrail

- Always use useForm for form state management.
- Handle validation errors consistently across all forms.
- Keep form logic in custom hooks for reusability.

## Incorrect

```tsx
// Manual form handling without useForm
export default function CreatePost() {
    const [formData, setFormData] = useState({ title: '', body: '' });
    const [errors, setErrors] = useState({});
    const [processing, setProcessing] = useState(false);

    const handleSubmit = async (e) => {
        e.preventDefault();
        setProcessing(true);

        try {
            const response = await fetch('/posts', {
                method: 'POST',
                body: JSON.stringify(formData),
            });

            if (!response.ok) {
                const data = await response.json();
                setErrors(data.errors || {});
            }
        } catch (error) {
            // handle error
        } finally {
            setProcessing(false);
        }
    };

    return (
        <form onSubmit={handleSubmit}>
            <input value={formData.title} onChange={(e) => setFormData({ ...formData, title: e.target.value })} />
            {errors.title && <span>{errors.title[0]}</span>}
            {/* more fields */}
        </form>
    );
}
```

## Correct

```tsx
// Using Inertia useForm
import { useForm } from '@inertiajs/react';

export default function CreatePost() {
    const { data, setData, post, processing, errors } = useForm({
        title: '',
        body: '',
    });

    const handleSubmit = (e) => {
        e.preventDefault();
        post('/posts');
    };

    return (
        <form onSubmit={handleSubmit}>
            <input value={data.title} onChange={(e) => setData('title', e.target.value)} />
            {errors.title && <span>{errors.title}</span>}

            <textarea value={data.body} onChange={(e) => setData('body', e.target.value)} />
            {errors.body && <span>{errors.body}</span>}

            <button disabled={processing}>Create Post</button>
        </form>
    );
}
```

## AI Agent Guidance

1. Import and use useForm from @inertiajs/react.
2. Initialize form data matching Laravel FormRequest fields.
3. Use setData for controlled inputs.
4. Display errors directly from the errors object.
5. Use appropriate HTTP methods (post, put, patch) for form submission.

## Related Rules

- app_validation_at_boundary
- inertia_page_components
- inertia_typescript_props

## Benefits

- Automatic error handling from Laravel validation.
- Consistent form behavior across the application.
- Better user experience with loading states and error display.
