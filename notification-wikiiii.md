# 📋 CLUVR Notification System Wiki

## 📑 목차
- [🔥 Business Rule (Notification)](#-business-rule-notification)
- [🏗️ Technical Architecture](#%EF%B8%8F-technical-architecture)
- [📡 API Specification](#-api-specification)
- [🚨 Trouble Shooting](#-trouble-shooting)
- [🔄 서비스 흐름도](#-서비스-흐름도)
- [📊 성능 고려사항](#-성능-고려사항)

---

## 🔥 Business Rule (Notification)

### 알림 발송 규칙
- **실시간 알림**: SSE 연결된 사용자에게 즉시 전송
- **미연결 알림**: MongoDB에 저장 후 다음 접속 시 전송
- **읽음 처리**: 알림 전송 성공 시 자동으로 `isRead = true`
- **알림 보관**: 사용자가 직접 삭제하기 전까지 영구 보관

### 알림 타입별 정책

#### 댓글/답글 알림 (`COMMENT`, `REPLY`)
- **발송 조건**: 게시글 작성자 ≠ 댓글 작성자
- **제목**: `"새 댓글"` / `"새 답글"`
- **내용**: `"{작성자명}님이 회원님의 게시글에 댓글을 남겼습니다."`
- **타겟**: 게시글 ID

#### 좋아요 알림 (`LIKE`, `REACTION`)
- **발송 조건**: 작성자 ≠ 좋아요 누른 사용자
- **제목**: `"좋아요"`
- **내용**: `"회원님의 게시글을 누군가 좋아합니다."`
- **타겟**: 게시글/댓글 ID

#### 스터디 관련 (`STUDY_APPLICATION`, `STUDY_APPROVE`)
- **신청 알림**: 스터디장에게 신청자 정보 전송
- **승인 알림**: 신청자에게 승인/거절 결과 전송
- **타겟**: 스터디 ID

#### 시스템 알림 (`NOTICE`, `POINT`)
- **공지사항**: 전체 사용자 대상
- **포인트 적립**: 개별 사용자 대상
- **강제 발송**: 알림 설정과 무관하게 발송

### 알림 설정 규칙
- 기본값: 모든 알림 타입 활성화 (`isEnabled = true`)
- 사용자 제어: 알림 타입별 개별 on/off 가능
- 즉시 적용: 설정 변경 시 다음 알림부터 적용

---

## 🏗️ Technical Architecture

### 시스템 구성도

<img width="590" alt="스크린샷 2025-07-03 오후 7 11 10" src="https://github.com/user-attachments/assets/2b846b70-fa5d-4424-b95c-7a850e685323" />

---
### 기술 스택
- **Backend**: Spring Boot 3.2, Java 17
- **Database**: MongoDB
- **Message Queue**: RabbitMQ
- **Authentication**: AWS Cognito JWT
- **Real-time**: SSE (Server-Sent Events)
- **HTTP Client**: WebClient

### 데이터 모델

#### `NotificationDocument`
```json
{
  "_id": "ObjectId",
  "receiverId": 123,
  "notificationType": "COMMENT",
  "title": "새 댓글",
  "content": "홍길동님이 댓글을 남겼습니다.",
  "targetType": "BOARD",
  "targetId": 456,
  "isRead": false,
  "createdAt": "2025-07-03T10:30:00",
  "modifiedAt": "2025-07-03T10:30:00"
}
```

#### `NotificationSettingDocument`
```json
{
  "_id": "ObjectId",
  "userId": 123,
  "notificationType": "COMMENT",
  "isEnabled": true
}
```

---
## 📡 API Specification

### 1. 알림 목록 조회

- **Method**: `GET`
- **Endpoint**: `/notifications`
- **Query Parameters**:
  - `page`: 페이지 번호 (기본값: 0)
  - `size`: 페이지 크기 (기본값: 10)
  - `isRead`: 읽음 여부 필터 (true/false)

- **Headers**:
  - `Authorization: Bearer {jwt_token}`

- **응답 예시**:

```json
{
  "result": {
    "status": 200,
    "message": "알림을 성공적으로 불러왔습니다."
  },
  "data": {
    "data": [
      {
        "id": "64f8b2c8d4e5f123456789ab",
        "notificationType": "COMMENT",
        "title": "새 댓글",
        "content": "'홍길동'님이 회원님의 게시글에 댓글을 남겼습니다.",
        "targetType": "BOARD",
        "targetId": 123,
        "isRead": false,
        "createdAt": "2025-07-03T10:30:00"
      }
    ],
    "totalElements": 50,
    "page": 1,
    "size": 10,
    "totalPages": 5
  }
}
```
### 2. SSE 연결

- **Method**: `GET`  
- **Endpoint**: `/notifications/connect`  

- **Headers**:
  - `Authorization`: Bearer {jwt_token}
  - `Accept`: text/event-stream

#### ✅ SSE 이벤트 예시

```text
event: notification
data: {
  "receiverId": 123,
  "type": "COMMENT",
  "content": "새 댓글이 달렸습니다.",
  "targetType": "BOARD",
  "targetId": 456
}
```

---

### 3. 알림 읽음 처리

- **Method**: `PATCH`  
- **Endpoint**: `/notifications/{notificationId}/read`  

- **Path Variable**:
  - `notificationId`: 알림 ID

- **Headers**:
  - `Authorization`: Bearer {jwt_token}

---

### 4. 알림 설정 변경

- **Method**: `PATCH`  
- **Endpoint**: `/notifications/settings`  

- **Headers**:
  - `Authorization`: Bearer {jwt_token}
  - `Content-Type`: application/json

- **응답 예시**:

```json
{
  "COMMENT": true,
  "LIKE": false,
  "CHAT": true
}
```

---
## 🚨 Trouble Shooting

### ❗ Issue #1: MongoDB `$where` 쿼리 오류

- **문제**: Spring Data MongoDB에서는 `$where` 연산자 지원이 제한됨
- **기존 코드**:

```java
@Query("{ 'receiverId': ?0, $where: '?1 == null || this.isRead == ?1' }")
Page<NotificationDocument> findByReceiverIdAndIsRead(Long receiverId, Boolean isRead, Pageable pageable);
```

- **해결 방법**: 서비스 단에서 조건 분기 처리

```java
if (isRead != null) {
    result = notificationRepository.findByReceiverIdAndIsRead(userId, isRead, pageable);
} else {
    result = notificationRepository.findByReceiverId(userId, pageable);
}
```

---

### ❗ Issue #2: JWT `custom:userId` 필드 제거

- **문제**: JWT 구조 변경으로 `custom:userId` 필드가 제거됨
- **해결**: `sub` 필드로 대체하고 API 서버를 통해 userId 조회

```java
@Component
public class JwtUserExtractor {
    public Long extractUserId(Jwt jwt) {
        String sub = jwt.getSubject();
        return apiServerClient.getUserIdBySub(sub);
    }
}
```

---

### ❗ Issue #3: JPA와 MongoDB 의존성 충돌

- **문제**: MongoDB만 사용하는데 Spring Boot에서 JPA 설정이 함께 있으면 DataSource 관련 에러 발생
- **해결 방법**: JPA 관련 의존성 제거

```gradle
// build.gradle 예시
// implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
// implementation 'mysql-connector-j'
// implementation 'querydsl-jpa'
```

---
## 🔄 서비스 흐름도

### 알림 발송 플로우

1. **API Server**가 유저의 행동(댓글 작성, 좋아요 등)에 따라 알림 이벤트를 발생시킴
2. 해당 알림 이벤트는 **RabbitMQ**를 통해 **Notification Service**로 전달됨
3. **Notification Service**는 알림을 생성하고 **MongoDB**에 저장 (`isRead = false`)
4. 동시에 **Notification Service**는 **SSE 연결된 클라이언트(Client)**에게 알림 전송을 시도함
5. 두 가지 경우의 수:
   - ✅ **SSE 연결이 되어 있는 경우**: 클라이언트에게 알림 전송 성공 → `isRead = true`로 업데이트
   - ❌ **SSE 연결이 없는 경우**: MongoDB에는 `isRead = false` 상태로 유지됨 (다음 접속 시 전달)

---

### SSE 연결 시 미읽음 알림 처리

1. **Client**가 `/notifications/connect`로 SSE 연결을 요청
2. **Notification Service**는 사용자 전용 큐를 **RabbitMQ**에 생성 및 바인딩함
3. 동시에 해당 사용자의 `isRead = false` 상태인 알림들을 **MongoDB**에서 조회
4. 이 미읽음 알림들을 **SSE를 통해 클라이언트로 전송**
5. 전송에 성공한 알림들은 **MongoDB에서 `isRead = true`로 업데이트**
6. 이후 클라이언트는 **실시간 알림 수신 대기 상태**를 유지함

---
## 📊 성능 고려사항

### 확장성 전략

- **사용자별 큐**  
  → RabbitMQ에서 사용자별 큐를 생성하여 수평 확장 시 큐 단위 분산 처리 가능

- **MongoDB 샤딩**  
  → 알림 저장소인 MongoDB는 `receiverId` 기준으로 샤딩하여 대규모 사용자 대응

- **Redis 캐싱**  
  → 사용자의 알림 설정(`NotificationSetting`)은 변경이 적고 조회가 잦으므로 Redis에 캐시

---

### 모니터링 포인트

- **RabbitMQ 큐 깊이 (Queue Depth)**  
  → 각 사용자 큐의 메시지 잔량을 모니터링하여 병목 여부 확인

- **MongoDB 응답 시간**  
  → 알림 저장/조회 작업의 평균 처리 시간 추적

- **SSE 연결 수**  
  → 현재 서버에 유지 중인 SSE 세션 수 확인 (리소스 점유 감시)

- **알림 전송 성공률**  
  → 전송 실패율이 증가할 경우 알림 누락 가능성이 있으므로 메트릭 수집 필요