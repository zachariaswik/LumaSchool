# API Design Package

We have the three following APIs:

## Frontend to Course Service

We are dealing with simple CRUD operations. So REST is fine.

### Endpoints examples:
* GET /courses
    * Retrieves a list of all courses
* POST /courses/{courseId}/enroll
    * Enrolls a student into a specific course.

## Frontend to Insight Service

We only really want to display charts whenever the page loads. So REST is fine. 

### Endpoint examples:
* GET /insights/students/{studentId}/engagement
    * Get a score representing how active a student has been
* GET /insights/predictions/churn
    * Get a list of students at risk of dropping out.  

## Course Service to Insight Service

The course service wants to tell the insight service that something has happened, this doesn't need to happen immediately, and therefore we will use a Message Queue to not overload the insight service. 

### Message Queue example:

* ***Producer***: Course Service
* ***Message Topic***: student.lesson.completed
* ***Payload Example***:

        JSON
        {
        "studentId": "std-99",
        "courseId": "crs-101",
        "lessonId": "less-4",
        "timestamp": "2025-12-20T17:00:00Z",
        "timeSpentSeconds": 1200,
        "attempts": 2
        }
* ***Insight Service Action***:
    Updates the "Engagement Score" and checks if the student is struggling based on the attempts count.


## Authentication & Authorization
We will use a JWT with a short expiration date, and a long-lived refresh token to automatically refresh the JWT token when it expires. This will help scale better, as we don't need to constantly rely on Auth Service to tell us if a user is logged in.  

We will use a Role-Based Access Control (RBAC) and embed the permissions directly in the web token.
* Student Token: scope: ["course:read", "insight:self"]
* Teacher Token: scope: ["course:write", "insight:class", "course:read"]








