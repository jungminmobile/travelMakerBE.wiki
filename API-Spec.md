# API 명세

## 1. 공통 규약 (API Overview)

### 1.1 기본 정보

- **Base URL**: `/api/v1`
- **Content-Type**: `application/json`
- **인증 방식**: HTTP Bearer Token (`Authorization: Bearer <access_token>`)
  - 공개 엔드포인트(회원가입, 로그인)를 제외한 모든 요청에 JWT 필요

### 1.2 공통 응답 포맷

```json
// 성공 시
{
  "success": true,
  "data": { ... },
  "message": "성공 메시지 (선택)"
}

// 실패 시
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "사용자 및 디버깅용 에러 설명",
    "details": null
  }
}
```

### 1.3 표준 HTTP 상태 코드

- `200 OK`: 요청 성공 및 결과 반환
- `201 Created`: 자원 생성 성공
- `202 Accepted`: 비동기 작업 접수 완료 (AI 일정 생성 작업 등)
- `400 Bad Request`: 요청 유효성 검증 실패
- `401 Unauthorized`: 인증 실패 / 토큰 만료
- `403 Forbidden`: 접근 권한 없음 (여행의 OWNER 권한 필요 등)
- `404 Not Found`: 요청 대상 자원 없음
- `409 Conflict`: 자원 상태 충돌 (이미 대기 중인 초대, 중복 가입 등)
- `500 Internal Server Error`: 서버 내부 오류

---

## 2. API 엔드포인트 목록 요약

| 도메인 | HTTP Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| **인증/사용자** | `POST` | `/auth/signup` | 회원가입 |
|  | `POST` | `/auth/login` | 로그인 및 토큰 발급 |
|  | `GET` | `/users/me` | 내 프로필 정보 조회 |
|  | `PATCH` | `/users/me` | 내 프로필 정보 수정 |
|  | `GET` | `/users/search` | 초대 대상 사용자 검색 |
| **취향 프로파일** | `GET` | `/users/me/preference-profile` | 내 최종 취향 프로파일 조회 |
|  | `PUT` | `/users/me/preference-profile` | 퀴즈 완료 시 취향 프로파일 갱신 (UPSERT) |
| **여행/멤버** | `POST` | `/trips` | 새 여행 프로젝트 생성 |
|  | `GET` | `/trips` | 참여 중인 여행 목록 조회 |
|  | `GET` | `/trips/{tripId}` | 여행 상세 및 멤버 목록 조회 |
|  | `PATCH` | `/trips/{tripId}` | 여행 메타데이터 수정 (OWNER) |
|  | `DELETE` | `/trips/{tripId}` | 여행 삭제 (OWNER) |
|  | `DELETE` | `/trips/{tripId}/members/me` | 여행 나가기 (MEMBER) |
|  | `DELETE` | `/trips/{tripId}/members/{userId}` | 참여자 강퇴 (OWNER) |
| **1:1 초대** | `POST` | `/trips/{tripId}/invitations` | 친구 초대 발송 (닉네임/이메일) |
|  | `GET` | `/trips/{tripId}/invitations` | 보낸 초대 목록 및 상태 조회 |
|  | `DELETE` | `/trips/{tripId}/invitations/{invitationId}` | 보낸 초대 취소 |
|  | `GET` | `/invitations/me` | 내가 받은 초대 목록 조회 |
|  | `POST` | `/invitations/{invitationId}/accept` | 초대 수락 ➔ 멤버 등록 |
|  | `POST` | `/invitations/{invitationId}/reject` | 초대 거절 |
| **AI 생성 작업** | `POST` | `/trips/{tripId}/generation-jobs` | AI 일정 생성 비동기 작업 요청 |
|  | `GET` | `/trips/{tripId}/generation-jobs/{jobId}` | 생성 작업 진행 상태 Polling |
|  | `GET` | `/trips/{tripId}/generation-jobs` | 일정 생성 작업 이력 목록 조회 |
| **일정/장소** | `GET` | `/trips/{tripId}/itineraries` | 일정 버전 목록 조회 |
|  | `GET` | `/trips/{tripId}/itineraries/{itineraryId}` | 특정 버전 상세 일정(일차별/장소별) 조회 |
|  | `POST` | `/trips/{tripId}/itineraries/{itineraryId}/activate` | 특정 일정 버전을 활성(ACTIVE)으로 채택 |
|  | `PATCH` | `/trips/{tripId}/itineraries/{itineraryId}` | 일정 플랜 이름/상태 수정 |
|  | `POST` | `/trips/{tripId}/itineraries/{itineraryId}/days/{dayId}/items` | 수동 일정 항목 추가 |
|  | `PATCH` | `/trips/{tripId}/itinerary-items/{itemId}` | 일정 세부 항목 수정 (시간, 순서 등) |
|  | `DELETE` | `/trips/{tripId}/itinerary-items/{itemId}` | 일정 세부 항목 삭제 |
|  | `GET` | `/places/search` | 장소(POI) 검색 |

