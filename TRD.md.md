# 서울 공공 도서관 책 검색 서비스
## Technical Requirements Document (TRD)

**버전:** 1.0  
**작성일:** 2026년 1월 29일  
**작성자:** Development Team  
**상태:** Draft

---

## 1. 개요

### 1.1 문서 목적

본 문서는 서울 공공 도서관 책 검색 서비스의 기술적 요구사항을 정의하고, 시스템 아키텍처, 기술 스택, 데이터베이스 설계, API 명세, 보안 및 성능 요구사항을 상세히 기술합니다.

### 1.2 범위

본 문서는 다음 내용을 포함합니다:

- 시스템 아키텍처 설계
- 기술 스택 선정
- 데이터베이스 스키마 설계
- API 엔드포인트 명세
- 외부 연동 시스템 (도서관 API, 서점 API)
- 보안 및 인증 방식
- 성능 및 확장성 요구사항

---

## 2. 시스템 아키텍처

### 2.1 전체 아키텍처

본 서비스는 3-tier 아키텍처를 기반으로 설계됩니다:

**Presentation Layer (프론트엔드):**
- 웹/모바일 클라이언트, React 기반 SPA (Single Page Application)

**Application Layer (백엔드):**
- RESTful API 서버, Spring Boot 3.2.x (Java 17+)

**Data Layer (데이터베이스):**
- PostgreSQL (관계형 데이터베이스), Redis (캐싱)

### 2.2 시스템 구성도

```
클라이언트 (Web/Mobile)
    ↓
CDN
    ↓
Load Balancer
    ↓
API Server (Multiple Instances)
    ├→ Application Cache (Redis)
    ├→ Database (PostgreSQL)
    ├→ External APIs (도서관, 서점)
    └→ Background Worker → Notification Service
```

**주요 컴포넌트:**
- 클라이언트 (Web/Mobile) → CDN → Load Balancer
- Load Balancer → API Server (Multiple Instances)
- API Server → Application Cache (Redis)
- API Server → Database (PostgreSQL)
- API Server → External APIs (도서관, 서점)
- Background Worker → Notification Service

### 2.3 배포 환경

**개발 환경:** 로컬 Docker 컨테이너

**스테이징 환경:** AWS EC2 / Google Cloud Run

**프로덕션 환경:** AWS ECS / Google Cloud Run, Auto-scaling 설정

---

## 3. 기술 스택 (Technology Stack)

| 분류 | 기술 | 선정 이유 |
|------|------|-----------|
| 프론트엔드 프레임워크 | React 18+ | 컴포넌트 기반 개발, 생태계 풍부 |
| 프론트엔드 상태관리 | Redux Toolkit / Zustand | 전역 상태 관리 |
| UI 라이브러리 | Material-UI / Tailwind CSS | 빠른 UI 개발 |
| 백엔드 프레임워크 | Spring Boot 3.2.x (Java 17+) | 클린 아키텍처, 풍부한 생태계, 엔터프라이즈 안정성 |
| 데이터베이스 | PostgreSQL 14+ | 관계형 데이터 구조, 안정성 |
| 캐싱 | Redis 7+ | 빠른 조회 성능, 세션 관리 |
| 인증 | Spring Security + JWT | Stateless 인증, RBAC 지원 |
| 알림 서비스 | Firebase Cloud Messaging / AWS SNS | 푸시 알림, SMS, 이메일 |
| 지도 서비스 | Kakao Map API / Naver Map API | 한국 지도 데이터 정확성 |
| 배포/호스팅 | AWS / Google Cloud Platform | 클라우드 인프라, Auto-scaling |
| CI/CD | GitHub Actions / GitLab CI | 자동화된 배포 파이프라인 |

---

## 4. 데이터베이스 설계

### 4.1 ERD (Entity Relationship Diagram) 개요

**주요 엔티티:**
- **users**: 사용자 정보
- **books**: 도서 정보 (메타데이터)
- **libraries**: 도서관 정보
- **library_books**: 도서관별 도서 소장 정보
- **notifications**: 알림 신청 정보
- **search_history**: 검색 히스토리

### 4.2 테이블 스키마

