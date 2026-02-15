---
name: laravel-hexagonal-architecture
summary: Laravel 11 + React 18 + Inertia.js + pragmatic Hexagonal Architecture. Optimized for clean boundaries, AI-assisted development, and real-world scalability.
license: MIT
metadata:
    author: Laravel Community (merged & optimized)
    version: '6.0.0'
    laravelVersion: '11.x'
    phpVersion: '8.3+'
    frontend: 'React 18 + Inertia.js'
    architecture: 'Hexagonal (Ports & Adapters)'
    testing: 'Pest'
intent:
    - human-friendly
    - agent-friendly
    - pragmatic
---

# Laravel 11 + React + Inertia.js + Hexagonal Architecture (Merged Edition)

This skill merges pragmatic architectural boundaries with real-world Laravel conventions. Designed for both humans and AI agents.

⚠️ Start simple. Introduce abstractions only when complexity justifies them.

---

## 0. Architecture Philosophy

1. Start simple; evolve architecture when pain appears.
2. Controllers are adapters; no business logic.
3. Domain must remain framework-independent.
4. Favor readability over theoretical purity.
5. Use Laravel abstractions wisely.
6. Predictable structure benefits humans and AI.

---

## 1. When to Apply

- Beyond trivial CRUD
- Domain logic, UseCases, Repositories
- Medium/Large Laravel apps
- AI-assisted development
- Inertia + React with clear boundaries

Do not over-engineer tiny CRUD screens.

---

## 2. Project Structure

```
app/
├── Domain/
│   └── Posts/
│       ├── Entities/
│       ├── ValueObjects/
│       ├── Events/
│       ├── Exceptions/
│       └── Repositories/      # Interfaces (Ports)
├── Application/
│   └── Posts/
│       ├── UseCases/
│       ├── Commands/
│       ├── Queries/
│       └── DTOs/
├── Infrastructure/
│   ├── Persistence/
│   │   └── Eloquent/
│   │       ├── Models/
│   │       └── Repositories/
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Requests/
│   │   └── Middleware/
│   └── Events/
└── Providers/
```

resources/
├── js/
│ ├── Pages/ # Inertia page components
│ │ ├── Auth/
│ │ ├── Dashboard/
│ │ └── Posts/
│ ├── Components/ # Reusable React components
│ │ ├── Forms/
│ │ ├── Layout/
│ │ └── UI/
│ ├── Hooks/ # Custom React hooks
│ ├── Types/ # TypeScript definitions
│ └── Layouts/ # Page layouts
└── css/ # Tailwind CSS

tests/
├── Feature/ # HTTP request/response tests
├── Unit/ # UseCase and domain tests
└── Database/ # Database-specific tests

---

## 3. Rule Categories

| Priority  | Category               | Rules  | Impact   | Prefix   |
| --------- | ---------------------- | :----: | -------- | -------- |
| 0         | Anti‑Patterns          |   4    | CRITICAL | anti-    |
| 1         | Hexagonal Architecture |   4    | CRITICAL | hex-     |
| 2         | Domain Layer           |   5    | CRITICAL | domain-  |
| 3         | Application Layer      |   6    | HIGH     | app-     |
| 4         | Infrastructure Layer   |   3    | HIGH     | infra-   |
| 5         | Inertia + React        |   8    | HIGH     | inertia- |
| 6         | Security               |   5    | HIGH     | sec-     |
| 7         | Performance            |   7    | MEDIUM   | perf-    |
| 8         | Testing                |   6    | MEDIUM   | test-    |
| 9         | AI-Friendly Rules      |   2    | HIGH     | ai-      |
| **TOTAL** |                        | **50** |          |          |

---

## 4. Anti‑Patterns

- `anti_fat_controller` — Controllers with business logic, complex queries, or side effects
- `anti_god_service` — Services with too many responsibilities (>5 public methods, >200 lines)
- `anti_eloquent_in_domain` — Coupling domain entities to Eloquent models and database concerns
- `anti_service_locator` — Avoid service locator pattern, prefer dependency injection

---

## 5. Hexagonal Architecture

