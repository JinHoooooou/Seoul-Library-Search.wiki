# CLAUDE.md - 서울 공공 도서관 책 검색 서비스

## 프로젝트 개요

서울시 약 150개 공공 도서관의 도서 소장/대여 가능 여부를 통합 검색하고, 미소장 도서는 서점(교보문고, 알라딘, YES24) 정보를 제공하며, 대여중인 도서의 반납 알림을 받을 수 있는 플랫폼.

## 기술 스택

### Backend
- **Language/Framework:** Java 17+ / Spring Boot 3.5.x
- **Build:** Gradle 8.x
- **ORM:** Spring Data JPA (Hibernate)
- **DB:** PostgreSQL 14+
- **Cache:** Redis 7+ (Spring Cache + Spring Data Redis)
- **Migration:** Flyway (`src/main/resources/db/migration/`)
- **Auth:** Spring Security + JWT (Access 1h / Refresh 7d)
- **Test:** JUnit 5, Mockito, MockMvc, TestContainers
- **Logging:** SLF4J + Logback (JSON, MDC)
- **Monitoring:** Actuator + Prometheus + Grafana

### Frontend
- **Language/Framework:** TypeScript / React 18+ (Vite)
- **State:** Zustand 또는 Redux Toolkit
- **UI:** Material-UI 또는 Tailwind CSS
- **HTTP Client:** Axios
- **Routing:** React Router v6
- **Map:** Kakao Map API 또는 Naver Map API
- **Test:** React Testing Library, Cypress/Playwright

### Infra
- **Container:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **Cloud:** AWS (ECS, RDS, ElastiCache, S3, CloudFront)
- **Notification:** Firebase Cloud Messaging (Push), AWS SNS (SMS), AWS SES (Email)

## 아키텍처

3-tier 아키텍처 (Presentation - Application - Data)

```
Client (React SPA) → CDN → Load Balancer → API Server (Spring Boot, Multi-Instance)
                                              ├→ Redis (Cache)
                                              ├→ PostgreSQL (DB)
                                              ├→ External APIs (서울시 도서관, 서점, 지도)
                                              └→ Background Worker → Notification Service
```

### Backend 패키지 구조 (Clean Architecture)
```
src/main/java/com/library/
├── domain/          # 엔티티, VO, Repository 인터페이스
├── application/     # Service, UseCase, DTO
├── infrastructure/  # JPA 구현체, 외부 API 클라이언트, Config
└── presentation/    # Controller, Request/Response DTO
```

## 주요 명령어

```bash
# Backend
./gradlew bootRun          # 개발 서버 실행 (port 8080)
./gradlew test             # 테스트 실행
./gradlew bootJar          # 빌드
./gradlew flywayMigrate    # DB 마이그레이션

# Docker
docker-compose up -d       # PostgreSQL + Redis + API 실행
docker-compose down        # 종료

# Frontend
npm run dev                # 개발 서버 실행
npm run build              # 프로덕션 빌드
npm run test               # 테스트 실행
```

## 데이터베이스

6개 테이블: `users`, `books`, `libraries`, `library_books`, `notifications`, `search_history`

### 주요 관계
- `library_books` → `libraries` (FK), `books` (FK): 도서관별 도서 소장/대여 상태
- `notifications` → `users` (FK), `books` (FK), `libraries` (FK): 반납 알림 신청
- `search_history` → `users` (FK): 사용자별 검색 기록

### Flyway 네이밍
- 파일 위치: `src/main/resources/db/migration/`
- 네이밍: `V{버전}__{설명}.sql` (예: `V1__init_schema.sql`)

## API 엔드포인트

모든 API는 `/api/v1/` prefix를 사용하며 JSON 응답.

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| GET | `/books/search?q=&type=&page=&limit=` | 도서 검색 | X |
| GET | `/books/autocomplete?q=` | 검색어 자동완성 | X |
| GET | `/books/{id}` | 도서 상세 | X |
| GET | `/books/{id}/libraries` | 도서관 소장 정보 | X |
| GET | `/books/{id}/stores` | 서점 가격/재고 | X |
| GET | `/libraries?district=&lat=&lng=&radius=` | 도서관 목록 | X |
| GET | `/libraries/{id}` | 도서관 상세 | X |
| POST | `/notifications` | 알림 신청 | JWT |
| GET | `/notifications` | 내 알림 목록 | JWT |
| DELETE | `/notifications/{id}` | 알림 취소 | JWT |
| POST | `/auth/signup` | 회원가입 | X |
| POST | `/auth/login` | 로그인 | X |
| POST | `/auth/refresh` | 토큰 갱신 | Refresh Token |

