# LumAcademy
An edtech application that informs your teaching.

We provide data-based insights and learning assistance to support student success. Our platform optimizes the educational experience, saving time for both educators and learners.

## Project Overview

We are setting out on our mission to offer a tool for teachers around the world to make their job easier, and simultaneously give them tools to create a meaningful impact on their students.

You can find examples of some core user flows as sequence diagrams here: 
* [createQuestion](docs/diagrams/sequenceDiagrams/createQuestion.md), [generateStats](docs/diagrams/sequenceDiagrams/generateStats.md), [login](docs/diagrams/sequenceDiagrams/login.md), [studentActivityLog](docs/diagrams/sequenceDiagrams/studentActivityLog.md)


You can find all the functional and non-functional requirements here: 
* [requirements](docs/requirements.md)


## Architecture 

You can find the architecture here:
* [architecture](docs/architecture.md)


## API

You can find the API design package here:
* [APIdesign](docs/APIdesign.md)


## Data Storage Model

You can find the data storage model here:
* [dataStorageModel](docs/dataStorageModel.md)


## MVP Implementation team

We will start with one small team, each person in-charge of a separate module:

* Insights Service - and tech lead,
   * Manage synchronized programming practices and CI/CD pipelines. 
   * Manage the Insights Database.
   * Manage the logic and the relevant external services.

* Frontend
    * Handles frontend design and functionality.
* Course Service
    * Manage the logic and the relevant external services.

* Authentication Service & Gateway
    *  Manage gateway configuration and the Authentication service.
    *  Manage the User Database. 

Once we move over to phase 1, we will separate the developers into four different teams, one for each module. 
