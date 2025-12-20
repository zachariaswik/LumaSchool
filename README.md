# Luma
An edtech application that informs your teaching

Luma provides data-based insights and learning assistance to support student success. Our platform optimizes the educational experience, saving time for both educators and learners.

## Project Overview

We are setting out on our mission to offer a tool for teachers around the world to simultaneously make their job easier, and give them tools to create a meaningful impact on their students.

### Core User flows
You can find the core user flows here: 
* [createQuestion](docs/diagrams/sequenceDiagrams/createQuestion.md)
* [generateStats](docs/diagrams/sequenceDiagrams/generateStats.md)
* [login](docs/diagrams/sequenceDiagrams/login.md)
* [studentActivityLog](docs/diagrams/sequenceDiagrams/studentActivityLog.md)


### Requirements

You can find all the requirements here: 
* [requirements](docs/requirements.md)


## Architecture 

### High-Level architecture Diagrams
You can find diagrams showing the architecture of the  different planned development phases here: 
* [MVP](docs/diagrams/development%20phases/MVP.md)
* [phase1](docs/diagrams/development%20phasesphase1.md)
* [phase2](docs/diagrams/development%20phasesphase2.md)

### Architectural Style Decision

The core functionally will be using a monolith for the course and insights services. Within these services, there will be calls made to microservices and stateless - specifically for generating student profiles, becausde of the CPU requirements.

### Component Breakdown

***Frontend***

The frontend creates a comfortable user experience, which allow them to create and edit courses, and to generate data-insights from the insight service.

***Course Service***

The course service integrates various external sources, which facilitates course creation, and course migration from other platforms.

***Insight Service***

The insight service use external sources to generate student reports, and handle the their storage to a postgres database.


***Auth***

The Auth service safely authenticate and give the correct authorizations to their users.