#### 4.2.1 users 테이블
사용자 계정 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|-------------|----------|------|
| user_id | SERIAL | PK | 사용자 고유 ID |
| email | VARCHAR(255) | UNIQUE, NOT NULL | 이메일 (로그인 ID) |
| password_hash | VARCHAR(255) | NOT NULL | 암호화된 비밀번호 |
| name | VARCHAR(100) | | 사용자 이름 |
| phone | VARCHAR(20) | | 전화번호 (SMS 알림용) |
| created_at | TIMESTAMP | DEFAULT NOW() | 계정 생성일 |

#### 4.2.2 books 테이블
도서 메타데이터를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|-------------|----------|------|
| book_id | SERIAL | PK | 도서 고유 ID |
| isbn | VARCHAR(13) | UNIQUE | ISBN-13 |
| title | VARCHAR(500) | NOT NULL | 도서명 |
| author | VARCHAR(255) | | 저자 |
| publisher | VARCHAR(255) | | 출판사 |
| published_date | DATE | | 출판일 |
| cover_image_url | TEXT | | 표지 이미지 URL |
| description | TEXT | | 도서 설명 |

#### 4.2.3 libraries 테이블
서울시 공공 도서관 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|-------------|----------|------|
| library_id | SERIAL | PK | 도서관 고유 ID |
| name | VARCHAR(255) | NOT NULL | 도서관명 |
| address | TEXT | | 주소 |
| phone | VARCHAR(20) | | 전화번호 |
| latitude | DECIMAL(10, 8) | | 위도 |
| longitude | DECIMAL(11, 8) | | 경도 |
| operating_hours | TEXT | | 운영시간 (JSON) |

#### 4.2.4 library_books 테이블
도서관별 도서 소장 및 대여 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|-------------|----------|------|
| library_book_id | SERIAL | PK | 고유 ID |
| library_id | INTEGER | FK | 도서관 ID (외래키) |
| book_id | INTEGER | FK | 도서 ID (외래키) |
| status | VARCHAR(20) | | 대여 상태 (available/checked_out) |
| due_date | DATE | | 반납 예정일 (대여중인 경우) |
| updated_at | TIMESTAMP | DEFAULT NOW() | 정보 갱신 시간 |

**외래키 제약조건:**
```sql
FOREIGN KEY (library_id) REFERENCES libraries(library_id)
FOREIGN KEY (book_id) REFERENCES books(book_id)
```

#### 4.2.5 notifications 테이블
사용자의 알림 신청 정보를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|-------------|----------|------|
| notification_id | SERIAL | PK | 알림 고유 ID |
| user_id | INTEGER | FK | 사용자 ID (외래키) |
| book_id | INTEGER | FK | 도서 ID (외래키) |
| library_id | INTEGER | FK | 도서관 ID (외래키) |
| notification_type | VARCHAR(20) | | 알림 방식 (push/email/sms) |
| is_sent | BOOLEAN | DEFAULT FALSE | 알림 발송 여부 |

**외래키 제약조건:**
```sql
FOREIGN KEY (user_id) REFERENCES users(user_id)
FOREIGN KEY (book_id) REFERENCES books(book_id)
FOREIGN KEY (library_id) REFERENCES libraries(library_id)
```

#### 4.2.6 search_history 테이블
사용자의 검색 히스토리를 저장합니다.

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
|--------|-------------|----------|------|
| search_id | SERIAL | PK | 검색 고유 ID |
| user_id | INTEGER | FK | 사용자 ID (외래키) |
| query | VARCHAR(500) | NOT NULL | 검색어 |
| search_type | VARCHAR(20) | | 검색 타입 (title/author/isbn) |
| searched_at | TIMESTAMP | DEFAULT NOW() | 검색 시간 |

---

## 5. API 명세 (API Specification)

### 5.1 RESTful API 설계 원칙

- HTTP 메서드 사용: GET (조회), POST (생성), PUT/PATCH (수정), DELETE (삭제)
- URL은 명사형으로 구성, 계층 구조 반영
- 응답은 JSON 형식
- HTTP 상태 코드 표준 준수 (200, 201, 400, 401, 404, 500 등)
- API 버전 관리: /api/v1/...

### 5.2 주요 API 엔드포인트

#### 5.2.1 도서 검색

