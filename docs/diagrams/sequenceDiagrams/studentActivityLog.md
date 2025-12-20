Student Joins classroom

```mermaid
sequenceDiagram
    student ->>+ classroomService: userData
    classroomService ->>+ AuthenicationService: userData
    AuthenicationService ->>+ userDB: userData
    userDB ->>- AuthenicationService: Success
    AuthenicationService ->>- classroomService: Success
    classroomService ->>- student: Success
```
 