---
title: Raw Query Security
impact: HIGH
impactDescription: Prevents SQL injection and ensures safe database queries.
tags: security, sql-injection, raw-queries, binding, eloquent
category: security
---

# Raw Query Security

**Impact: HIGH**

Avoid raw SQL queries without proper parameter binding to prevent SQL injection attacks.

## Pragmatic Guardrail

- Prefer Eloquent and Query Builder over raw SQL.
- Use parameter binding for all dynamic values.
- Avoid DB::raw() unless absolutely necessary.
- Validate and sanitize inputs before query building.

## Incorrect

```php
// ❌ SQL injection vulnerability
$userId = $request->input('user_id');
$posts = DB::select("SELECT * FROM posts WHERE user_id = $userId");

// ❌ Unbound parameters
$name = $request->input('name');
$users = DB::select('SELECT * FROM users WHERE name = "' . $name . '"');
```

## Correct

```php
// ✅ Parameter binding with Query Builder
$userId = $request->input('user_id');
$posts = DB::table('posts')
    ->where('user_id', $userId)
    ->get();

// ✅ Named bindings
$name = $request->input('name');
$users = DB::select('SELECT * FROM users WHERE name = :name', [
    'name' => $name
]);

// ✅ Eloquent preferred over raw queries
$posts = Post::where('user_id', $request->user_id)->get();
```

## AI Agent Guidance

1. Use Eloquent relationships and query builder methods.
2. Bind all user inputs as parameters, never concatenate.
3. Avoid DB::raw() - use built-in query methods instead.
4. Test queries with special characters and edge cases.

## Related Rules

- perf_select_columns
- infra_explicit_loading
- sec_mass_assignment

## Benefits

- Protection against SQL injection attacks.
- Cleaner, more maintainable query code.
- Better performance with proper indexing.
- Type safety and IDE support.
