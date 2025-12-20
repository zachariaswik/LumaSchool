# phase 2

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
    Parent[Parent] --> parent_FE

    %% Frontend
    subgraph Client[Frontend]
        student_FE[student]:::frontend
        teacher_FE[teacher]:::frontend
        admin_FE[admin]:::frontend
        parent_FE[parent]:::frontend
    end

    teacher_FE & student_FE & admin_FE & parent_FE--> GW
    GW@{ shape: circle, label: "Gateway"} --> AUTH & course & testsEventQueue & classroom & messaging
    %% Gateway + Services
    subgraph Internal[Internal Services]
        direction LR
        %% Main Services
        AUTH[[Auth]]:::auth --> uDB[(User Database)]:::auth
        tests[[Test]]:::course
        classroom[[Classroom]]:::course
        MLassistance[[MLassistance]]:::insights
        profile[[Profile]]:::course --> uDB
        course[[Course]]:::course

        course & profile & tests--> EventQueue:::insights@{ shape: doc} --> insights & MLassistance
        insights[[Insights]]:::insights --> iDB[(Insights DB)]:::insights

        messaging:::course --> messageDB[(messaging DB)]:::course

    

        tests & classroom & course & profile --> resultsDB[(results DB)]:::insights 

        
    end

    course --> ExternalServices
    insights --> ExternalServices
    tests --> ExternalServices
    messaging --> ExternalServices
    MLassistance --> ExternalServices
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


    