## 외부 API

| API | 용도 | 갱신 주기 |
|-----|------|-----------|
| 서울시 열린데이터광장 | 도서관/도서 소장 정보 | 1시간 (배치) |
| 알라딘 Open API | 도서 가격/재고 (신간+중고) | 요청 시 (캐시 6h) |
| 교보문고 API | 도서 가격/재고 | 요청 시 (캐시 6h) |
| YES24 API | 도서 가격/재고 | 요청 시 (캐시 6h) |
| Kakao/Naver Map API | 도서관 위치, 길찾기 | 실시간 |

API 키는 `application.yml`의 `external-api` 섹션에서 관리. 절대 코드에 하드코딩하지 않을 것.

## 캐싱 전략 (Redis)

| 대상 | TTL | 캐시 키 패턴 |
|------|-----|-------------|
| 도서 검색 결과 | 1시간 | `bookSearch:{query}` |
| 자동완성 | 1시간 | `autocomplete:{query}` |
| 도서관 목록 | 24시간 | `libraries:{district}` |
| 서점 가격 | 6시간 | `stores:{isbn}` |

Spring `@Cacheable` 어노테이션 사용. 도서관 소장 정보 업데이트 시 관련 캐시 무효화.

## 코딩 컨벤션

### Backend (Java/Spring)
- Clean Architecture 레이어 간 의존성 방향: presentation → application → domain ← infrastructure
- domain 레이어는 외부 의존성 없이 순수 Java
- Entity에는 Value Object 활용 (ISBN, Email, Location 등)
- 비밀번호: `BCryptPasswordEncoder` 사용
- 로깅: `@Slf4j` 어노테이션 사용, 개인정보 로그 출력 금지
- N+1 방지: JOIN fetch 또는 `@EntityGraph` 사용
- `SELECT *` 지양, 필요한 컬럼만 조회
- 외부 API 호출 시 `WebClient` 사용 (비동기)

### Frontend (React/TypeScript)
- 컴포넌트: 함수형 컴포넌트 + Hooks
- 디렉토리: `components/`, `pages/`, `services/`, `stores/`
- API 호출: Axios 인스턴스에 인터셉터 설정 (JWT 자동 첨부, 에러 핸들링)
- 접근성: WCAG 2.1 AA 준수

## 보안 체크리스트

- HTTPS (TLS 1.2+) 필수
- SQL Injection 방지: JPA Prepared Statement
- XSS 방지: 입력값 sanitization
- CSRF 방지: CSRF 토큰
- API 키, JWT Secret 등 민감 정보는 환경 변수로만 관리
- 개인정보(이메일, 전화번호) 암호화 저장 (AES-256)

## 성능 목표

| 항목 | 목표 |
|------|------|
| API 평균 응답 시간 | < 500ms |
| 도서 검색 응답 시간 | < 3초 |
| 동시 접속자 | 500명+ |
| DB 쿼리 시간 | < 100ms |
| 대여 정보 정확도 | 98%+ |
| 알림 발송 성공률 | 99%+ |

## 프로젝트 일정 (9-Phase, 15주)

| Phase | 내용 | 기간 |
|-------|------|------|
| 1 | 프로젝트 초기 설정 | 1주 |
| 2 | Backend 도메인 & 외부 API 연동 | 2주 |
| 3 | Backend 서비스 & REST API | 2주 |
| 4 | Backend 배치, 캐싱, 보안 | 2주 |
| 5 | Frontend 기본 구조 & 공통 컴포넌트 | 1주 |
| 6 | Frontend 주요 페이지 | 2주 |
| 7 | Frontend 기능 통합 & UI/UX | 1.5주 |
| 8 | 통합 테스트 | 2주 |
| 9 | 배포 & 문서화 | 1.5주 |

총 88개 태스크 (Backend 44, Frontend 29, 공통 15). 상세 내역은 `docs/TASKS.md` 참조.

## 참조 문서

- `docs/PRD.md` - 제품 요구사항 (기능 정의, 사용자 시나리오, 우선순위)
- `docs/TRD.md` - 기술 요구사항 (아키텍처, DB 스키마, API 명세, 보안, 테스트)
- `docs/TASKS.md` - 구현 태스크 목록 (88개 태스크, Phase별 일정, 마일스톤)
- `docs/DECISION_LOG.md` - 의사결정 기록 (질의/응답 이력, 변경 이력)
