# Laravel Hexagonal Architecture Skill

> **Laravel 11 + React 18 + Inertia.js + Pragmatic Hexagonal Architecture**  
> Optimized for clean boundaries, AI-assisted development, and real-world scalability.

[![Version](https://img.shields.io/badge/version-6.0.0-blue.svg)](https://github.com/your-repo)
[![Laravel](https://img.shields.io/badge/Laravel-11.x-red.svg)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.3+-purple.svg)](https://php.net)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 🚀 Overview

This skill provides a comprehensive, pragmatic guide for building scalable Laravel applications using **Hexagonal Architecture (Ports & Adapters)** with **Inertia.js + React 18**. Designed for both human developers and AI agents, it emphasizes clean boundaries, maintainable code, and real-world applicability.

### ✨ Key Features

- **50 Rules** across 10 categories for complete architectural guidance
- **AI-Friendly** structure with predictable naming and thin entrypoints
- **Pragmatic Approach** - start simple, evolve when complexity justifies
- **Production-Ready** patterns for performance, security, and testing
- **Laravel 11 + PHP 8.3+** optimized with modern syntax
- **Inertia.js Integration** for seamless React frontend
- **Agent Workflows** — steps for AI-assisted development

### 🎯 When to Use

- Medium to large Laravel applications
- Teams practicing Domain-Driven Design (DDD)
- Projects requiring clean separation of concerns
- AI-assisted development workflows
- Applications with complex business logic

## 📁 Project Structure

```
app/
├── Domain/           # Pure business logic (framework-independent)
│   ├── Posts/
│   │   ├── Entities/
│   │   ├── ValueObjects/
│   │   ├── Events/
│   │   ├── Exceptions/
│   │   └── Repositories/  # Repository interfaces (Ports)
├── Application/      # Use cases and orchestration
│   ├── Posts/
│   │   ├── UseCases/
│   │   ├── Commands/
│   │   ├── Queries/
│   │   └── DTOs/
├── Infrastructure/   # External concerns (adapters)
│   ├── Persistence/
│   │   ├── Eloquent/
│   │   │   ├── Models/
│   │   │   └── Repositories/ # Repository implementations
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Requests/
│   │   └── Middleware/
│   └── Events/
resources/
├── js/
│   ├── Pages/             # Inertia page components
│   ├── Components/        # Reusable React components
│   ├── Types/             # TypeScript definitions
│   └── Layouts/           # Page layouts
└── css/                    # Tailwind CSS

tests/
├── Feature/               # HTTP integration tests
├── Unit/                  # Use case and domain tests
└── Database/              # Database-specific tests
```

## 📋 Rule Categories

| Priority | Category                   | Rules | Description                    |
| -------- | -------------------------- | :---: | ------------------------------ |
| 🔴 0     | **Anti-Patterns**          |   4   | Avoid common pitfalls          |
| 🔴 1     | **Hexagonal Architecture** |   4   | Core architectural principles  |
| 🔴 2     | **Domain Layer**           |   5   | Pure business logic            |
| 🟡 3     | **Application Layer**      |   6   | Use cases and orchestration    |
| 🟡 4     | **Infrastructure Layer**   |   3   | External adapters              |
| 🟡 5     | **Inertia + React**        |   8   | Frontend integration           |
| 🟡 6     | **Security**               |   5   | Authentication & authorization |
| 🟢 7     | **Performance**            |   7   | Optimization patterns          |
| 🟢 8     | **Testing**                |   6   | Quality assurance              |
| 🟡 9     | **AI-Friendly Rules**      |   6   | Agent-assisted development     |

### 📖 Complete Rule Reference

<!-- Include your 50 rules here, merging anti-patterns, hexagonal, domain, app, infra, inertia, security, performance, testing, AI rules -->

#### Anti-Patterns (Critical)

- `anti_fat_controller`
- `anti_god_service`
- `anti_eloquent_in_domain`
- `anti_service_locator`

#### Hexagonal Architecture (Critical)

- `hex_controller_adapter_only`
- `hex_domain_framework_independence`
- `hex_infrastructure_boundary`
- `hex_usecase_boundary`

#### Domain Layer (Critical)

- `domain_entities`
- `domain_value_objects`
- `domain_events`
- `domain_exceptions`
- `domain_repository_interfaces`

#### Application Layer (High)

- `app_authorization_policies_or_usecases`
- `app_explicit_side_effects`
- `app_validation_at_boundary`
- `app_dto_conventions`
- `app_command_query_separation`
- `app_error_handling`

#### Infrastructure Layer (High)

- `infra_explicit_loading`
- `infra_eloquent_model_conventions`
- `infra_external_services`

#### Inertia + React (High)

- `inertia_page_components`
- `inertia_shared_data`
- `inertia_form_handling`
- `inertia_lazy_props`
- `inertia_ziggy_routes`
- `inertia_typescript_props`
- `inertia_error_pages`
- `inertia_data_transformation`

#### Security (High)

- `sec_mass_assignment`
- `sec_authorization_gates`
- `sec_raw_queries`
- `sec_rate_limiting`
- `sec_authentication_flow`

#### Performance (Medium)

- `perf_select_columns`
- `perf_chunking`
- `perf_pagination`
- `perf_query_scopes`
- `perf_prevent_lazy_loading`
- `perf_caching_strategy`
- `perf_queue_jobs`

#### Testing (Medium)

- `test_feature_tests`
- `test_usecase_unit`
- `test_database_strategy`
- `test_pest_conventions`
- `test_inertia_testing`
- `test_mocking_strategy`

#### AI-Friendly Rules (High)

- `ai_predictable_structure_and_naming`
- `ai_thin_entrypoints`
- `app_authorization_policies_or_usecases`
- `app_explicit_side_effects`
- `infra_explicit_loading`

## 🛠️ Getting Started

### Prerequisites

- PHP 8.3+
- Laravel 11.x
- Node.js 18+
- Composer & NPM

### Quick Setup

```bash
composer create-project laravel/laravel my-app
cd my-app

# Install Inertia & React
composer require inertiajs/inertia-laravel
npm install @inertiajs/react react react-dom
npm install @types/react @types/react-dom --save-dev

# Install testing tools
composer require pestphp/pest --dev --with-all-dependencies
composer require pestphp/pest-plugin-laravel --dev
```

### Directory Setup

Follow the [Project Structure](#-project-structure) above.

### AI Agent Integration

- Reference this skill in prompts
- Use predictable naming (`ai_predictable_structure_and_naming`)
- Keep entrypoints thin (`ai_thin_entrypoints`)
- Follow Agent Workflow: Domain → UseCase → Infrastructure → Controller → Inertia

## 📚 Usage Guide

### Start Simple

```php
class PostController extends Controller {
    public function index() {
        return Inertia::render('Posts/Index', ['posts' => Post::paginate(15)]);
    }
}
```

### Introduce Boundaries

```php
final readonly class CreatePostUseCase {
    public function __construct(private PostRepositoryInterface $posts) {}
    public function execute(CreatePostCommand $command): Post {
        $post = Post::create($command->title, $command->content);
        return $this->posts->save($post);
    }
}
```

### Full Hexagonal

```php
class Post extends Entity {
    public function publish(): void {
        if ($this->status !== 'draft') throw new PostCannotBePublishedException();
        $this->status = 'published';
        $this->publishedAt = now();
    }
}

class EloquentPostRepository implements PostRepositoryInterface {
    public function save(Post $post): Post {
        // Map domain → persistence
    }
}
```

> **For comprehensive usage strategies, including when, where, and how to apply rules, see [USAGE_GUIDE.md](USAGE_GUIDE.md)** - Detailed guides for agents, teams, and different project contexts.  
> **Para estrategias de uso completas, incluyendo cuándo, dónde y cómo aplicar reglas, ver [GUIA_DE_USO.md](GUIA_DE_USO.md)** - Guías detalladas para agentes, equipos y diferentes contextos de proyecto.

## 🎯 Decision Matrix

| Situation          | Pattern                 | Rules to Follow                                                 |
| ------------------ | ----------------------- | --------------------------------------------------------------- |
| Simple CRUD        | Controller + Eloquent   | hex_controller_adapter_only, infra_explicit_loading             |
| Business Logic     | UseCase + Repository    | hex_usecase_boundary, domain_entities                           |
| Complex Forms      | Inertia + Form Requests | inertia_form_handling, app_validation_at_boundary               |
| External APIs      | Infrastructure Adapters | infra_external_services, hex_ports                              |
| Performance Issues | Caching + Optimization  | perf_caching_strategy, perf_select_columns                      |
| Security Concerns  | Policies + Gates        | sec_authorization_gates, app_authorization_policies_or_usecases |

## 🧪 Testing Strategy

```php
test('user can create post', function () {
    $user = User::factory()->create();
    actingAs($user)->post('/posts', ['title'=>'Test','content'=>'Content'])->assertRedirect('/posts/1');
    assertDatabaseHas('posts',['title'=>'Test','user_id'=>$user->id]);
});
```

## 🔧 Tooling Recommendations

- Laravel Pint
- Larastan
- Pest
- ESLint + Prettier
- Laravel Debugbar

## 🤝 Contributing

1. Follow rules
2. Add tests
3. Update documentation
4. Use conventional commits

### Adding New Rules

- Create rule file in `rules/`
- Follow frontmatter + description + examples
- Add to category in SKILL.md
- Update README

## 📄 License

MIT License — [LICENSE](LICENSE)

## 🙏 Acknowledgments

- Laravel Community
- Hexagonal Architecture community
- Inertia.js & React ecosystems
- Contributors to clean architecture practices

---

**Ready to build scalable Laravel apps?** Start with core principles, evolve as needed, start simple, stay pragmatic. 🚀