### hex-dependency-rule

Dependencies point inward:
Domain ← Application ← Infrastructure

### hex-ports

Interfaces live in Domain

```php
interface PostRepositoryInterface
{
    public function save(Post $post): Post;
    public function findById(int $id): ?Post;
}
```

### hex-adapters

Infrastructure implements interfaces.

### hex-usecases

One business action per UseCase.

- CreatePostUseCase
- PublishPostUseCase
- ArchivePostUseCase

---

## 6. Domain Layer

- `domain_entities` — Entities with identity, encapsulated business rules, framework-independent
- `domain_value_objects` — Immutable value objects (Email, Money, Status) with PHP 8.3 readonly classes
- `domain_events` — Domain events as POPOs dispatched from UseCases
- `domain_exceptions` — Custom domain exceptions for business rules
- `domain_repository_interfaces` — Repository interface conventions

---

## 7. Application Layer

- UseCases orchestrate domain entities, repositories, transactions
- Optional CQRS when clarifying workflows
- DTOs map domain → UI
- `app_dto_conventions` — DTO conventions for data transfer
- `app_command_query_separation` — CQRS separation of Commands and Queries
- `app_error_handling` — Error handling strategy with domain exceptions

Example:

```php
final readonly class CreatePostUseCase
{
    public function __construct(private PostRepositoryInterface $posts) {}

    public function execute(CreatePostCommand $command): Post
    {
        $post = Post::create(
            PostTitle::from($command->title),
            PostSlug::from($command->title),
            $command->body
        );
        return $this->posts->save($post);
    }
}
```

---

## 8. Infrastructure Layer

- Eloquent models live only in Infrastructure
- Repositories map Eloquent ↔ Domain
- Controllers: validate input, call ONE UseCase, return Inertia or API
- `infra_eloquent_model_conventions` — Eloquent model conventions in hexagonal architecture
- `infra_external_services` — External services adapters

---

## 9. Inertia + React

- `inertia_page_components` — Page components that receive Inertia props, separation from UI components
- `inertia_shared_data` — HandleInertiaRequests middleware for global data (auth user, flash messages)
- `inertia_form_handling` — useForm() aligned with FormRequests, validation error handling
- `inertia_lazy_props` — Inertia::lazy() and Inertia::defer() for expensive props
- `inertia_ziggy_routes` — route() helper via Ziggy, never hardcode URLs
- `inertia_typescript_props` — TypeScript/JSDoc prop typing aligned with backend
- `inertia_error_pages` — Custom error pages and error boundaries
- `inertia_data_transformation` — Data transformation for Inertia props

---

## 10. Security

- `sec_mass_assignment` — Restrictive fillable + validated(), never empty guarded in production
- `sec_authorization_gates` — Policies for models, Gates for actions, always in controller/UseCase
- `sec_raw_queries` — Avoid DB::raw and queries without binding, use parameter binding
- `sec_rate_limiting` — Rate limiting on sensitive routes (login, API, forms)
- `sec_authentication_flow` — Authentication flow with Inertia

---

## 11. Performance

- `perf_select_columns` — Use select() in heavy queries, don't load unnecessary columns
- `perf_chunking` — chunk(), chunkById(), lazy() for large datasets, never Model::all() in jobs
- `perf_pagination` — Always paginate collections in controllers, simplePaginate() vs paginate()
- `perf_query_scopes` — Reusable query scopes in models, keep queries DRY
- `perf_prevent_lazy_loading` — Model::preventLazyLoading() in production, complements explicit loading
- `perf_caching_strategy` — Caching strategy in hexagonal architecture
- `perf_queue_jobs` — Queue jobs conventions

---

## 12. Testing

- `test_feature_tests` — Feature tests as primary strategy, HTTP request/response cycles
- `test_usecase_unit` — Unit tests for UseCases with mocked repositories, verify side effects
- `test_database_strategy` — SQLite in-memory for tests, RefreshDatabase trait, factories
- `test_pest_conventions` — Pest conventions: describe/it, datasets, chained expectations
- `test_inertia_testing` — Inertia testing patterns
- `test_mocking_strategy` — Mocking strategy for hexagonal architecture