| 항목 | 내용 |
|------|------|
| **Endpoint** | `GET /api/v1/books/search` |
| **설명** | 도서명, 저자명 등으로 도서 검색 |
| **Query Parameters** | `q` (검색어), `type` (검색 타입: title/author/isbn), `page`, `limit` |
| **Request 예시** | `GET /api/v1/books/search?q=해리포터&type=title&page=1&limit=10` |
| **Response (200)** | `{ "books": [...], "total": 42, "page": 1 }` |
| **Error (400)** | `{ "error": "Invalid query parameter" }` |

**Response Body 예시:**
```json
{
  "books": [
    {
      "book_id": 1,
      "isbn": "9788932917245",
      "title": "해리 포터와 마법사의 돌",
      "author": "J.K. 롤링",
      "publisher": "문학수첩",
      "cover_image_url": "https://...",
      "description": "..."
    }
  ],
  "total": 42,
  "page": 1,
  "limit": 10
}
```

#### 5.2.2 도서 상세 조회

| 항목 | 내용 |
|------|------|
| **Endpoint** | `GET /api/v1/books/:bookId` |
| **설명** | 특정 도서의 상세 정보 조회 |
| **Path Parameters** | `bookId` (도서 ID) |
| **Response (200)** | `{ "book_id": 1, "title": "...", "author": "...", ... }` |
| **Error (404)** | `{ "error": "Book not found" }` |

**Response Body 예시:**
```json
{
  "book_id": 1,
  "isbn": "9788932917245",
  "title": "해리 포터와 마법사의 돌",
  "author": "J.K. 롤링",
  "publisher": "문학수첩",
  "published_date": "1999-12-01",
  "cover_image_url": "https://...",
  "description": "11살 생일을 맞은 해리 포터..."
}
```

#### 5.2.3 도서관 소장 정보 조회

| 항목 | 내용 |
|------|------|
| **Endpoint** | `GET /api/v1/books/:bookId/libraries` |
| **설명** | 특정 도서를 소장한 도서관 목록 및 대여 가능 여부 조회 |
| **Path Parameters** | `bookId` (도서 ID) |
| **Response (200)** | `{ "libraries": [{ "library_id": 1, "name": "...", "status": "available", ... }] }` |
| **Error (404)** | `{ "error": "Book not found" }` |

**Response Body 예시:**
```json
{
  "libraries": [
    {
      "library_id": 1,
      "name": "서울시립 강남도서관",
      "address": "서울특별시 강남구...",
      "phone": "02-1234-5678",
      "latitude": 37.1234,
      "longitude": 127.5678,
      "status": "available",
      "due_date": null,
      "distance": 2.3
    },
    {
      "library_id": 2,
      "name": "서울시립 서초도서관",
      "address": "서울특별시 서초구...",
      "phone": "02-2345-6789",
      "latitude": 37.2345,
      "longitude": 127.6789,
      "status": "checked_out",
      "due_date": "2026-02-15",
      "distance": 3.7
    }
  ],
  "total": 2
}
```

#### 5.2.4 도서관 목록 조회

| 항목 | 내용 |
|------|------|
| **Endpoint** | `GET /api/v1/libraries` |
| **설명** | 서울시 공공 도서관 목록 조회 |
| **Query Parameters** | `district` (자치구), `lat` (위도), `lng` (경도), `radius` (반경, km) |
| **Response (200)** | `{ "libraries": [...], "total": 150 }` |
| **Error (400)** | `{ "error": "Invalid parameters" }` |

**Request 예시:**
```
GET /api/v1/libraries?district=강남구
GET /api/v1/libraries?lat=37.1234&lng=127.5678&radius=5
```

**Response Body 예시:**
```json
{
  "libraries": [
    {
      "library_id": 1,
      "name": "서울시립 강남도서관",
      "address": "서울특별시 강남구...",
      "phone": "02-1234-5678",
      "latitude": 37.1234,
      "longitude": 127.5678,
      "operating_hours": {
        "weekday": "09:00-22:00",
        "weekend": "09:00-18:00"
      },
      "distance": 2.3
    }
  ],
  "total": 150
}
```

#### 5.2.5 알림 신청

