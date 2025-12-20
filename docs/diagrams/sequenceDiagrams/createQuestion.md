Teacher creates question
```mermaid
sequenceDiagram
    Teacher ->>+ TeacherClient: QuestionCreate
    TeacherClient ->>+ CourseService: QuestionCreate
    CourseService ->>+ TeacherClient: EmptyInputFields
    TeacherClient ->>+ Teacher: EmptyInputFields
    Teacher ->>- TeacherClient: FilledInputFields
    TeacherClient ->>- CourseService: FilledInputFields
    CourseService ->>+ ClassroomDatabase: FilledInputFields
    ClassroomDatabase ->>- CourseService: DataOK
    CourseService ->>- TeacherClient: QuestionCreated
    TeacherClient ->>- Teacher: QuestionCreated
```