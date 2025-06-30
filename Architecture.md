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
## 3. module 구조
- `adapter-module`: 컨트롤러, API, 외부 연동
- `application-module`: 실행 환경, 설정 파일
- `core-module`: 도메인 및 서비스 계층
- `shared-module`: 공통 유틸 및 설정 -> 이것 저것 담는 모듈이 되지 않도록 경계한다.
- `test-module`: 테스트에서 공통으로 사용하는 유틸리티를 모아둔다.
