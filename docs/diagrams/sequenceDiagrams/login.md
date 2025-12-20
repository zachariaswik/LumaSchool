Student login

```mermaid
sequenceDiagram
    Student ->> AuthService: Credentials
    AuthService ->> user DB: Credentials
    user DB ->> AuthService: User
    AuthService ->> Student: OK
```