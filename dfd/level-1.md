# Level 1 DFD

```mermaid
flowchart LR
    User[User]

    P1((1.0\nLogin))
    P2((2.0\nView Data))
    P3((3.0\nVerify Document))
    P4((4.0\nAdmin Query))

    D1[(D1 User DB)]
    D2[(D2 MongoDB Atlas)]
    D3[(D3 Files / Reports)]

    User -->|Login details| P1
    P1 -->|Check user| D1
    D1 -->|User info| P1
    P1 -->|Login status| User

    User -->|View request| P2
    P2 -->|Get data| D2
    D2 -->|Batch / Shipment data| P2
    P2 -->|Dashboard data| User

    User -->|PDF / QR| P3
    P3 -->|Get record| D2
    D2 -->|Document record| P3
    P3 -->|Read file| D3
    D3 -->|PDF file| P3
    P3 -->|Verify result| User

    User -->|Admin request| P4
    P4 -->|Query data| D2
    D2 -->|Query result| P4
    P4 -->|Read file| D3
    D3 -->|Report / file| P4
    P4 -->|Admin result| User
```
