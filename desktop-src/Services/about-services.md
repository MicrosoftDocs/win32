---
description: The service control manager (SCM) maintains a database of installed services and driver services, and provides a unified and secure means of controlling them.
ms.assetid: a3af8340-d367-417b-9759-7282edf1d694
title: About Services
ms.topic: concept-article
ms.date: 12/14/2026
---

# About Services

The [service control manager](service-control-manager.md) (SCM) maintains a database of installed services and driver services, and provides a unified and secure means of controlling them. The database includes information on how each service or driver service should be started. It also enables system administrators to customize security requirements for each service and thereby control access to the service.

## Choosing the right background mechanism

Windows provides several mechanisms for running background work. The following table helps you choose the right one for your scenario:

| Mechanism | Best for | Lifecycle | Power impact |
|-----------|----------|-----------|--------------|
| **Windows Service** (trigger-start) | Responding to system events (device arrival, network change, domain join). Runs only when needed. | Started/stopped by SCM on trigger. | Low — idle when not triggered. |
| **Windows Service** (auto-start) | Long-running daemons that must always be available (database engines, web servers, security agents). | Runs from boot until shutdown. | Moderate — always consumes resources. |
| **Task Scheduler** (maintenance) | Periodic housekeeping (disk cleanup, log rotation, update checks). | Runs during idle + AC power. | Minimal — defers to idle periods. |
| **Task Scheduler** (event/time trigger) | One-shot or recurring jobs tied to a schedule, logon, or system event. | Created/deleted per schedule. | Low — runs briefly, then exits. |
| **Background task** (UWP/WinRT) | App-specific background work with resource quotas (tile updates, push notifications, geofencing). | Managed by the system broker. | Very low — strictly throttled by OS. |

> [!IMPORTANT]
> **Prefer trigger-start services over auto-start services.** A trigger-start service consumes zero resources until its trigger event fires. This is critical for battery life on Modern Standby devices. See [Service Trigger Events](service-trigger-events.md) for details.

> [!TIP]
> If your workload runs periodically and can tolerate scheduling delays, use [Task Scheduler automatic maintenance](../TaskSchd/task-maintenence.md) instead of a service. Maintenance tasks are deferred to idle + AC power, minimizing impact on the user and battery life.

The following types of programs use the functions provided by the SCM.



| Type                          | Description                                                                                                                                                                                                                                                                                                                               |
|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Service program               | A program that provides executable code for one or more services. Service programs use functions that connect to the SCM and send status information to the SCM.                                                                                                                                                                          |
| Service configuration program | A program that queries or modifies the services database. Service configuration programs use functions that open the database, install or delete services in the database, and query or modify the configuration and security parameters for installed services. Service configuration programs manage both services and driver services. |
| Service control program       | A program that starts and controls services and driver services. Service control programs use functions that send requests to the SCM, which carries out the request.                                                                                                                                                                     |



 

## Modern best practices

> [!IMPORTANT]
> When developing a new Windows service, follow these guidelines for isolation, security, and reliability:

| Area | Recommendation |
|------|----------------|
| **Service type** | Use `SERVICE_WIN32_OWN_PROCESS` so each service runs in its own process. This provides fault isolation, simplifies debugging, and enables per-service security policies. Use `SERVICE_WIN32_SHARE_PROCESS` only for tightly-coupled services that must share state in-process. |
| **Service account** | Apply the principle of least privilege. Prefer [LocalService](localservice-account.md) (no network credentials) or [NetworkService](networkservice-account.md) (presents machine credentials on the network) over [LocalSystem](localsystem-account.md). LocalSystem has extensive privileges and should only be used when the service requires them (for example, services that must access objects that don't grant access to lower-privilege accounts). |
| **Recovery actions** | Configure automatic recovery actions ([**ChangeServiceConfig2**](/windows/desktop/api/Winsvc/nf-winsvc-changeserviceconfig2a) with `SERVICE_CONFIG_FAILURE_ACTIONS`) so the SCM restarts your service after a crash without administrator intervention. |
| **Startup type** | Prefer [Service Trigger Events](service-trigger-events.md) so the service starts only when needed, consistent with the trigger-start guidance earlier on this page. For services required during boot, use `SERVICE_AUTO_START` without delayed auto-start. If a service must start automatically but can tolerate starting later, enable delayed auto-start via [**ChangeServiceConfig2**](/windows/desktop/api/Winsvc/nf-winsvc-changeserviceconfig2a) with `SERVICE_CONFIG_DELAYED_AUTO_START_INFO` (set `SERVICE_DELAYED_AUTO_START_INFO.fDelayedAutostart = TRUE`). Delayed services start after other auto-start services, with no guaranteed start time. |
| **Preshutdown handling** | Reserve preshutdown handling for essential cleanup that cannot finish during normal shutdown. To opt in, include `SERVICE_ACCEPT_PRESHUTDOWN` in `SERVICE_STATUS.dwControlsAccepted` when calling [**SetServiceStatus**](/windows/win32/api/winsvc/nf-winsvc-setservicestatus), and handle `SERVICE_CONTROL_PRESHUTDOWN`. If you need a different preshutdown timeout, configure it through **ChangeServiceConfig2** with `SERVICE_CONFIG_PRESHUTDOWN_INFO`. This blocks system shutdown until the service stops or its preshutdown timeout expires. See [Service Control Handler Function](service-control-handler-function.md). |

This overview discusses the following topics:

-   [Service Control Manager](service-control-manager.md)
-   [Service Programs](service-programs.md)
-   [Service Configuration Programs](service-configuration-programs.md)
-   [Service Control Programs](service-control-programs.md)
-   [Service User Accounts](service-user-accounts.md)
-   [Interactive Services](interactive-services.md)
-   [Service Security and Access Rights](service-security-and-access-rights.md)
-   [Debugging a Service](debugging-a-service.md)
-   [Service Trigger Events](service-trigger-events.md)

 

 



