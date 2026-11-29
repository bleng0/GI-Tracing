# Level 0 DFD

```mermaid
flowchart LR
    User[User]
    System((GI-Craft-Tracing\nSystem))
    DB[(MongoDB Atlas)]

    User -->|Login / Request| System
    System -->|Data / Result| User
    System -->|Read / Write Data| DB
    DB -->|Stored Data| System
```
