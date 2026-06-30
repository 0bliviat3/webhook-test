# Webhook Test Project

이 저장소는 웹훅 기반 실시간 알림 서비스 및 관련 통합 테스트용 프로젝트입니다.

## 프로젝트 개요

- **목적**: 웹훅 이벤트를 받아 다양한 채널로 알림을 전달하는 MCP(Model Context Protocol) 서버 개발 및 테스트
- **기술 스택**: Spring Boot 4.0.6, Java 21
- **주요 기능**:
  - 웹훅 엔드포인트를 통한 이벤트 수신
  - 다양한 알림 채널 연동 (Discord, Telegram, SMS 등)
  - MCP 서버를 통한 AI 에이전트 통합

## 프로젝트 구조

```
webhook-test/
├── docs/                 # 문서 파일
│   └── README.md         # 이 파일
├── src/                  # 소스 코드
│   ├── main/
│   │   ├── java/         # Java 애플리케이션 코드
│   │   └── resources/    # 설정 파일
│   └── test/             # 테스트 코드
├── pom.xml               # Maven 빌드 설정
└── README.md             # 루트 프로젝트 설명
```

## 주요 기능

### 1. 웹훅 수신
- 외부 서비스의 웹훅 이벤트를 안전하게 수신
- 검증된 페이로드 처리 및 검증 로직

### 2. 알림 전송
- 여러 채널로 알림 발송
- 메시지 템플릿 및 커스터마이징 지원

### 3. MCP 통합
- Model Context Protocol 서버 구현
- AI 에이전트와의 원활한 상호작용

## 설치 및 실행

### 필수 요구사항
- Java 21 이상
- Maven 3.9 이상

### 빌드
```bash
mvn clean package
```

### 실행
```bash
java -jar target/webhook-test-*.jar
```

### 개발 모드
```bash
mvn spring-boot:run
```

## 구성

`src/main/resources/application.yml` (또는 `.properties`) 파일에서 주요 설정을 변경할 수 있습니다:

- 서버 포트
- 웹훅 검증 키
- 알림 채널 설정

## 테스트

```bash
mvn test
```

## 브랜치 전략

- `main`: 안정화 버전
- `docs/*`: 문서 관련 변경
- `feature/*`: 새로운 기능 개발
- `fix/*`: 버그 수정

## 라이선스

이 프로젝트는 개인 용도로 개발되었습니다.
