---
description: Stop a running app without clearing its data or state.
---

# stopApp

Stops a running application. The `stopApp` command can stop either the app under test or a specific application identified by its `appId`.

{% hint style="warning" %}
**Android:** `stopApp` runs `am force-stop`, which puts the app in the stopped state and cancels its alarms, WorkManager jobs, push notifications, and broadcast receivers until the app is launched again. [`killApp`](killapp.md) runs `am kill` instead, which simulates process death without putting the app in the stopped state.
{% endhint %}

### Syntax

To stop the app under test, use `stopApp` with no arguments:

```yaml
- stopApp
```

If you need to stop a different application, pass an `appId`:

```yaml
- stopApp: com.mycompany.example
```