---

## 3. 도메인별 상세 API 명세

### 3.1 인증 및 사용자 (Auth & Users)

#### `POST /auth/signup`

- **설명**: 신규 회원가입을 처리합니다.
- **Request Body**:

```json
{
  "email": "user@example.com",
  "password": "Password123!",
  "nickname": "여행러",
  "profile_image_url": null
}
```

- **Response (`201 Created`)**:

```json
{
  "success": true,
  "data": {
    "user_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "email": "user@example.com",
    "nickname": "여행러",
    "access_token": "eyJhbGciOi...",
    "token_type": "Bearer"
  }
}
```

#### `POST /auth/login`

- **설명**: 이메일/비밀번호로 로그인하고 인증 토큰을 발급받습니다.
- **Request Body**:

```json
{
  "email": "user@example.com",
  "password": "Password123!"
}
```

- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGciOi...",
    "expires_in": 3600,
    "user": {
      "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "email": "user@example.com",
      "nickname": "여행러",
      "profile_image_url": null
    }
  }
}
```

#### `GET /users/me`

- **설명**: 현재 로그인한 사용자의 정보를 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "email": "user@example.com",
    "nickname": "여행러",
    "profile_image_url": null,
    "created_at": "2026-11-01T10:00:00Z"
  }
}
```

#### `GET /users/search`

- **설명**: 여행 친구 초대를 위해 닉네임 또는 이메일로 회원을 검색합니다.
- **Query Parameters**:
  - `query` (string, required): 검색어 (최소 2자)
  - `limit` (integer, optional, 기본 10): 반환 개수
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "id": "a1b2c3d4-0000-0000-0000-000000000001",
      "email": "friend@example.com",
      "nickname": "메이트",
      "profile_image_url": null
    }
  ]
}
```

---

### 3.2 취향 분석 프로파일 (Preferences)

> 취향 퀴즈 문항 및 선택지는 클라이언트 정적 에셋으로 관리되므로, 사용자가 퀴즈를 완료하면 서버로 선택 결과를 전달하여 분석 프로파일을 갱신합니다.

#### `GET /users/me/preference-profile`

- **설명**: 현재 사용자의 최종 분석 취향 프로파일을 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "profile_id": "c1d2e3f4-1111-2222-3333-444455556666",
    "profile_data": {
      "scores": {
        "tourism": 0.3,
        "nature": 0.85,
        "food": 0.9,
        "shopping": 0.2,
        "activity": 0.4
      },
      "pace": "relaxed",
      "preferred_tags": ["local_food", "scenic_view", "cafe_hopping", "walking"],
      "disliked_tags": ["crowded_places", "strenuous_hiking"],
      "summary_keyword": "자연을 즐기는 힐링 미식가"
    },
    "has_embedding": true,
    "model_name": "travel-embed-v2",
    "version": 2,
    "updated_at": "2026-11-05T14:30:00Z"
  }
}
```

#### `PUT /users/me/preference-profile`

- **설명**: 취향 퀴즈 응답 결과를 전달하여 최종 프로파일을 AI 분석/계산 후 단일 레코드로 덮어씁니다 (UPSERT).
- **Request Body**:

```json
{
  "quiz_version": "v1.0",
  "answers": [
    { "question_key": "Q_SCENERY", "selected_option_key": "NATURE_VIEW" },
    { "question_key": "Q_PACE", "selected_option_key": "RELAXED" },
    { "question_key": "Q_FOOD", "selected_option_key": "LOCAL_FOOD" },
    { "question_key": "Q_BUDGET_DISTRIBUTION", "scale_value": 4.5 }
  ]
}
```

- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "profile_id": "c1d2e3f4-1111-2222-3333-444455556666",
    "profile_data": {
      "scores": { "tourism": 0.3, "nature": 0.85, "food": 0.9, "shopping": 0.2 },
      "pace": "relaxed",
      "summary_keyword": "자연을 즐기는 힐링 미식가"
    },
    "version": 3,
    "updated_at": "2026-11-11T17:20:00Z"
  }
}
```

---

### 3.3 여행 및 참여자 (Trips & Members)

#### `POST /trips`

- **설명**: 새 여행 프로젝트를 생성합니다. 생성 요청자는 `trip_members`에 자동으로 `role: OWNER`로 등록됩니다.
- **Request Body**:

```json
{
  "title": "제주 가을 힐링 3박 4일",
  "destination": "대한민국 제주도",
  "start_date": "2026-12-01",
  "end_date": "2026-12-04",
  "budget": 1200000,
  "currency": "KRW"
}
```

- **Response (`201 Created`)**:

```json
{
  "success": true,
  "data": {
    "id": "e3f4a5b6-7890-4321-ba98-123456789abc",
    "title": "제주 가을 힐링 3박 4일",
    "destination": "대한민국 제주도",
    "start_date": "2026-12-01",
    "end_date": "2026-12-04",
    "budget": 1200000,
    "currency": "KRW",
    "status": "PLANNING",
    "created_by": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "created_at": "2026-11-11T17:21:00Z"
  }
}
```

#### `GET /trips`

- **설명**: 내가 참여 중인 활성 여행 목록을 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "id": "e3f4a5b6-7890-4321-ba98-123456789abc",
      "title": "제주 가을 힐링 3박 4일",
      "destination": "대한민국 제주도",
      "start_date": "2026-12-01",
      "end_date": "2026-12-04",
      "my_role": "OWNER",
      "member_count": 2,
      "status": "PLANNING"
    }
  ]
}
```

#### `GET /trips/{tripId}`

- **설명**: 여행 기본 정보와 현재 확정된 참여자 목록을 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "id": "e3f4a5b6-7890-4321-ba98-123456789abc",
    "title": "제주 가을 힐링 3박 4일",
    "destination": "대한민국 제주도",
    "start_date": "2026-12-01",
    "end_date": "2026-12-04",
    "budget": 1200000,
    "currency": "KRW",
    "status": "PLANNING",
    "members": [
      {
        "user_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
        "nickname": "여행러",
        "profile_image_url": null,
        "role": "OWNER",
        "status": "ACTIVE",
        "has_preference": true,
        "joined_at": "2026-11-11T17:21:00Z"
      },
      {
        "user_id": "a1b2c3d4-0000-0000-0000-000000000001",
        "nickname": "메이트",
        "profile_image_url": null,
        "role": "MEMBER",
        "status": "ACTIVE",
        "has_preference": true,
        "joined_at": "2026-11-11T17:25:00Z"
      }
    ]
  }
}
```

---

### 3.4 1:1 여행 초대 (Trip Invitations)

#### `POST /trips/{tripId}/invitations`

- **설명**: 여행 참여자(Owner)가 친구를 1:1로 초대합니다. 가입 회원(`invitee_user_id`) 또는 이메일(`invitee_email`) 중 하나를 지정합니다.
- **Request Body**:

```json
{
  "invitee_user_id": "a1b2c3d4-0000-0000-0000-000000000001",
  "invitee_email": null
}
```

- **Response (`201 Created`)**:

```json
{
  "success": true,
  "data": {
    "invitation_id": "f5e4d3c2-1111-2222-3333-444455556666",
    "trip_id": "e3f4a5b6-7890-4321-ba98-123456789abc",
    "status": "PENDING",
    "expires_at": "2026-11-18T17:25:00Z",
    "created_at": "2026-11-11T17:25:00Z"
  }
}
```

#### `GET /invitations/me`

- **설명**: 로그인한 사용자가 받은 대기 중(`PENDING`)인 여행 초대 목록을 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "invitation_id": "f5e4d3c2-1111-2222-3333-444455556666",
      "trip": {
        "id": "e3f4a5b6-7890-4321-ba98-123456789abc",
        "title": "제주 가을 힐링 3박 4일",
        "destination": "대한민국 제주도",
        "start_date": "2026-12-01",
        "end_date": "2026-12-04"
      },
      "invited_by": {
        "user_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
        "nickname": "여행러"
      },
      "expires_at": "2026-11-18T17:25:00Z",
      "created_at": "2026-11-11T17:25:00Z"
    }
  ]
}
```

