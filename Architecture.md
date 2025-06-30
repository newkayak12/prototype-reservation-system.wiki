# Core-Architecture
## 1. 내부 구조도
```mermaid
graph LR
    
    subgraph adapter-module
        Controller
        Security
        Persistent
        JpaEntity
    end
    subgraph application-module
        InputPort
        OutputPort
        UseCase
    end
    subgraph core-module
        DomainEntity
        DomainService
    end
    subgraph shared-module
        Enumerations
        AbstractExceptions
        Utilities
    end

    Controller --use--> InputPort
    InputPort --implemented--> UseCase
    UseCase --use--> DomainService
    DomainService --use--> DomainEntity
    UseCase --use--> OutputPort
    Persistent -.-> OutputPort
    UseCase --use--> Utilities
    DomainService --use--> Utilities
    JpaEntity --> Enumerations
    DomainEntity --> Enumerations
    Persistent --contain-->JpaEntity
    AbstractExceptions --extended-->DomainService
    AbstractExceptions --extended-->UseCase
```

## 2. 지향하는 바
```mermaid
graph LR
  subgraph Adapter[Adapters]
    UI
    API
    DB
    ExternalSystem
  end

  subgraph Application[Application Core]
    PortIn[InputPort]
    PortOut[OutputPort]
    UseCase
    Domain
  end

  UI --> PortIn
  API --> PortIn
  PortIn --> UseCase
  UseCase --> PortOut
  PortOut --> DB
  PortOut --> ExternalSystem
  UseCase --> Domain
```

