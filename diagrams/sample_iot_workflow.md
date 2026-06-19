# Sample IoT Workflow

```mermaid
flowchart LR
    A[Sensor] --> B[Microcontroller]
    B --> C[Local Processing / Threshold Logic]
    C --> D{Abnormal Reading?}
    D -- No --> E[Continue Monitoring]
    D -- Yes --> F[Alert Trigger]
    F --> G[Cloud / Local Dashboard]
    F --> H[SMS / App / Email Alert]
    G --> I[Maintenance Action]
    E --> A
```

## Explanation

This diagram shows a typical IoT workflow. A sensor sends readings to a microcontroller. The system checks whether readings are abnormal. If yes, it triggers an alert and stores or displays the event for action.