#### `POST /invitations/{invitationId}/accept`

- **설명**: 받은 초대를 수락합니다. 초대가 `ACCEPTED`로 전환되고 `trip_members`에 자동 추가됩니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "invitation_id": "f5e4d3c2-1111-2222-3333-444455556666",
    "trip_id": "e3f4a5b6-7890-4321-ba98-123456789abc",
    "status": "ACCEPTED",
    "joined_at": "2026-11-11T17:26:00Z"
  }
}
```

#### `POST /invitations/{invitationId}/reject`

- **설명**: 받은 초대를 거절합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "invitation_id": "f5e4d3c2-1111-2222-3333-444455556666",
    "status": "REJECTED"
  }
}
```

---

### 3.5 AI 일정 생성 비동기 작업 (AI Generation Jobs)

> AI 생성은 LLM 연산 및 장소 매칭에 시간이 소요되므로 `202 Accepted`로 작업을 큐에 등록하고 Polling하여 결과를 확인합니다.

#### `POST /trips/{tripId}/generation-jobs`

- **설명**: 현재 참여자들의 최신 취향 프로파일을 `trip_member_snapshots`에 복제(Freeze)하고, 비동기 AI 일정 생성 작업을 등록합니다.
- **Request Body (선택 옵션 전달)**:

```json
{
  "special_requests": "부모님과 함께 가서 걷기 쉬운 코스 위주로 부탁해요.",
  "include_budget_optimization": true
}
```

- **Response (`202 Accepted`)**:

```json
{
  "success": true,
  "data": {
    "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
    "trip_id": "e3f4a5b6-7890-4321-ba98-123456789abc",
    "status": "PENDING",
    "estimated_seconds": 15,
    "created_at": "2026-11-11T17:27:00Z"
  }
}
```

#### `GET /trips/{tripId}/generation-jobs/{jobId}`

- **설명**: AI 일정 생성 작업의 현재 진행 상태를 조회합니다.
- **Response (`200 OK` - 진행 중)**:

```json
{
  "success": true,
  "data": {
    "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
    "status": "RUNNING",
    "progress_percent": 60,
    "started_at": "2026-11-11T17:27:02Z"
  }
}
```

- **Response (`200 OK` - 완료 시)**:

```json
{
  "success": true,
  "data": {
    "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
    "status": "COMPLETED",
    "itinerary_id": "88776655-4433-2211-00ff-eeddccbbaa99",
    "completed_at": "2026-11-11T17:27:14Z"
  }
}
```

- **Response (`200 OK` - 실패 시)**:

```json
{
  "success": true,
  "data": {
    "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
    "status": "FAILED",
    "error_message": "선택한 일정 기간 내 운영되는 장소 풀(POI)이 부족합니다.",
    "completed_at": "2026-11-11T17:27:05Z"
  }
}
```

---

### 3.6 일정 및 장소 관리 (Itineraries & Places)

#### `GET /trips/{tripId}/itineraries`

