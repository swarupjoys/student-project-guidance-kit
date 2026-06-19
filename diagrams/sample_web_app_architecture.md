# Sample Web App Architecture

```mermaid
flowchart LR
    A[User] --> B[Frontend UI]
    B --> C[Backend API]
    C --> D[Business Logic]
    D --> E[(Database)]
    D --> F[Notification Service]
    C --> G[Authentication]
    D --> H[Report / Dashboard Output]
    H --> B
```

## Explanation

This diagram shows a simple web application architecture. The user interacts with the frontend. The backend handles requests, applies business logic, reads/writes data, manages authentication, and returns output such as reports, notifications, or dashboard information.
