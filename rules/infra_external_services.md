---
title: External Services Adapters
impact: MEDIUM
impactDescription: Defines how to wrap external APIs and services as infrastructure adapters.
tags: [infrastructure, external-services, apis, adapters, hexagonal]
category: infrastructure
---

# External Services Adapters

**Impact: MEDIUM**

Wrap external services (APIs, payments, email) as adapters implementing domain interfaces.

## Pragmatic Guardrail

- Implement domain interfaces for external services.
- Handle failures gracefully with retries/circuit breakers.
- Use DTOs for external API responses.

## Incorrect

```php
// ❌ Direct API calls in UseCase
class SendNotificationUseCase
{
    public function execute(Notification $notification): void
    {
        Http::post('https://api.notifications.com/send', [
            'to' => $notification->email,
            'message' => $notification->message,
        ]); // ❌ Direct HTTP call
    }
}
```

## Correct

```php
// ✅ Interface in Domain
interface NotificationServiceInterface
{
    public function send(Notification $notification): void;
}

// ✅ Adapter in Infrastructure
class HttpNotificationService implements NotificationServiceInterface
{
    public function send(Notification $notification): void
    {
        try {
            Http::timeout(5)->post('https://api.notifications.com/send', [
                'to' => $notification->email->value,
                'message' => $notification->message,
            ]);
        } catch (Throwable $e) {
            Log::error('Notification failed', ['error' => $e->getMessage()]);
            throw new NotificationFailedException($notification->id);
        }
    }
}

class SendNotificationUseCase
{
    public function __construct(private NotificationServiceInterface $notifications) {}

    public function execute(Notification $notification): void
    {
        $this->notifications->send($notification);
    }
}
```

## AI Agent Guidance

1. Define interfaces in `app/Domain/{Feature}/Services/`
2. Implement adapters in `app/Infrastructure/Services/`
3. Handle timeouts, retries, and errors
4. Use dependency injection for testability

## Related Rules

- hex_ports
- hex_infrastructure_boundary
- app_error_handling

## Benefits

- Testable external dependencies
- Consistent error handling
- Easy to swap implementations
- Framework-independent service contracts
