# Logic App – Alert Processing

## Workflow

Created the Logic App `logicapp-vm-incident-handler` using the Consumption plan.

The workflow uses an HTTP request trigger to receive alert payloads from the Action Group.

### Workflow actions

1. **When an HTTP request is received** – accepts the incoming alert payload using the Common Alert Schema.
2. **Compose** – extracts and formats the alert information.
3. **Send message** – sends the formatted output to the Azure Service Bus queue `vm-incidents`.

## Compose expression

Used the following expression to build the incident message:

```text
concat(
  'ALERT: ', triggerBody()?['data']?['essentials']?['alertRule'],
  ' | Severity: ', triggerBody()?['data']?['essentials']?['severity'],
  ' | Status: ', triggerBody()?['data']?['essentials']?['monitorCondition'],
  ' | Description: ', triggerBody()?['data']?['essentials']?['description']
)
```

## Action Group integration

Connected `logicapp-vm-incident-handler` to the Action Group `ag-vm-monitoring-alerts`.

Common Alert Schema was enabled for the Action Group.

## Testing

Used the Action Group Test option with a sample metric alert payload.

Verified the following:
- The Logic App received the sample payload.
- The Compose action generated the formatted alert message.
- The workflow completed successfully.
- The Service Bus send action executed successfully.

Checked the Logic App run history to confirm successful execution.

**Testing note:** This test used a sample Action Group payload. The actual CPU threshold alert was separately validated through the CPU alert history and email notification.
