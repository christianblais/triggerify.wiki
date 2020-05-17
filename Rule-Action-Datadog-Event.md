# Rule Action Datadog Event

Emit a [Datadog](https://www.datadoghq.com/) event.

You will need to create a free Datadog account.

## Configuration

### Datadog API key

Though [Datadog integrations API section](https://shopify.datadoghq.com/account/settings#api), create a new API key. 

### Event name

Name of the event.

Example:
```
order.create
```

### Alert type

Datadog has 4 different type levels:
- Info
- Success
- Warning
- Error

[back to rules](/christianblais/triggerify/wiki/Actions)
