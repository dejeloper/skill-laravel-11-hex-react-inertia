# Guía de Uso Avanzada

> **Estrategias completas para maximizar el skill de laravel-hexagonal-architecture**  
> Cómo, cuándo, dónde y en qué orden aplicar las reglas para resultados óptimos.

## 📋 Tabla de Contenidos

- [Entendiendo Contextos de Uso](#entendiendo-contextos-de-uso)
- [Prioridades del Agente y Toma de Decisiones](#prioridades-del-agente-y-toma-de-decisiones)
- [Orden de Aplicación y Evolución](#orden-de-aplicación-y-evolución)
- [Estrategias Específicas por Contexto](#estrategias-específicas-por-contexto)
- [Patrones de Integración en Equipos](#patrones-de-integración-en-equipos)
- [Medición y Adaptación](#medición-y-adaptación)
- [Solución de Problemas Comunes](#solución-de-problemas-comunes)

## 🎯 Entendiendo Contextos de Uso

### Para Desarrolladores Humanos

**Cuándo:** Desarrollo diario, revisiones de código, decisiones arquitectónicas
**Cómo:** Usar como guía de referencia y checklist
**Dónde:** IDE, documentación, discusiones de equipo
**Prioridad:** Seguir reglas por nivel de impacto (Crítico → Alto → Medio)

### Para Agentes de IA

**Cuándo:** Generación de código, refactorización, aplicación de patrones
**Cómo:** Referenciar el skill en prompts, seguir estructura predecible
**Dónde:** Completado de código, refactorización automatizada, generación de documentación
**Prioridad:** Aplicar reglas amigables para IA primero, luego reglas específicas del dominio

### Para Equipos

**Cuándo:** Planificación de proyectos, incorporación, definición de estándares
**Cómo:** Guías de equipo, checklists de revisión de código, materiales de capacitación
**Dónde:** Wiki, guías de estilo, pipelines de CI/CD
**Prioridad:** Establecer consenso del equipo en aplicación de reglas

## 🤖 Prioridades del Agente y Toma de Decisiones

### Framework de Decisión Primario

1. **Evaluación de Contexto** (Primero - 30 segundos)
    - Tamaño del proyecto: Pequeño (<5k LOC) → Medio (5-50k) → Grande (>50k)
    - Tamaño del equipo: Solo → Equipo pequeño (2-5) → Equipo grande (>5)
    - Timeline: Prototipo → MVP → Producción → Mantenimiento legacy
    - Complejidad: CRUD → Lógica de negocio → Complejidad de dominio

2. **Filtrado de Reglas** (Siguiente - 1 minuto)
    - **Reglas Críticas Siempre Aplican:** Anti-patrones, límites hexagonales
    - **Reglas Altas Cuando Aplicable:** Seguridad, patrones de aplicación
    - **Reglas Medias Para Optimización:** Rendimiento, testing
    - **Reglas Específicas de Contexto:** Inertia para SPAs, dominio para negocio complejo

3. **Estrategia de Implementación** (Luego - 5+ minutos)
    - Empezar con estructura (sin código)
    - Implementar dominio primero
    - Agregar capa de aplicación
    - Crear adaptadores de infraestructura
    - Construir capa de presentación

### Prioridades del Flujo de Trabajo del Agente

```
1. ESTRUCTURA PRIMERO (Sin generación de código)
   ├── Evaluar contexto del proyecto
   ├── Elegir reglas aplicables
   └── Diseñar estructura de carpetas

2. IMPLEMENTACIÓN DE DOMINIO (Lógica de negocio pura)
   ├── Crear entidades y objetos de valor
   ├── Definir eventos de dominio
   ├── Establecer interfaces de repositorio
   └── Agregar excepciones personalizadas

3. CAPA DE APLICACIÓN (Orquestación)
   ├── Implementar casos de uso
   ├── Crear comandos/consultas
   ├── Diseñar DTOs
   └── Manejar errores

4. ADAPTADORES DE INFRAESTRUCTURA (Preocupaciones externas)
   ├── Construir implementaciones de repositorio
   ├── Crear mapeos de modelos
   ├── Implementar adaptadores de servicios externos
   └── Configurar listeners de eventos

5. CAPA DE PRESENTACIÓN (Interfaz de usuario)
   ├── Construir controladores
   ├── Crear páginas Inertia
   ├── Implementar formularios
   └── Agregar manejo de errores

6. ASEGURAMIENTO DE CALIDAD (Testing y validación)
   ├── Escribir tests de características
   ├── Crear tests unitarios
   ├── Agregar tests de integración
   └── Validar contra reglas
```

## 📊 Orden de Aplicación y Evolución

### Fase 1: Fundación (Semanas 1-2)

**Prioridad:** Solo reglas CRÍTICAS
**Enfoque:** Prevenir anti-patrones, establecer límites

1. **Anti-Patrones** (Aplicar inmediatamente)
    - `anti_fat_controller` - Mantener controladores delgados
    - `anti_eloquent_in_domain` - Pureza del dominio
    - `anti_god_service` - Límites de servicio

2. **Arquitectura Hexagonal** (Establecer estructura)
    - `hex_dependency_rule` - Dirección de dependencias
    - `hex_ports` - Definiciones de interfaces
    - `hex_usecase_boundary` - Aislamiento de casos de uso

3. **Reglas Amigables para IA** (Compatibilidad con agentes)
    - `ai_predictable_structure_and_naming` - Nomenclatura consistente
    - `ai_thin_entrypoints` - Interfaces simples

### Fase 2: Implementación Core (Semanas 3-6)

**Prioridad:** Reglas de impacto ALTO
**Enfoque:** Construir aplicación funcional

1. **Capa de Dominio** (Fundación de negocio)
    - `domain_entities` - Objetos de negocio core
    - `domain_value_objects` - Valores inmutables
    - `domain_repository_interfaces` - Contratos de datos

2. **Capa de Aplicación** (Orquestación de negocio)
    - `app_validation_at_boundary` - Validación de entrada
    - `app_explicit_side_effects` - Efectos secundarios claros
    - `app_authorization_policies_or_usecases` - Control de acceso

3. **Capa de Infraestructura** (Integración externa)
    - `infra_explicit_loading` - Básicos de rendimiento
    - `infra_eloquent_model_conventions` - Persistencia de datos

### Fase 3: Mejora (Semanas 7-12)

**Prioridad:** Reglas de impacto MEDIO
**Enfoque:** Optimización y robustez

1. **Inertia + React** (Integración frontend)
    - `inertia_page_components` - Estructura de componentes
    - `inertia_form_handling` - Patrones de formularios
    - `inertia_typescript_props` - Seguridad de tipos

2. **Seguridad** (Protección)
    - `sec_mass_assignment` - Protección de datos
    - `sec_authorization_gates` - Control de acceso
    - `sec_rate_limiting` - Prevención de abuso

3. **Rendimiento** (Escalabilidad)
    - `perf_select_columns` - Optimización de consultas
    - `perf_pagination` - Manejo de datos
    - `perf_caching_strategy` - Tiempos de respuesta

### Fase 4: Preparación para Producción (Semana 13+)

**Prioridad:** Todas las reglas restantes
**Enfoque:** Calidad y mantenimiento

1. **Testing** (Aseguramiento de calidad)
    - `test_feature_tests` - Cobertura de integración
    - `test_usecase_unit` - Aislamiento unitario
    - `test_database_strategy` - Testing de datos

2. **Patrones Avanzados** (Escalabilidad)
    - `app_dto_conventions` - Transferencia de datos
    - `app_command_query_separation` - Patrones CQRS
    - `domain_events` - Arquitectura orientada a eventos

## 🎯 Estrategias Específicas por Contexto

### Proyecto Nuevo (Greenfield)

**Cuándo:** Empezar desde cero
**Prioridad:** Seguir camino de evolución
**Estrategia:**

1. Empezar con Laravel + Inertia simple
2. Agregar límites conforme crece la complejidad
3. Implementar hexagonal completo cuando la complejidad del dominio lo justifique

### Refactorización Legacy (Brownfield)

**Cuándo:** Aplicación Laravel existente
**Prioridad:** Adopción incremental
**Estrategia:**

1. Identificar puntos de dolor (controladores gordos, preocupaciones mezcladas)
2. Aplicar reglas anti-patrones primero
3. Extraer lógica de dominio gradualmente
4. Migrar a arquitectura hexagonal con el tiempo

### Aplicación Solo API

**Cuándo:** Backend API sin Inertia
**Prioridad:** Saltar reglas Inertia, enfocarse en infraestructura
**Estrategia:**

1. Usar todas las reglas de dominio/aplicación
2. Reemplazar reglas Inertia con patrones específicos de API
3. Enfocarse en `infra_external_services` para respuestas API

### Contexto de Microservicios

**Cuándo:** Parte de sistema distribuido más grande
**Prioridad:** Enfoque en dominio y aplicación
**Estrategia:**

1. Implementar capa de dominio completa
2. Usar infraestructura para comunicaciones externas
3. Saltar reglas Inertia (capa de presentación diferente)

### Prototipado/MVP

**Cuándo:** Validación rápida, timeline corto
**Prioridad:** Arquitectura mínimamente viable
**Estrategia:**

1. Usar patrones Laravel simples
2. Aplicar solo reglas anti-patrones críticas
3. Diferir arquitectura compleja hasta validar

## 👥 Patrones de Integración en Equipos

### Checklist de Revisión de Código

**Cuándo:** Revisiones de pull requests
**Cómo:** Chequeos automatizados y manuales
**Checklist:**

- [ ] No hay controladores gordos (anti_fat_controller)
- [ ] Capa de dominio independiente del framework (hex_domain_framework_independence)
- [ ] Autorización apropiada (app_authorization_policies_or_usecases)
- [ ] Cobertura de tests (test_feature_tests, test_usecase_unit)
- [ ] Consideraciones de rendimiento (perf_select_columns, perf_pagination)

### Proceso de Incorporación

**Cuándo:** Nuevos miembros del equipo
**Cómo:** Camino de aprendizaje estructurado
**Proceso:**

1. Leer overview de SKILL.md
2. Estudiar estructura del proyecto
3. Revisar 3-5 reglas clave por categoría
4. Programación en pareja con miembro experimentado
5. Contribuir a característica compliant con reglas

### Registros de Decisiones Arquitectónicas (ADR)

**Cuándo:** Cambios arquitectónicos mayores
**Cómo:** Documentar decisiones con referencias a reglas
**Template:**

```
# Registro de Decisión Arquitectónica

## Contexto
[Contexto del proyecto y problema]

## Decisión
[Enfoque elegido]

## Reglas Aplicadas
- categoria_regla_nombre: justificación
- categoria_regla_nombre: justificación

## Consecuencias
[Trade-offs e implicaciones]
```

## 📈 Medición y Adaptación

### Métricas de Éxito

**Calidad de Código:**

- Complejidad ciclomática < 10
- Métodos de controlador < 30 líneas
- Cobertura de tests > 80%

**Salud Arquitectónica:**

- Cambios en capa de dominio no afectan infraestructura
- Nuevas características siguen patrones establecidos
- Tiempo de revisión de código disminuye con el tiempo

**Productividad del Equipo:**

- Tiempo de desarrollo de características se estabiliza
- Tasa de bugs disminuye
- Tiempo de onboarding para nuevos desarrolladores

### Triggers de Adaptación

**Cuándo Relajar Reglas:**

- Deadlines críticos de tiempo (documentar excepciones)
- Restricciones de sistema legacy (migración gradual)
- Requisitos de rendimiento (optimizar áreas específicas)

**Cuándo Fortalecer Reglas:**

- Crecimiento del equipo (más estandarización necesaria)
- Aumento de complejidad (límites más estrictos)
- Problemas de calidad (validación adicional)

### Mejora Continua

**Revisión Mensual:**

1. Analizar cumplimiento de reglas
2. Identificar puntos de dolor
3. Proponer ajustes de reglas
4. Actualizar guías del equipo

**Evolución de Reglas:**

- Agregar reglas específicas del proyecto
- Modificar guardrails basados en experiencia
- Contribuir mejoras de vuelta al skill

## 🔧 Solución de Problemas Comunes

### "Las Reglas Se Sienten Demasiado Restrictivas"

**Síntoma:** Resistencia del equipo a restricciones arquitectónicas
**Solución:**

1. Empezar con proyecto piloto
2. Mostrar beneficios concretos (mantenibilidad, testeabilidad)
3. Permitir excepciones con documentación
4. Aumentar adopción gradualmente

### "El Agente de IA Genera Código Inconsistente"

**Síntoma:** Código no sigue patrones a pesar de reglas
**Solución:**

1. Usar prompts más específicos referenciando reglas
2. Proporcionar ejemplos de código en contexto
3. Revisar y corregir output del agente
4. Actualizar prompts basados en patrones

### "Problemas de Rendimiento con la Arquitectura"

**Síntoma:** Overhead de capas afecta rendimiento
**Solución:**

1. Perfilar cuellos de botella de aplicación
2. Optimizar capa de infraestructura (caching, consultas)
3. Considerar dividir casos de uso grandes
4. Usar reglas de rendimiento: perf_caching_strategy, perf_select_columns

### "El Testing Se Vuelve Complejo"

**Síntoma:** Tests unitarios requieren mocking extensivo
**Solución:**

1. Enfocarse en tests de características para caminos críticos
2. Usar tests de integración para interacciones complejas
3. Simplificar objetos de dominio para reducir dependencias
4. Aplicar test_mocking_strategy para mocking apropiado

### "La Capa de Dominio Crece Demasiado Grande"

**Síntoma:** Dominio se vuelve inflado con lógica de negocio
**Solución:**

1. Extraer contextos acotados
2. Crear servicios de dominio para operaciones complejas
3. Usar eventos de dominio para comunicación entre agregados
4. Revisar responsabilidades de entidad

### "El Equipo No Puede Acordar en las Reglas"

**Síntoma:** Diferentes interpretaciones de reglas
**Solución:**

1. Crear interpretaciones específicas del equipo de reglas
2. Documentar ejemplos y anti-ejemplos
3. Mantener discusiones arquitectónicas regulares
4. Usar proceso ADR para decisiones disputadas

## 🎯 Referencia Rápida

### Matriz de Prioridad

| Contexto           | Reglas Primarias         | Reglas Secundarias         | Reglas Opcionales           |
| ------------------ | ------------------------ | -------------------------- | --------------------------- |
| **Proyecto Nuevo** | Anti-patrones, Hexagonal | Dominio, Aplicación        | Rendimiento, Avanzado       |
| **Código Legacy**  | Anti-patrones            | Límites hexagonales        | Extracción de dominio       |
| **Backend API**    | Dominio, Aplicación      | Infraestructura            | Reglas Inertia              |
| **Prototipo**      | Laravel básico           | Anti-patrones              | Todas las demás             |
| **Empresa**        | Todas las reglas         | Extensiones personalizadas | Optimización de rendimiento |

### Timeline de Aplicación de Reglas

```
Semana 1-2: Fundación (Reglas críticas)
├── Anti-patrones ✓
├── Límites hexagonales ✓
└── Patrones amigables para IA ✓

Semana 3-6: Implementación Core (Reglas altas)
├── Capa de dominio ✓
├── Capa de aplicación ✓
└── Básicos de infraestructura ✓

Semana 7-12: Mejora (Reglas medias)
├── Integración frontend ✓
├── Fortalecimiento de seguridad ✓
└── Optimización de rendimiento ✓

Semana 13+: Producción (Todas las reglas)
├── Testing comprehensivo ✓
├── Patrones avanzados ✓
└── Mejora continua ✓
```

### Templates de Prompts para Agentes

**Para Generación de Código:**

```
"Genera un controlador Laravel siguiendo el skill laravel-hexagonal-architecture.
Aplica reglas anti_fat_controller y hex_controller_adapter_only.
Manténlo delgado y enfocado en adaptación HTTP."
```

**Para Refactorización:**

```
"Refactoriza este controlador gordo usando el skill laravel-hexagonal-architecture.
Extrae lógica de negocio a casos de uso siguiendo hex_usecase_boundary.
Aplica domain_entities para reglas de negocio."
```

**Para Revisión Arquitectónica:**

```
"Revisa este código contra el skill laravel-hexagonal-architecture.
Verifica violaciones de reglas anti-patrones y reglas de límites.
Sugiere mejoras siguiendo el camino de evolución."
```

Recuerda: **Empieza simple, evoluciona gradualmente, mantente pragmático.** El skill es una guía, no un framework rígido. Adapta reglas a tu contexto mientras mantienes límites limpios. 🚀
