# Level 2 DFD - Verify Document (3.0)

```mermaid
flowchart LR
    User[User]

    P31((3.1\nUpload PDF / QR))
    P32((3.2\nCheck Document))
    P33((3.3\nShow Result))

    D2[(D2 MongoDB Atlas)]
    D3[(D3 Files / Reports)]

    User -->|PDF / QR input| P31
    P31 -->|Document details| P32
    P32 -->|Get record| D2
    D2 -->|Stored record| P32
    P32 -->|Read PDF/file| D3
    D3 -->|File data| P32
    P32 -->|Verify status| P33
    P33 -->|VALID / TAMPERED / UNKNOWN| User
```