| 항목 | 내용 |
|------|------|
| **Endpoint** | `POST /api/v1/notifications` |
| **설명** | 도서 반납 알림 신청 |
| **Request Body** | `{ "book_id": 1, "library_id": 5, "notification_type": "push" }` |
| **Headers** | `Authorization: Bearer <JWT_TOKEN>` |
| **Response (201)** | `{ "notification_id": 123, "message": "Notification created" }` |
| **Error (401)** | `{ "error": "Unauthorized" }` |

**Request Body 예시:**
```json
{
  "book_id": 1,
  "library_id": 5,
  "notification_type": "push"
}
```

**Response Body 예시:**
```json
{
  "notification_id": 123,
  "book_id": 1,
  "library_id": 5,
  "notification_type": "push",
  "is_sent": false,
  "created_at": "2026-01-29T12:34:56Z",
  "message": "Notification created successfully"
}
```

#### 5.2.6 사용자 알림 목록 조회

| 항목 | 내용 |
|------|------|
| **Endpoint** | `GET /api/v1/notifications` |
| **설명** | 사용자의 알림 신청 목록 조회 |
| **Headers** | `Authorization: Bearer <JWT_TOKEN>` |
| **Response (200)** | `{ "notifications": [...] }` |
| **Error (401)** | `{ "error": "Unauthorized" }` |

#### 5.2.7 알림 삭제

| 항목 | 내용 |
|------|------|
| **Endpoint** | `DELETE /api/v1/notifications/:notificationId` |
| **설명** | 알림 신청 취소 |
| **Path Parameters** | `notificationId` (알림 ID) |
| **Headers** | `Authorization: Bearer <JWT_TOKEN>` |
| **Response (200)** | `{ "message": "Notification deleted" }` |
| **Error (404)** | `{ "error": "Notification not found" }` |

#### 5.2.8 서점 정보 조회

| 항목 | 내용 |
|------|------|
| **Endpoint** | `GET /api/v1/books/:bookId/stores` |
| **설명** | 일반 서점의 도서 가격 및 재고 정보 조회 |
| **Path Parameters** | `bookId` (도서 ID) 또는 `isbn` (Query Parameter) |
| **Response (200)** | `{ "stores": [...] }` |

**Response Body 예시:**
```json
{
  "stores": [
    {
      "store_name": "교보문고",
      "price": 12000,
      "stock_status": "in_stock",
      "url": "https://www.kyobobook.co.kr/..."
    },
    {
      "store_name": "알라딘",
      "price": 10800,
      "used_price": 7000,
      "stock_status": "in_stock",
      "url": "https://www.aladin.co.kr/..."
    },
    {
      "store_name": "YES24",
      "price": 11500,
      "stock_status": "in_stock",
      "url": "https://www.yes24.com/..."
    }
  ]
}
```

---

## 6. 외부 연동 (External Integration)

### 6.1 서울시 공공 도서관 API

