# Phase 1

```mermaid
flowchart LR
    classDef frontend fill:#25a229
    classDef insights fill:#7d25a2
    classDef course fill:#2538a2
    classDef auth fill:#a25d25


    %% Users
    Student[Student] --> student_FE
    Teacher[Teacher] --> teacher_FE
    Admin[Admin] --> admin_FE

    %% Frontend
    subgraph Client[Frontend]
        student_FE[student]:::frontend
        teacher_FE[teacher]:::frontend
        admin_FE[admin]:::frontend
    end

    teacher_FE & student_FE & admin_FE --> GW
    GW@{ shape: circle, label: "Gateway"} --> AUTH & course & insights & classroom & profile
    %% Gateway + Services
    subgraph Internal[Internal Services]
        direction LR
        %% Main Services
        AUTH[[Auth]]:::auth --> uDB[(User Database)]:::auth

        profile[[Profile]]:::course --> uDB & insights

        classroom[[Classroom]]:::course --> insights

        course[[Course]]:::course --> insights[[Insights]]:::insights
        insights --> iDB[(Insights DB)]:::insights
    end

    course --> ExternalServices
    insights --> ExternalServices
    %% External services
    subgraph ExternalServices
        direction TB
        %%H5P@{ shape: curv-trap, label: "H5P"}
        %%gclassroom@{ shape: curv-trap, label: "google classroom"}
        %%watershed@{ shape: curv-trap, label: "watershed"}
        %%explo@{ shape: curv-trap, label: "explo"}
        %%pyCaret@{ shape: curv-trap, label: "pyCaret"}
    end
    %% Legend
    subgraph Legend
        direction LR
        F_X[frontend]:::frontend
        C_X[services]:::course
        I_X[insights]:::insights
        A_X[auth]:::auth
    end


    
