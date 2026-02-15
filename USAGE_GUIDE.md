# Advanced Usage Guide

> **Comprehensive strategies for maximizing the laravel-hexagonal-architecture skill**  
> How, when, where, and in what order to apply the rules for optimal results.

## 📋 Table of Contents

- [Understanding Usage Contexts](#understanding-usage-contexts)
- [Agent Priorities & Decision Making](#agent-priorities--decision-making)
- [Application Order & Evolution](#application-order--evolution)
- [Context-Specific Strategies](#context-specific-strategies)
- [Team Integration Patterns](#team-integration-patterns)
- [Measurement & Adaptation](#measurement--adaptation)
- [Troubleshooting Common Issues](#troubleshooting-common-issues)

## 🎯 Understanding Usage Contexts

### For Human Developers

**When:** Daily development, code reviews, architectural decisions
**How:** Use as reference guide and checklist
**Where:** IDE, documentation, team discussions
**Priority:** Follow rules by impact level (Critical → High → Medium)

### For AI Agents

**When:** Code generation, refactoring, pattern application
**How:** Reference skill in prompts, follow predictable structure
**Where:** Code completion, automated refactoring, documentation generation
**Priority:** Apply AI-friendly rules first, then domain-specific rules

### For Teams

**When:** Project planning, onboarding, standards definition
**How:** Team guidelines, code review checklists, training materials
**Where:** Wiki, style guides, CI/CD pipelines
**Priority:** Establish team consensus on rule application

## 🤖 Agent Priorities & Decision Making

### Primary Decision Framework

1. **Context Assessment** (First - 30 seconds)
    - Project size: Small (<5k LOC) → Medium (5-50k) → Large (>50k)
    - Team size: Solo → Small team (2-5) → Large team (>5)
    - Timeline: Prototype → MVP → Production → Legacy maintenance
    - Complexity: CRUD → Business logic → Domain complexity

2. **Rule Filtering** (Next - 1 minute)
    - **Critical Rules Always Apply:** Anti-patterns, Hexagonal boundaries
    - **High Rules When Applicable:** Security, Application patterns
    - **Medium Rules For Optimization:** Performance, Testing
    - **Context-Specific Rules:** Inertia for SPAs, Domain for complex business

3. **Implementation Strategy** (Then - 5+ minutes)
    - Start with structure (no code)
    - Implement Domain first
    - Add Application layer
    - Create Infrastructure adapters
    - Build presentation layer

### Agent Workflow Priorities

```
1. STRUCTURE FIRST (No code generation)
   ├── Assess project context
   ├── Choose applicable rules
   └── Design folder structure

2. DOMAIN IMPLEMENTATION (Pure business logic)
   ├── Create entities and value objects
   ├── Define domain events
   ├── Establish repository interfaces
   └── Add custom exceptions

3. APPLICATION LAYER (Orchestration)
   ├── Implement use cases
   ├── Create commands/queries
   ├── Design DTOs
   └── Handle errors

4. INFRASTRUCTURE ADAPTERS (External concerns)
   ├── Build repository implementations
   ├── Create model mappings
   ├── Implement external service adapters
   └── Set up event listeners

5. PRESENTATION LAYER (User interface)
   ├── Build controllers
   ├── Create Inertia pages
   ├── Implement forms
   └── Add error handling

6. QUALITY ASSURANCE (Testing & validation)
   ├── Write feature tests
   ├── Create unit tests
   ├── Add integration tests
   └── Validate against rules
```

## 📊 Application Order & Evolution

### Phase 1: Foundation (Weeks 1-2)

**Priority:** CRITICAL rules only
**Focus:** Prevent anti-patterns, establish boundaries

1. **Anti-Patterns** (Apply immediately)
    - `anti_fat_controller` - Keep controllers thin
    - `anti_eloquent_in_domain` - Domain purity
    - `anti_god_service` - Service boundaries

2. **Hexagonal Architecture** (Establish structure)
    - `hex_dependency_rule` - Dependency direction
    - `hex_ports` - Interface definitions
    - `hex_usecase_boundary` - Use case isolation

3. **AI-Friendly Rules** (Agent compatibility)
    - `ai_predictable_structure_and_naming` - Consistent naming
    - `ai_thin_entrypoints` - Simple interfaces

### Phase 2: Core Implementation (Weeks 3-6)

**Priority:** HIGH impact rules
**Focus:** Build working application

1. **Domain Layer** (Business foundation)
    - `domain_entities` - Core business objects
    - `domain_value_objects` - Immutable values
    - `domain_repository_interfaces` - Data contracts

2. **Application Layer** (Business orchestration)
    - `app_validation_at_boundary` - Input validation
    - `app_explicit_side_effects` - Clear side effects
    - `app_authorization_policies_or_usecases` - Access control

3. **Infrastructure Layer** (External integration)
    - `infra_explicit_loading` - Performance basics
    - `infra_eloquent_model_conventions` - Data persistence

### Phase 3: Enhancement (Weeks 7-12)

**Priority:** MEDIUM impact rules
**Focus:** Optimization and robustness

1. **Inertia + React** (Frontend integration)
    - `inertia_page_components` - Component structure
    - `inertia_form_handling` - Form patterns
    - `inertia_typescript_props` - Type safety

2. **Security** (Protection)
    - `sec_mass_assignment` - Data protection
    - `sec_authorization_gates` - Access control
    - `sec_rate_limiting` - Abuse prevention

3. **Performance** (Scalability)
    - `perf_select_columns` - Query optimization
    - `perf_pagination` - Data handling
    - `perf_caching_strategy` - Response times

### Phase 4: Production Readiness (Week 13+)

**Priority:** All remaining rules
**Focus:** Quality and maintenance

1. **Testing** (Quality assurance)
    - `test_feature_tests` - Integration coverage
    - `test_usecase_unit` - Unit isolation
    - `test_database_strategy` - Data testing

2. **Advanced Patterns** (Scalability)
    - `app_dto_conventions` - Data transfer
    - `app_command_query_separation` - CQRS patterns
    - `domain_events` - Event-driven architecture

## 🎯 Context-Specific Strategies

### New Project (Greenfield)

**When:** Starting from scratch
**Priority:** Follow evolution path
**Strategy:**

1. Begin with simple Laravel + Inertia
2. Add boundaries as complexity grows
3. Implement full hexagonal when domain complexity justifies

### Legacy Refactoring (Brownfield)

**When:** Existing Laravel application
**Priority:** Incremental adoption
**Strategy:**

1. Identify pain points (fat controllers, mixed concerns)
2. Apply anti-pattern rules first
3. Extract domain logic gradually
4. Migrate to hexagonal architecture over time

### API-Only Application

**When:** Backend API without Inertia
**Priority:** Skip Inertia rules, focus on infrastructure
**Strategy:**

1. Use all domain/application rules
2. Replace Inertia rules with API-specific patterns
3. Focus on `infra_external_services` for API responses

### Microservices Context

**When:** Part of larger distributed system
**Priority:** Domain and application focus
**Strategy:**

1. Implement full domain layer
2. Use infrastructure for external communications
3. Skip Inertia rules (different presentation layer)

### Prototyping/MVP

**When:** Quick validation, short timeline
**Priority:** Minimal viable architecture
**Strategy:**

1. Use simple Laravel patterns
2. Apply only critical anti-pattern rules
3. Defer complex architecture until validated

## 👥 Team Integration Patterns

### Code Review Checklist

**When:** Pull request reviews
**How:** Automated and manual checks
**Checklist:**

- [ ] No fat controllers (anti_fat_controller)
- [ ] Domain layer framework-independent (hex_domain_framework_independence)
- [ ] Proper authorization (app_authorization_policies_or_usecases)
- [ ] Test coverage (test_feature_tests, test_usecase_unit)
- [ ] Performance considerations (perf_select_columns, perf_pagination)

### Onboarding Process

**When:** New team members
**How:** Structured learning path
**Process:**

1. Read SKILL.md overview
2. Study project structure
3. Review 3-5 key rules per category
4. Pair programming with experienced member
5. Contribute to rule-compliant feature

### Architecture Decision Records (ADR)

**When:** Major architectural changes
**How:** Document decisions with rule references
**Template:**

```
# Architecture Decision Record

## Context
[Project context and problem]

## Decision
[Chosen approach]

## Rules Applied
- rule_category_rule_name: justification
- rule_category_rule_name: justification

## Consequences
[Trade-offs and implications]
```

## 📈 Measurement & Adaptation

### Success Metrics

**Code Quality:**

- Cyclomatic complexity < 10
- Controller methods < 30 lines
- Test coverage > 80%

**Architecture Health:**

- Domain layer changes don't affect infrastructure
- New features follow established patterns
- Code review time decreases over time

**Team Productivity:**

- Feature development time stabilizes
- Bug rate decreases
- Onboarding time for new developers

### Adaptation Triggers

**When to Relax Rules:**

- Time-critical deadlines (document exceptions)
- Legacy system constraints (gradual migration)
- Performance requirements (optimize specific areas)

**When to Strengthen Rules:**

- Team growth (more standardization needed)
- Complexity increase (stricter boundaries)
- Quality issues (additional validation)

### Continuous Improvement

**Monthly Review:**

1. Analyze rule compliance
2. Identify pain points
3. Propose rule adjustments
4. Update team guidelines

**Rule Evolution:**

- Add project-specific rules
- Modify guardrails based on experience
- Contribute improvements back to skill

## 🔧 Troubleshooting Common Issues

### "Rules Feel Too Restrictive"

**Symptom:** Team resistance to architectural constraints
**Solution:**

1. Start with pilot project
2. Show concrete benefits (maintainability, testability)
3. Allow exceptions with documentation
4. Gradually increase adoption

### "AI Agent Generates Inconsistent Code"

**Symptom:** Code doesn't follow patterns despite rules
**Solution:**

1. Use more specific prompts referencing rules
2. Provide code examples in context
3. Review and correct agent output
4. Update prompts based on patterns

### "Performance Issues with Architecture"

**Symptom:** Overhead from layers affects performance
**Solution:**

1. Profile application bottlenecks
2. Optimize infrastructure layer (caching, queries)
3. Consider breaking down large use cases
4. Use performance rules: perf_caching_strategy, perf_select_columns

### "Testing Becomes Complex"

**Symptom:** Unit tests require extensive mocking
**Solution:**

1. Focus on feature tests for critical paths
2. Use integration tests for complex interactions
3. Simplify domain objects to reduce dependencies
4. Apply test_mocking_strategy for appropriate mocking

### "Domain Layer Grows Too Large"

**Symptom:** Domain becomes bloated with business logic
**Solution:**

1. Extract bounded contexts
2. Create domain services for complex operations
3. Use domain events for cross-aggregate communication
4. Review entity responsibilities

### "Team Can't Agree on Rules"

**Symptom:** Different interpretations of rules
**Solution:**

1. Create team-specific rule interpretations
2. Document examples and anti-examples
3. Hold regular architecture discussions
4. Use ADR process for disputed decisions

## 🎯 Quick Reference

### Priority Matrix

| Context         | Primary Rules            | Secondary Rules      | Optional Rules           |
| --------------- | ------------------------ | -------------------- | ------------------------ |
| **New Project** | Anti-patterns, Hexagonal | Domain, Application  | Performance, Advanced    |
| **Legacy Code** | Anti-patterns            | Hexagonal boundaries | Domain extraction        |
| **API Backend** | Domain, Application      | Infrastructure       | Inertia rules            |
| **Prototype**   | Basic Laravel            | Anti-patterns        | All others               |
| **Enterprise**  | All rules                | Custom extensions    | Performance optimization |

### Rule Application Timeline

```
Week 1-2: Foundation (Critical rules)
├── Anti-patterns ✓
├── Hexagonal boundaries ✓
└── AI-friendly patterns ✓

Week 3-6: Core Implementation (High rules)
├── Domain layer ✓
├── Application layer ✓
└── Infrastructure basics ✓

Week 7-12: Enhancement (Medium rules)
├── Frontend integration ✓
├── Security hardening ✓
└── Performance optimization ✓

Week 13+: Production (All rules)
├── Comprehensive testing ✓
├── Advanced patterns ✓
└── Continuous improvement ✓
```

### Agent Prompt Templates

**For Code Generation:**

```
"Generate a Laravel controller following the laravel-hexagonal-architecture skill.
Apply anti_fat_controller and hex_controller_adapter_only rules.
Keep it thin and focused on HTTP adaptation."
```

**For Refactoring:**

```
"Refactor this fat controller using the laravel-hexagonal-architecture skill.
Extract business logic to use cases following hex_usecase_boundary.
Apply domain_entities for business rules."
```

**For Architecture Review:**

```
"Review this code against the laravel-hexagonal-architecture skill.
Check for violations of anti-pattern rules and boundary rules.
Suggest improvements following the evolution path."
```

Remember: **Start simple, evolve gradually, stay pragmatic.** The skill is a guide, not a rigid framework. Adapt rules to your context while maintaining clean boundaries. 🚀

---

> **Versión en español disponible:** [GUIA_DE_USO.md](GUIA_DE_USO.md) - Guía completa en español con las mismas estrategias detalladas.
