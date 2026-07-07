# 이기범 | Backend / Full-stack Developer

Java Spring Boot 기반 백엔드 개발과 C#/.NET 기반 스마트팩토리 장비 연동 시스템 개발 경험을 가진 개발자입니다.  
금융권 시장 감시 모델 개선 프로젝트와 컨베이어/PLC 연동 시스템 개발을 통해 API 설계, 통신 처리, 로그 분석, 운영 이슈 대응 경험을 쌓았습니다.

---

## Tech Stack

### Backend
`Java` `Spring Boot` `Spring MVC` `Spring Security` `JPA/Hibernate` `C#` `.NET Framework`

### Frontend
`Angular` `TypeScript` `HTML` `CSS` `WPF`

### Database
`MySQL` `MSSQL` `PostgreSQL` `SQLite`

### Messaging / Infra
`RabbitMQ` `Docker` `Kubernetes` `AWS` `TeamCity` `Nolio` `Jenkins` `Autosys`

### Testing / Tools
`JUnit4/5` `Mockito` `MockMvc` `Postman` `Git` `SVN` `Jira`

---

## Featured Projects

### Issue Tracker REST API
Spring Boot 기반 이슈 관리 REST API 프로젝트입니다.

- JWT 인증 및 Refresh Token 처리
- 프로젝트 멤버 기반 권한 제어
- 이슈, 댓글, 라벨, 변경 이력 관리
- Flyway 기반 DB Migration
- Swagger/OpenAPI 문서화
- Docker Compose 실행 환경 구성
- GitHub Actions 기반 CI 구성
- JUnit, Mockito, MockMvc 기반 테스트 작성

Repository: https://github.com/KiBeomLee16/IssueTracker

---

### FICC Wash Trade Surveillance Model
금융권 시장 감시 모델 경험을 바탕으로 구현한 포트폴리오 프로젝트입니다.

- 요청 Queue 기반 모델 실행 구조 구현
- Business Date, Region, AppId 기반 데이터 처리
- Threshold 기반 Wash Trade 탐지 로직 구현
- Alert JSON 생성 및 실행 이력 저장
- Calibration 결과 비교 기능 구현
- 금융 도메인 모델 실행 흐름을 개인 프로젝트 형태로 재구성

Repository: https://github.com/KiBeomLee16/Ficc_WashModel

---

### Bank Application API
Spring Boot와 Angular 기반 은행 애플리케이션 프로젝트입니다.

- RESTful API 설계 및 구현
- Spring Security + JWT 기반 인증 처리
- Hibernate 기반 DB 연동
- 역할 기반 API 접근 제어
- Angular Frontend와 연동 가능한 API 구조 구현

Repository: https://github.com/KiBeomLee16/bankApp_backEnd

---

## Work Experience

### Gravity System
**Backend / Full-stack Developer — Smart Factory Conveyor Control System**

`C#` `.NET Framework` `WPF` `TCP/IP` `PLC Communication` `Melsec MC Protocol` `Omron FINS` `RabbitMQ` `SQL` `Log Analysis`

- C#/.NET 기반 Conveyor Simulator, Client Monitoring UI, PLC 연동 기능을 개발했습니다.
- TCP/IP 기반 PLC 통신 모듈의 연결 관리, 타임아웃 처리, 프로토콜 프레이밍, 자동 재연결/복구 로직을 구현했습니다.
- Mitsubishi Melsec 및 Omron PLC 환경과 연동하기 위한 통신 계층을 개발하고 유지보수했습니다.
- RabbitMQ 기반 Publish/Subscribe 메시징 구조를 적용하여 Server-Client 간 장비 상태 및 이벤트 데이터를 처리했습니다.
- Conveyor 상태, CST 이동, Alarm, 장비 Event를 실시간으로 표시하는 모니터링 기능을 개발했습니다.
- PLC Write/Read 흐름, ACK 매칭, Heartbeat 누락, Command Retry, 응답 지연 문제를 로그 기반으로 분석했습니다.
- Conveyor Route, Divert, Order Request, CST Tracking, Route Reply, Command Lifecycle 관련 제어 흐름을 디버깅하고 개선했습니다.
- Simulator Log, Server Log, Client Log, PLC Memory View를 교차 분석하여 현장 유사 장애 상황의 원인을 추적했습니다.
- Timestamp 기반 Trace 분석과 구조화된 Logging을 통해 통신 및 제어 로직의 디버깅 가시성을 개선했습니다.

---

### Cogent Info Tech
**Backend / Full-stack Developer — Financial Surveillance & Calibration Tool**

`Java` `Spring Boot` `Angular` `TypeScript` `MSSQL` `Stored Procedure` `JUnit` `Mockito` `Autosys` `TeamCity` `Nolio`

- Java/Spring Boot 기반 금융 시장 감시 모델 및 Calibration Tool을 개발했습니다.
- 총 7개 이상의 Java Surveillance Model을 개선하고 운영 환경에 배포했습니다.
- 사용자 지정 테스트 시나리오, Threshold 설정, Exclusion Data 처리, 결과 비교 기능을 개발했습니다.
- MSSQL Stored Procedure와 연동하여 지역별 데이터 처리 및 모델 실행 로직을 구현했습니다.
- Perl Script와 Autosys JIL 파일을 활용하여 Java 모델 자동 실행 환경을 구성했습니다.
- Spring Boot와 Angular/TypeScript 기반으로 REST API 및 화면 기능을 개발했습니다.
- Spring Security와 JWT를 활용하여 로그인 인증 및 권한 처리 기능을 구현했습니다.
- JUnit, Mockito, H2 DB, Postman 기반 테스트 및 QA 검증을 수행했습니다.
- TeamCity, Bitbucket, Nolio 기반 CI/CD 배포 및 환경 테스트를 수행했습니다.

---

## Certifications

- AWS Certified Developer – Associate
- AWS Certified Solutions Architect – Associate
