Teacher generates stats

```mermaid
sequenceDiagram
    Teacher ->>+ InsightsService: generateStudentStats
    InsightsService ->>+ Insights DB: getStudentData
    Insights DB ->>- InsightsService: studentData
    InsightsService ->> InsightsService: computeStats
    InsightsService ->>+ Insights DB: writeStudentStats
    Insights DB ->>- InsightsService: Success
    InsightsService ->>- Teacher: StudentStats
```