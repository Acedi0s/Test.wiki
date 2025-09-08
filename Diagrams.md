# Diagrams (Mermaid)

```mermaid
graph TD;
    A[Start] --> B{Decision};
    B -->|Yes| C[Option 1];
    B -->|No| D[Option 2];

sequenceDiagram
    participant User
    participant Wiki
    User->>Wiki: Open page
    Wiki-->>User: Display content


