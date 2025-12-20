# Data Storage Model

We will use Postgres to store complex relationships between students, teachers, courses and grades. 

A document store will be used to storing the information stored in courses. Each lesson can contain unique data types, from quizzes to videos, and that is easier to handle with a document store. 


## Data Schema

```mermaid
flowchart TD
    
    subgraph UserDB[userDB]
        %% Users
        Students[Student]
        Teachers[Teacher]

    end

    Students --> DataInsights & Results & Courses & Assessments

    Teachers --> Courses & Assessments
    
    subgraph InsightsDB[insightsDB]
        Courses
        DataInsights
        Results
        Assessments --> DataInsights & Results
        Results --> DataInsights
        Courses --> DataInsights
    end
```

## Data Access & Patterns

We will use Content Delivery Networks (CDN) that sit closely to the users. The classroom service should store data heavy files (like videos) in an S3 bucket and put a CDN infront of it. 