---

## 13. Tooling

- **Laravel Pint** — PHP code style fixer (PSR-12 + Laravel conventions)
- **ESLint + Prettier** — JavaScript/TypeScript code formatting and linting
- **Larastan** — Static analysis for PHP with Laravel-specific rules
- **Laravel Debugbar** — Development debugging toolbar for queries, views, routes

---

## 14. Database Conventions

- **Production:** MySQL 8.0+ or PostgreSQL 13+
- **Development/Testing:** SQLite in-memory for fast, isolated testing
- **Migrations:** Always reversible, use atomic operations
- **Seeders + Factories:** Populate test data consistently
- **Query Optimization:** Eager loading, select columns, avoid N+1 queries

## 15. AI‑Friendly Rules

- `ai_predictable_structure_and_naming` — predictable class names
- `ai_thin_entrypoints` — entrypoints orchestrate only
- `app_authorization_policies_or_usecases` — constructor injection
- `app_explicit_side_effects` — predictable folders
- `infra_explicit_loading` — no magic side effects

---

## 16. Complexity Thresholds

- Controller > 30 lines → extract UseCase
- Method > 20 lines → extract collaborator
- Query reused > 2 times → scope/repository
- Transaction across aggregates → service layer
- Duplicate validation → FormRequest

---

## 17. Decision Matrix

| Situation          | Use                      |
| ------------------ | ------------------------ |
| Simple CRUD        | Controller + FormRequest |
| Multi-entity logic | UseCase                  |
| External API       | Infrastructure service   |
| Async side effect  | Event + Listener + Queue |
| Complex queries    | Query object / repo      |

---

## 18. Evolution Path

- Small app: Controllers + FormRequests + Eloquent
- Medium: Add UseCases + Domain objects
- Large: Full ports/adapters + Domain events + Repositories

Never start with max complexity.

---

## 19. Agent Workflow

1. Design structure (no code)
2. Implement Domain
3. Implement UseCase
4. Implement Infrastructure adapters
5. Implement Controller
6. Implement Inertia page
7. Self-review against this skill

---

## 20. Core Principles Summary

1. Dependencies point inward
2. Domain is pure
3. Controllers are adapters
4. UseCases orchestrate behavior
5. Inertia = delivery mechanism
6. Optimize readability & predictability

---

## 21. Final Note

Choose the simplest solution that keeps boundaries clear.

---

## 22. Pragmatic Guardrail Rules

### hex-domain-framework-independence

Domain layer must not depend on Laravel/Eloquent.

- Keep Domain pure and lightweight
- Avoid framework helpers, ORM, request objects

### hex-controller-adapter-only

Controllers only adapt HTTP → UseCase.

- No business logic
- Map FormRequests/Query → commands/DTOs
- Return Inertia/API responses

### hex-usecase-boundary

UseCases encapsulate relevant business logic.

- Optional for trivial CRUD
- Coordinate Domain, Repositories, transactions

### hex-infrastructure-boundary

Eloquent models & external APIs live in Infrastructure.

- Adapters implement Domain interfaces
- No direct queries in UseCases/Controllers

### app-validation-at-boundary

FormRequests validate input at HTTP boundary.

- All validation before UseCase
- Avoid UseCase validation

### app-authorization-policies-or-usecases

Policies/Gates or UseCases handle authorization — never UI.

- No auth logic in React/Inertia
- Testable and predictable

### app-explicit-side-effects

Side effects explicit — events/jobs; no magic in models.

- Avoid hidden effects in models
- Use events/queued jobs

### infra-explicit-loading

Eager loading explicit — no lazy accidental loading.

- Avoid N+1 problems
- Controllers/UseCases receive ready-to-use data

### ai-predictable-structure-and-naming

Consistent names and folder structure.

- Helps AI agents reason about code

### ai-thin-entrypoints

Controllers, Jobs, Commands orchestrate only.

- Keep entrypoints lightweight
- All domain logic in UseCases
- Supports testing & AI reasoning
