# Architecture

## **Multi-module**

- Common
    - 공통 util 및 Exception
    - Modules
        - Lombok
        - JUnit
    - 하위 모듈
        - Domain, External
- Domain
    - Entity & Repository
    - Modules
        - H2
        - MySQL
        - JPA
    - 하위 모듈
        - API
- External
    - AWS  및 인증 관련 라이브러리
    - Modules
        - jwt
    - 하위 모듈
        - API
- API
    - Service & Controller
    - Module
        - Restdocs
- gradle api vs. implementation

[(Gradle dependency) api와 implementation 차이](https://jongmin92.github.io/2019/05/09/Gradle/gradle-api-vs-implementation/)

## Exception 처리

[Spring Guide - Exception 전략 - Yun Blog | 기술 블로그](https://cheese10yun.github.io/spring-guide-exception/)