# Proposed System Architecture Diagram

Diagram berikut merupakan rancangan desain, bukan transkripsi gambar assessment asli.

```mermaid
flowchart LR
  M[Mobile Application] -->|HTTPS dan JSON| B[Backend Service]
  B -->|REST| C[Credit Assessment]
  B -->|REST atau Workflow| A[Approval Service]
  B -->|REST| I[Integration atau SOA Layer]
  I -->|HTTPS dan Service Auth| CB[Core Banking System]
  B --> L[Logging dan Audit]
  I --> L
  L --> K[Kibana atau Monitoring]
  J[Jenkins atau CI-CD] --> B
  J --> I
  O[OpenAPI 3.1] -.Kontrak API.-> B
```
