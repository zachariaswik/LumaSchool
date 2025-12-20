Student enters a course

```mermaid
sequenceDiagram
    student ->>+ CourseService: JWT
    CourseService ->>+ userDB: userData
    userDB ->>- CourseService: Success
    CourseService ->>- student: Success
```
 
