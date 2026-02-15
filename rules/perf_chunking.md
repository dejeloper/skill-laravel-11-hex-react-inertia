---
title: Data Chunking
impact: HIGH
impactDescription: Processes large datasets efficiently without memory exhaustion.
tags: performance, chunking, memory, large-datasets, processing
category: performance
---

# Data Chunking

**Impact: HIGH**

Use chunking methods to process large datasets without loading everything into memory at once.

## Pragmatic Guardrail

- Use chunking for operations on 1000+ records.
- Prefer chunkById() for better performance on ordered data.
- Use lazy() for simple iteration without callbacks.
- Never use Model::all() in Jobs or long-running processes.

## Incorrect

```php
// ❌ Loading all records into memory
class SendNewsletterJob implements ShouldQueue
{
    public function handle()
    {
        $users = User::all(); // ❌ Memory exhaustion for large user base

        foreach ($users as $user) {
            Mail::to($user->email)->send(new Newsletter());
        }
    }
}
```

## Correct

```php
// ✅ Chunking for memory efficiency
class SendNewsletterJob implements ShouldQueue
{
    public function handle()
    {
        User::chunk(100, function ($users) {
            foreach ($users as $user) {
                Mail::to($user->email)->send(new Newsletter());
            }
        });
    }
}

// ✅ chunkById for ordered data
User::chunkById(100, function ($users) {
    // Process users in order
}, $column = 'id');

// ✅ lazy() for simple iteration
foreach (User::lazy() as $user) {
    // Process one user at a time
}
```

## AI Agent Guidance

1. Identify operations on large datasets (>1000 records).
2. Use chunk() for processing with callbacks.
3. Use chunkById() when order matters.
4. Use lazy() for simple iteration without memory limits.
5. Test with realistic data sizes.

## Related Rules

- perf_pagination
- perf_prevent_lazy_loading
- infra_explicit_loading

## Benefits

- Prevents memory exhaustion on large datasets.
- Maintains application responsiveness.
- Enables processing of unlimited data sizes.
- Better resource utilization.
