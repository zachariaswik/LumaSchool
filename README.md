# Luma
An edtech application that informs your teaching

Luma provides data-based insights and learning assistance to support student success. Our platform optimizes the educational experience, saving time for both educators and learners.

## Project Overview

We are setting out on our mission to offer a tool for teachers around the world to simultaneously make their job easier, and give them tools to create a meaningful impact on their students.

You can find examples of some core user flows as sequence diagrams here: 
* [createQuestion](docs/diagrams/sequenceDiagrams/createQuestion.md), [generateStats](docs/diagrams/sequenceDiagrams/generateStats.md), [login](docs/diagrams/sequenceDiagrams/login.md), [studentActivityLog](docs/diagrams/sequenceDiagrams/studentActivityLog.md)


You can find all the function and non-function requirements of the Luma project here: 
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
   * Set up synchronized programming practices and CI/CD pipelines. 
   * Sets up the Insights Database.
   * Sets up relevant external services.

* Frontend
    * Handles frontend design and functionality.
* Course Service
    * Sets up the relevant external services

* Authentication Service
    * Auth and Gateway. Handles gateway config, auth service. Sets up the UserDB to handle authetication  

Once we move over to phase 1, we will separate the developers into four different teams, one for each module. 