- **설명**: 해당 여행에 생성된 모든 일정 버전(v1, v2...) 목록을 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "itinerary_id": "88776655-4433-2211-00ff-eeddccbbaa99",
      "version": 1,
      "title": "제주 가을 힐링 플랜 v1",
      "status": "ACTIVE",
      "created_at": "2026-11-11T17:27:14Z"
    }
  ]
}
```

#### `GET /trips/{tripId}/itineraries/{itineraryId}`

- **설명**: 특정 버전의 상세 일정(일차별 날짜 정보, 방문 장소, 시간, 예상 비용, AI 추천 사유)을 중첩 구조로 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "itinerary_id": "88776655-4433-2211-00ff-eeddccbbaa99",
    "version": 1,
    "title": "제주 가을 힐링 플랜 v1",
    "status": "ACTIVE",
    "days": [
      {
        "day_id": "d1-uuid",
        "day_number": 1,
        "date": "2026-12-01",
        "title": "제주 서쪽 해안과 로컬 미식",
        "items": [
          {
            "item_id": "item1-uuid",
            "display_order": 1,
            "title": "제주공항 도착 및 렌터카 수령",
            "description": "공항 5번 출구 셔틀 탑승",
            "start_time": "10:30",
            "end_time": "11:30",
            "estimated_cost": 0,
            "recommendation_reason": "필수 이동 동선",
            "place": null
          },
          {
            "item_id": "item2-uuid",
            "display_order": 2,
            "title": "협재해변 산책",
            "description": "에메랄드빛 바다와 비양도 뷰 감상",
            "start_time": "12:30",
            "end_time": "14:00",
            "estimated_cost": 0,
            "recommendation_reason": "참여자 전원의 '자연/힐링' 취향 부합",
            "place": {
              "id": "place1-uuid",
              "name": "협재해수욕장",
              "address": "제주특별자치도 제주시 한림읍 협재리 2497-1",
              "latitude": 33.394,
              "longitude": 126.2397,
              "category": "자연/해변",
              "image_url": null
            }
          }
        ]
      }
    ]
  }
}
```

#### `POST /trips/{tripId}/itineraries/{itineraryId}/activate`

- **설명**: 검토 중인 특정 버전의 일정을 최종 확정(`ACTIVE`)합니다. 기존 ACTIVE 상태이던 일정은 자동으로 `ARCHIVED`로 변경됩니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "activated_itinerary_id": "88776655-4433-2211-00ff-eeddccbbaa99",
    "version": 1,
    "status": "ACTIVE"
  }
}
```

#### `POST /trips/{tripId}/itineraries/{itineraryId}/days/{dayId}/items`

- **설명**: 생성된 일정에 사용자가 직접 장소나 자유 일정을 수동으로 추가합니다.
- **Request Body**:

```json
{
  "place_id": "place-uuid-or-null",
  "title": "동문시장 야시장 방문",
  "description": "야식 및 기념품 쇼핑",
  "start_time": "19:00",
  "end_time": "20:30",
  "display_order": 5,
  "estimated_cost": 30000
}
```

- **Response (`201 Created`)**:

```json
{
  "success": true,
  "data": {
    "item_id": "item-new-uuid",
    "day_id": "d1-uuid",
    "title": "동문시장 야시장 방문",
    "display_order": 5
  }
}
```

#### `PATCH /trips/{tripId}/itinerary-items/{itemId}`

- **설명**: 일정 세부 항목의 시간, 내용, 방문 순서(`display_order`) 등을 수정합니다.
- **Request Body**:

```json
{
  "start_time": "19:30",
  "end_time": "21:00",
  "estimated_cost": 35000
}
```

- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "item_id": "item-uuid",
    "updated": true
  }
}
```

#### `DELETE /trips/{tripId}/itinerary-items/{itemId}`

- **설명**: 일정 세부 항목을 삭제합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "message": "일정 항목이 삭제되었습니다."
}
```

#### `GET /places/search`

- **설명**: 사용자가 일정에 직접 장소를 추가할 수 있도록 내부 등록 장소 및 지도 POI를 검색합니다.
- **Query Parameters**:
  - `keyword` (string, required): 검색 키워드
  - `latitude` (float, optional): 기준 위도
  - `longitude` (float, optional): 기준 경도
  - `radius` (integer, optional, 기본 5000m): 반경
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "place_id": "place-uuid",
      "external_place_id": "ChIJ_XYZ...",
      "name": "스타벅스 제주협재점",
      "address": "제주특별자치도 제주시 한림읍 한림로 330",
      "latitude": 33.3932,
      "longitude": 126.2415,
      "category": "카페",
      "image_url": null
    }
  ]
}
```