**API 제공처:** 서울시 열린데이터광장 (https://data.seoul.go.kr)

**주요 기능:**
- 도서 소장 정보 조회
- 대여 가능 여부 확인
- 도서관 정보 조회

**API 키 관리:** 환경 변수로 관리, .env 파일에 저장 (보안)

**데이터 갱신 주기:** 1시간 간격으로 배치 작업 실행 (Cron Job / Cloud Scheduler)

**API 호출 예시:**
```java
WebClient webClient = WebClient.create("https://openapi.seoul.go.kr:8088");

Mono<LibraryBookResponse> response = webClient.get()
    .uri("/{apiKey}/json/LibraryBookInfo/1/100/{query}", apiKey, "해리포터")
    .retrieve()
    .bodyToMono(LibraryBookResponse.class);
```

### 6.2 서점 API

**연동 서점:**
- 교보문고 API
- 알라딘 API (오픈 API)
- YES24 API (가능 시)

**주요 기능:**
- ISBN 기반 도서 검색
- 가격 및 재고 정보 조회
- 구매 페이지 링크 제공

**API 호출 제한:** 각 서점 API의 호출 제한(Rate Limit) 준수, 캐싱 전략 활용

**알라딘 API 예시:**
```java
Mono<AladinResponse> response = webClient.get()
    .uri(uriBuilder -> uriBuilder
        .path("/ttb/api/ItemLookUp.aspx")
        .queryParam("ttbkey", ttbKey)
        .queryParam("itemIdType", "ISBN")
        .queryParam("ItemId", isbn)
        .queryParam("output", "js")
        .build())
    .retrieve()
    .bodyToMono(AladinResponse.class);
```

### 6.3 지도 API

**사용 API:** 카카오 맵 API 또는 네이버 지도 API

**주요 기능:**
- 도서관 위치 지도 표시
- 사용자 현재 위치 기반 거리 계산
- 길찾기 연동

**Kakao Map API 예시:**
```javascript
const map = new kakao.maps.Map(container, {
  center: new kakao.maps.LatLng(37.1234, 127.5678),
  level: 3
});

const marker = new kakao.maps.Marker({
  position: new kakao.maps.LatLng(37.1234, 127.5678)
});
```

### 6.4 알림 서비스

**사용 서비스:** Firebase Cloud Messaging (푸시 알림), AWS SNS (SMS/이메일)

**주요 기능:**
- 푸시 알림 발송
- SMS 발송
- 이메일 발송

**FCM 푸시 알림 예시:**
```java
Message message = Message.builder()
    .setNotification(Notification.builder()
        .setTitle("도서 반납 알림")
        .setBody("해리 포터와 마법사의 돌이 반납되었습니다!")
        .build())
    .setToken(registrationToken)
    .build();

FirebaseMessaging.getInstance().send(message);
```

---

## 7. 보안 및 인증 (Security & Authentication)

### 7.1 사용자 인증

**인증 방식:** JWT (JSON Web Token) 기반 인증

**인증 플로우:**
1. 사용자 로그인 → 서버에서 JWT 발급
2. 클라이언트는 매 요청마다 JWT를 Header에 포함 (`Authorization: Bearer <token>`)
3. 서버는 JWT 유효성 검증 후 요청 처리

**토큰 만료 시간:**
- Access Token: 1시간
- Refresh Token: 7일

**JWT Payload 예시:**
```json
{
  "user_id": 123,
  "email": "user@example.com",
  "iat": 1706515200,
  "exp": 1706518800
}
```

### 7.2 비밀번호 관리

**암호화 방식:** BCryptPasswordEncoder (Spring Security)

**비밀번호 정책:** 최소 8자 이상, 영문/숫자/특수문자 조합

**구현 예시:**
```java
BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();

// 비밀번호 해싱
String hash = encoder.encode(plainPassword);

// 비밀번호 검증
boolean isValid = encoder.matches(plainPassword, hash);
```

### 7.3 데이터 보안

- **HTTPS 프로토콜 사용** (TLS 1.2 이상)
- **SQL Injection 방지**: Prepared Statement 사용
- **XSS 방지**: 입력값 검증 및 sanitization
- **CSRF 방지**: CSRF 토큰 사용
- **API 키 및 민감 정보**: 환경 변수로 관리, 코드 저장소에 미포함

**환경 변수 관리 예시 (.env):**
```
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
JWT_SECRET=your-super-secret-key-here
SEOUL_API_KEY=seoul-library-api-key
```

### 7.4 개인정보 보호

- 개인정보 수집 최소화 (이메일, 전화번호만 수집)
- 개인정보 처리방침 명시
- 사용자 동의 하에 알림 서비스 제공
- 개인정보 암호화 저장 (이메일, 전화번호)

---

## 8. 성능 및 확장성 (Performance & Scalability)

### 8.1 성능 요구사항

| 항목 | 목표치 |
|------|--------|
| API 응답 시간 (평균) | < 500ms |
| 도서 검색 응답 시간 | < 3초 |
| 동시 접속자 수 | 500명 이상 |
| 데이터베이스 쿼리 시간 | < 100ms |

### 8.2 캐싱 전략

**캐싱 대상:**
- 도서 검색 결과 (Redis, TTL 1시간)
- 도서관 목록 정보 (Redis, TTL 24시간)
- 서점 가격 정보 (Redis, TTL 6시간)

**캐시 무효화:** 도서관 소장 정보 업데이트 시 관련 캐시 삭제

**Spring Cache + Redis 구현 예시:**
```java
@Cacheable(value = "bookSearch", key = "#query", unless = "#result == null")
public List<BookDto> searchBooks(String query) {
    return bookRepository.findByTitleContaining(query)
        .stream()
        .map(BookDto::from)
        .toList();
}

// application.yml 캐시 설정
// spring.cache.type: redis
// spring.cache.redis.time-to-live: 3600000
```

### 8.3 데이터베이스 최적화

**인덱스 설정:**
```sql
CREATE INDEX idx_books_isbn ON books(isbn);
CREATE INDEX idx_books_title ON books(title);
CREATE INDEX idx_library_books_library_id ON library_books(library_id);
CREATE INDEX idx_library_books_book_id ON library_books(book_id);
CREATE INDEX idx_notifications_user_id ON notifications(user_id);
```

**쿼리 최적화:**
- N+1 문제 방지 (JOIN 사용)
- 불필요한 컬럼 조회 최소화 (SELECT * 지양)

**커넥션 풀 관리:** 최대 연결 수 50

**쿼리 예시:**
```sql
-- 효율적인 JOIN 쿼리
SELECT 
  b.book_id, b.title, b.author,
  l.library_id, l.name, l.address,
  lb.status, lb.due_date
FROM books b
JOIN library_books lb ON b.book_id = lb.book_id
JOIN libraries l ON lb.library_id = l.library_id
WHERE b.isbn = '9788932917245'
  AND lb.status = 'available';
```

### 8.4 확장성 전략

- **Horizontal Scaling**: API 서버 다중 인스턴스 운영 (Load Balancer)
- **Database Read Replica**: 읽기 트래픽 분산
- **Auto-scaling**: CPU 사용률 70% 이상 시 자동 확장
- **CDN 활용**: 정적 파일 (이미지, CSS, JS) 배포

**Auto-scaling 정책 예시 (AWS ECS):**
```yaml
scalingPolicy:
  targetValue: 70.0
  scaleInCooldown: 300
  scaleOutCooldown: 60
  predefinedMetricType: ECSServiceAverageCPUUtilization
```

---

## 9. 모니터링 및 로깅 (Monitoring & Logging)

### 9.1 애플리케이션 모니터링

**도구:** Prometheus + Grafana 또는 AWS CloudWatch

**모니터링 지표:**
- API 응답 시간
- HTTP 상태 코드 분포 (2xx, 4xx, 5xx)
- CPU, 메모리 사용률
- 데이터베이스 연결 수
- 캐시 히트율

**Grafana 대시보드 구성:**
- API 응답 시간 그래프
- 요청 수 및 에러율
- 시스템 리소스 사용률
- 데이터베이스 성능 지표

### 9.2 로깅

**로그 레벨:** DEBUG, INFO, WARNING, ERROR, CRITICAL

**로그 저장:** 파일 기반 로깅 + 중앙 로그 관리 시스템 (ELK Stack 또는 CloudWatch Logs)

**로그 내용:**
- API 요청/응답 로그
- 에러 로그 (스택 트레이스 포함)
- 외부 API 호출 로그
- 사용자 활동 로그 (개인정보 제외)

**로깅 구현 예시 (SLF4J + Logback):**
```java
@Slf4j
@RestController
public class BookController {

    @GetMapping("/api/v1/books/search")
    public ResponseEntity<BookSearchResponse> search(@RequestParam String q) {
        log.info("API request received - method: GET, path: /api/v1/books/search, query: {}", q);
        // ...
    }
}
```

### 9.3 알림 및 경고

**경고 조건:**
- API 응답 시간이 3초 초과 시 경고
- 5xx 에러율이 5% 초과 시 경고
- CPU 사용률 90% 초과 시 경고
- 데이터베이스 연결 실패 시 즉시 알림

**알림 채널:** 이메일, Slack

---

## 10. 테스트 전략 (Testing Strategy)

### 10.1 단위 테스트 (Unit Test)

**도구:** JUnit 5, Mockito

**테스트 커버리지:** 80% 이상

**테스트 범위:** 비즈니스 로직, 유틸리티 함수

**JUnit 5 테스트 예시:**
```java
@ExtendWith(MockitoExtension.class)
class BookSearchServiceTest {

    @Mock
    private BookRepository bookRepository;

    @InjectMocks
    private BookSearchService bookSearchService;

    @Test
    void shouldReturnBooksMatchingQuery() {
        // given
        when(bookRepository.findByTitleContaining("harry potter"))
            .thenReturn(List.of(new Book("해리 포터와 마법사의 돌")));

        // when
        var result = bookSearchService.search("harry potter");

        // then
        assertThat(result.getBooks()).hasSize(1);
        assertThat(result.getBooks().get(0).getTitle()).contains("해리");
    }
}
```

### 10.2 통합 테스트 (Integration Test)

**도구:** MockMvc, TestContainers, SpringBootTest

**테스트 범위:** API 엔드포인트, 데이터베이스 연동, 외부 API 연동

**MockMvc 테스트 예시:**
```java
@SpringBootTest
@AutoConfigureMockMvc
class BookControllerIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void shouldReturn200WithSearchResults() throws Exception {
        mockMvc.perform(get("/api/v1/books/search")
                .param("q", "harry potter")
                .param("type", "title"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.books").isArray());
    }
}
```

### 10.3 E2E 테스트 (End-to-End Test)

**도구:** Cypress, Playwright

**테스트 시나리오:** 사용자 시나리오 기반 (검색, 알림 신청 등)

**Cypress 테스트 예시:**
```javascript
describe('Book Search Flow', () => {
  it('should search for a book and view details', () => {
    cy.visit('/');
    cy.get('[data-testid="search-input"]').type('해리 포터');
    cy.get('[data-testid="search-button"]').click();
    cy.get('[data-testid="book-result"]').first().click();
    cy.url().should('include', '/books/');
  });
});
```

### 10.4 성능 테스트

**도구:** Apache JMeter, k6

**테스트 시나리오:** 동시 접속자 500명, API 응답 시간 측정

**k6 테스트 스크립트 예시:**
```javascript
import http from 'k6/http';
import { check } from 'k6';

export let options = {
  vus: 500,
  duration: '5m',
};

export default function () {
  let res = http.get('https://api.example.com/books/search?q=test');
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 3s': (r) => r.timings.duration < 3000,
  });
}
```

---

## 11. 배포 전략 (Deployment Strategy)

### 11.1 CI/CD 파이프라인

**도구:** GitHub Actions 또는 GitLab CI/CD

**파이프라인 단계:**
1. Code Push → GitHub
2. Automated Tests (Unit, Integration)
3. Build Docker Image
4. Push to Container Registry
5. Deploy to Staging Environment
6. E2E Tests on Staging
7. Deploy to Production (Manual Approval)

**GitHub Actions 워크플로우 예시:**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
      - name: Run tests
        run: ./gradlew test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build with Gradle
        run: ./gradlew bootJar
      - name: Build Docker image
        run: docker build -t myapp:latest .
      - name: Push to registry
        run: docker push myapp:latest

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        run: kubectl apply -f k8s/
```

### 11.2 배포 방식

**전략:** Blue-Green Deployment 또는 Rolling Update

**장점:** 무중단 배포, 롤백 용이

**Blue-Green Deployment 흐름:**
1. 현재 운영 중인 환경 (Blue)
2. 새 버전을 별도 환경에 배포 (Green)
3. Green 환경 테스트
4. 트래픽을 Green으로 전환
5. 문제 발생 시 Blue로 즉시 롤백

### 11.3 롤백 전략

- 배포 후 에러율 모니터링
- 5xx 에러 급증 시 자동 롤백
- 이전 버전 Docker 이미지 보관 (최근 3개 버전)

**자동 롤백 스크립트 예시:**
```bash
#!/bin/bash
ERROR_RATE=$(curl -s http://monitoring/api/error-rate)
if [ "$ERROR_RATE" -gt 5 ]; then
  echo "High error rate detected. Rolling back..."
  kubectl rollout undo deployment/myapp
fi
```

---

## 12. 개발 환경 설정 (Development Environment)

### 12.1 로컬 개발 환경

**필수 소프트웨어:**
- Java 17+ (JDK 17 / Temurin)
- Spring Boot 3.2.x
- Gradle 8.x
- PostgreSQL 14+
- Redis 7+
- Docker & Docker Compose
- Git

### 12.2 Docker Compose 설정

로컬 개발 시 Docker Compose를 사용하여 PostgreSQL, Redis, API 서버를 한 번에 실행:

**docker-compose.yml 예시:**
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:14
    environment:
      POSTGRES_DB: library_db
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  api:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - postgres
      - redis
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/library_db
      SPRING_DATASOURCE_USERNAME: admin
      SPRING_DATASOURCE_PASSWORD: password
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PORT: 6379

volumes:
  postgres_data:
```

### 12.3 환경 변수 설정

**application.yml 예시:**
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/library_db
    username: admin
    password: password
    driver-class-name: org.postgresql.Driver
  data:
    redis:
      host: localhost
      port: 6379
  flyway:
    enabled: true
    locations: classpath:db/migration

jwt:
  secret: your-super-secret-jwt-key-here
  expiration: 3600000  # 1시간

external-api:
  seoul-library:
    key: your-seoul-library-api-key
  aladin:
    ttb-key: your-aladin-ttb-key
  kakao-map:
    key: your-kakao-map-api-key

notification:
  fcm:
    server-key: your-fcm-server-key
  aws:
    sns:
      access-key: your-aws-access-key
      secret-key: your-aws-secret-key

server:
  port: 8080
```

### 12.4 초기 설정 스크립트

**Gradle 주요 태스크:**
```bash
# 개발 서버 실행
./gradlew bootRun

# 테스트 실행
./gradlew test

# 애플리케이션 빌드
./gradlew bootJar

# Flyway 마이그레이션
./gradlew flywayMigrate

# Docker 환경 실행
docker-compose up -d

# Docker 환경 종료
docker-compose down
```

---

## 13. 부록

### 13.1 참고 문서

- PostgreSQL 공식 문서: https://www.postgresql.org/docs/
- Redis 공식 문서: https://redis.io/documentation
- JWT 표준: https://jwt.io/
- 서울시 열린데이터광장: https://data.seoul.go.kr
- React 공식 문서: https://react.dev/
- Spring Boot 문서: https://spring.io/projects/spring-boot
- Spring Security 문서: https://spring.io/projects/spring-security
- Flyway 문서: https://flywaydb.org/documentation

### 13.2 기술 용어 정의

| 용어 | 정의 |
|------|------|
| **API** | Application Programming Interface, 응용 프로그램 간 상호작용을 위한 인터페이스 |
| **REST** | Representational State Transfer, HTTP 기반 아키텍처 스타일 |
| **JWT** | JSON Web Token, 토큰 기반 인증 방식 |
| **HTTPS** | HTTP Secure, SSL/TLS를 사용한 암호화된 HTTP |
| **Redis** | 인메모리 데이터 구조 저장소, 캐싱 및 세션 관리에 사용 |
| **Docker** | 컨테이너 기반 가상화 플랫폼 |
| **CI/CD** | Continuous Integration/Continuous Deployment, 지속적 통합 및 배포 |
| **TTL** | Time To Live, 캐시 데이터의 유효 시간 |
| **ORM** | Object-Relational Mapping, 객체와 관계형 데이터베이스 간 매핑 (JPA/Hibernate) |
| **CDN** | Content Delivery Network, 콘텐츠 전송 네트워크 |
| **Flyway** | 데이터베이스 마이그레이션 도구, SQL 기반 버전 관리 |
| **JPA** | Java Persistence API, Java ORM 표준 인터페이스 |

### 13.3 데이터베이스 마이그레이션 스크립트 예시

**Flyway 마이그레이션 파일 (V1__init_schema.sql):**

파일 위치: `src/main/resources/db/migration/`

네이밍 규칙: `V{버전}__{설명}.sql` (예: `V1__init_schema.sql`, `V2__add_notifications.sql`)

```sql
-- V1__init_schema.sql

CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    name VARCHAR(100),
    phone VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    isbn VARCHAR(13) UNIQUE,
    title VARCHAR(500) NOT NULL,
    author VARCHAR(255),
    publisher VARCHAR(255),
    published_date DATE,
    cover_image_url TEXT,
    description TEXT
);

CREATE TABLE libraries (
    library_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    address TEXT,
    phone VARCHAR(20),
    latitude DECIMAL(10, 8),
    longitude DECIMAL(11, 8),
    operating_hours TEXT
);
```

---

**문서 끝**
