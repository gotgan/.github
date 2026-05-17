# GOTGAN (곳간)

> 직접 자산군과 목표 비중을 설계하고, 보유 종목을 연결하여 한눈에 관리하는 자산 배분 포트폴리오 관리 서비스

[![App Store](https://img.shields.io/badge/App_Store-0D96F6?style=flat&logo=app-store&logoColor=white)](https://apps.apple.com/app/gotgan/6768036101)

---

## 프로젝트 소개

**GOTGAN(곳간)** 은 개인 투자자가 자신만의 자산 배분 전략을 설계하고, 흔들림 없이 유지할 수 있도록 돕는 모바일 서비스입니다.

시중 금융 앱들은 표면적인 분류 기준에만 의존합니다. 예를 들어 `KODEX 미국 S&P500`은 국내 상장이지만 실제로는 미국 지수에 노출되는 상품이지만, 기존 앱에서는 단순히 "한국 주식"으로 분류됩니다.

GOTGAN은 **사용자가 직접 정의한 자산군**에 보유 종목을 연결하여, 목표 비중과 실제 비중의 차이를 시각화하고 리밸런싱 시점을 알려줍니다.

---

## 시스템 아키텍처

```
┌──────────────────┐
│   Mobile App     │  React Native (Expo) · iOS / Android
└────────┬─────────┘
         │ HTTPS
         ▼
┌──────────────────┐
│     Gateway      │  진입점 · 인증 · 라우팅 · CORS
└────────┬─────────┘
         │
    ┌────┴────────────────────┐
    ▼                         ▼
┌──────────────┐     ┌──────────────────┐
│ user-service │     │  asset-service   │
│ 인증 · 회원  │     │ 포트폴리오 · 자산│
└──────────────┘     └──────────────────┘
```

**인프라**

- AWS EC2 + Docker Compose 기반 단일 호스트 오케스트레이션
- Nginx 리버스 프록시 + TLS
- GitHub Actions → ECR → EC2 SSH 배포 (CI/CD)
- Sentry + OpenTelemetry 기반 모니터링 / 분산 트레이싱

---

## 기술 스택

### 백엔드 (1인 개발)

| 영역 | 기술 |
|------|------|
| Language / Framework | Kotlin 2.2 · Spring Boot 4.0 · Java 21 |
| API Gateway | Spring Cloud Gateway 5.x (WebFlux) |
| DB / ORM | MySQL · Spring Data JPA · Flyway |
| 외부 통신 | Spring Cloud OpenFeign |
| 메시징 | AWS SQS (Spring Cloud AWS) |
| 캐시 | Caffeine |
| 인증 | JWT (Access + Refresh Token) |
| API 문서 | Spring REST Docs + OpenAPI 3 |
| 테스트 | JUnit 5 + MockK |
| 빌드 | Gradle Kotlin DSL · 멀티 모듈 |

### 모바일

| 영역 | 기술 |
|------|------|
| Framework | React Native 0.83 · Expo SDK 55 |
| Language | TypeScript 5.9 |
| 상태 관리 | TanStack Query 5 · Zustand 5 |
| 라우팅 | Expo Router 6 (File-based) |

---

## 기술적 의사결정

### 1. MSA 분리 기준 — 인증과 자산 도메인의 책임 분리

인증·회원 도메인(`user-service`)은 변경 빈도가 낮고 외부 의존성(Apple / Kakao OAuth)이 명확한 반면, 자산 도메인(`asset-service`)은 외부 시세 데이터 적재 등 변경이 잦고 부하 특성이 다릅니다. 두 도메인을 분리해 **변경 영향 범위를 격리**하고 향후 독립 스케일링 여지를 확보했습니다.

다만 1인 개발에서 MSA는 운영 부담이 크므로, 인프라(Docker Compose 단일 호스트) / 배포(GitHub Actions 단일 파이프라인) 측면에서는 모놀리식에 가까운 단순한 운영을 유지했습니다.

### 2. Spring Cloud Gateway — WebFlux 기반 인증 일원화

Gateway는 본질적으로 I/O 대기가 긴 컴포넌트이므로 WebFlux 기반 논블로킹 모델을 선택했습니다. Global Filter에서 JWT 검증을 수행하고 사용자 컨텍스트를 내부 헤더(`X-User-Id`, `X-User-Role`)로 변환해 전달함으로써, **내부 서비스는 인증 로직 없이 사용자 컨텍스트만 신뢰**하는 구조를 만들었습니다.

### 3. 헥사고날 아키텍처 지향 — 도메인과 인프라 분리

`core-domain`은 외부(JPA · Feign · Spring Web)에 의존하지 않고 포트(Port) 인터페이스만 정의합니다. 영속성 어댑터(`storage/db-core`)와 외부 API 어댑터(`infra/stock`, `infra/exchange-rate`)가 이를 구현해 **도메인 단위 테스트를 외부 의존성 없이** 가능하게 했습니다.

### 4. JWT Stateless 검증 + Refresh Token 설계

모바일 클라이언트가 주 대상이므로 서버 측 세션 저장소 부담을 피하고 stateless JWT를 선택했습니다. 짧은 Access Token + 긴 Refresh Token 조합으로 보안과 사용성을 양립하고, Refresh Token 재발급 시점에 회원 상태(`ACTIVE` 여부)를 확인해 탈퇴·정지 회원의 재발급을 차단했습니다.

### 5. SQS 이벤트 기반 서비스 간 결합도 제거

`user-service`가 회원가입 시 발행하는 `UserRegisteredEvent`를 `asset-service`의 SQS Listener가 수신해 가입 혜택 구독을 자동 부여합니다. 동기 REST 호출 대신 **비동기 이벤트로 서비스 간 결합도를 제거**해 가용성을 분리했습니다.

---

## 트러블슈팅

### 1. Apple Sign-In identityToken 검증 — JWKS 캐싱과 키 회전 대응

**문제** Apple 공개키 엔드포인트(`/auth/keys`)는 여러 키를 반환하며 주기적으로 회전됩니다. 매 로그인마다 Apple에 키를 요청하면 외부 API 의존도가 올라가고, 캐시 미스 시 정상 토큰도 검증 실패할 수 있었습니다.

**해결** nimbus-jose-jwt의 `JWKSource`로 JWKS를 캐싱하고, 키 회전·일시 장애에 대비해 캐시 미스 시 재조회되도록 retry를 활성화했습니다. 서명 검증 외에 `iss`(Apple), `aud`(앱 Bundle ID), 만료 시간, `sub` 존재 여부까지 다중 검증하고, 검증 로직을 `AppleIdTokenVerifier`로 분리해 Kakao OAuth와 명확히 구분했습니다.

**결과** 외부 API 호출을 최소화하면서 키 회전에 안전하게 대응하고, 회원가입/로그인 흐름을 동일한 검증 로직으로 처리할 수 있도록 추상화했습니다.

---

### 2. Spring Cloud Gateway 정적 리소스 — 응답 헤더/본문 불일치 디버깅

**문제** App Store 심사 요건으로 약관/개인정보 처리방침 페이지를 Gateway에서 직접 호스팅했는데, 배포 후 다음과 같은 모순된 응답이 관찰됐습니다.

- HTTP status: `404` / `Content-Type: application/json` / `Content-Length: 115`
- 실제 body: **6,632 byte HTML (정상 페이지)**

헤더 기준 404인데 본문은 정상 HTML이어서 클라이언트 WebView가 일관되게 처리하지 못하는 상황이었습니다.

**원인** WebFlux 환경에서 정적 리소스 핸들러와 Global `WebExceptionHandler`가 요청 처리 파이프라인에서 우선순위 충돌이 발생했습니다. 정적 리소스가 실제로 응답되었음에도 예외 핸들러가 동일 요청에 대해 404 JSON을 별도로 작성해 헤더와 본문이 서로 다른 처리기에서 작성된 것이 원인이었습니다.

**해결** 정적 리소스 응답을 `RouterFunction` 기반 명시적 라우트로 전환해 예외 핸들러가 개입할 수 없도록 차단하고, 인증 화이트리스트에 해당 경로를 명시해 인증 필터도 차단했습니다.

**배운 점** 비동기/리액티브 환경에서는 상태 코드·헤더·본문이 다른 컴포넌트에서 결정될 수 있어, 단순해 보이는 정적 리소스도 글로벌 핸들러와의 상호작용까지 고려해야 한다는 점을 확인했습니다.

---

## Developer

**Heechul Lee** — Backend Engineer (1인 개발)

백엔드 전반(Gateway · user-service · asset-service) · 모바일 클라이언트 · 인프라 / 배포 / 운영

📧 developer.gotgan@gmail.com

© 2025 gotgan
