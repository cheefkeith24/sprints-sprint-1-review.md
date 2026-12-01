# Process flow — Sprint 1

This is a **project-planning flow**, not the user-facing product flow. The product and interview findings were not included in the request, so an actual product flow cannot yet be specified without making assumptions.

```mermaid
flowchart TD
    A[Collect interview questions and notes] --> B[Remove identifying and sensitive details]
    B --> C[Synthesize evidence and user needs]
    C --> D{Riskiest assumption validated?}
    D -- No --> E[Plan follow-up discovery]
    E --> A
    D -- Yes --> F[Define MVP and acceptance criteria]
    F --> G[Build and verify v1]
    G --> H[Deploy and add public URL]
    H --> I[Record demo and complete sprint retrospective]
```

Once the product concept is documented in `discovery/requirements.md`, replace or supplement this with the intended user's actual end-to-end flow.
