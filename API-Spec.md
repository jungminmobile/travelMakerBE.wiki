# API 명세

## 1. 공통 규약 (API Overview)

### 1.1 기본 정보

- **Base URL**: `/api/v1`
- **Content-Type**: `application/json`
- **인증 방식**: HTTP Bearer Token (`Authorization: Bearer <firebase_id_token>`)
  - 공개 엔드포인트(`POST /auth/google`)를 제외한 모든 요청에 Firebase ID Token(JWT) 필요

### 1.2 공통 응답 포맷

`ApiResponse`는 `@JsonInclude(JsonInclude.Include.NON_NULL)`로 직렬화되므로 `null` 필드는 응답 JSON에서 생략됩니다.

```json
// 성공 시
{
  "success": true,
  "data": { ... }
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
- `409 Conflict`: 자원 상태 충돌 (이미 대기 중인 초대, 진행 중인 생성 작업 등)
- `500 Internal Server Error`: 서버 내부 오류
- `503 Service Unavailable`: 인증 서비스 장애 (`AUTH_UNAVAILABLE`)

---

## 2. API 엔드포인트 목록 요약

| 도메인 | HTTP Method | Endpoint | 설명 | 상태 |
| --- | --- | --- | --- | --- |
| **인증/사용자** | `POST` | `/auth/google` | Firebase Google 로그인 및 최초 가입 | 구현 완료 (`main`) |
|  | `GET` | `/users/me` | 내 프로필 정보 조회 | 구현 완료 (`main`) |
|  | `PATCH` | `/users/me` | 내 프로필 정보 수정 | 구현 완료 (`main`) |
|  | `GET` | `/users/search` | 초대 대상 사용자 검색 | 구현 완료 (`main`) |
| **취향 프로파일** | `GET` | `/users/me/preference-profile` | 내 최종 취향 프로파일 조회 | PR 대기 (`PR #44`) |
|  | `PUT` | `/users/me/preference-profile` | 퀴즈 완료 시 취향 프로파일 갱신 (UPSERT) | PR 대기 (`PR #44`) |
| **여행/멤버** | `POST` | `/trips` | 새 여행 프로젝트 생성 | 구현 완료 (`main`) |
|  | `GET` | `/trips` | 참여 중인 여행 목록 조회 | 구현 완료 (`main`) |
|  | `GET` | `/trips/{tripId}` | 여행 상세 및 멤버 목록 조회 | 미구현 |
|  | `PATCH` | `/trips/{tripId}` | 여행 메타데이터 수정 (OWNER) | 미구현 |
|  | `DELETE` | `/trips/{tripId}` | 여행 삭제 (OWNER) | 미구현 |
|  | `DELETE` | `/trips/{tripId}/members/me` | 여행 나가기 (MEMBER) | 미구현 |
|  | `DELETE` | `/trips/{tripId}/members/{userId}` | 참여자 강퇴 (OWNER) | 미구현 |
| **1:1 초대** | `POST` | `/trips/{tripId}/invitations` | 친구 초대 발송 (회원 ID/이메일) | 구현 완료 (`main`) |
|  | `GET` | `/trips/{tripId}/invitations` | 보낸 초대 목록 및 상태 조회 | 미구현 |
|  | `DELETE` | `/trips/{tripId}/invitations/{invitationId}` | 보낸 초대 취소 | 미구현 |
|  | `GET` | `/invitations/me` | 내가 받은 초대 목록 조회 | 구현 완료 (`main`) |
|  | `POST` | `/invitations/{invitationId}/accept` | 초대 수락 ➔ 멤버 등록 | 구현 완료 (`main`) |
|  | `POST` | `/invitations/{invitationId}/reject` | 초대 거절 | 구현 완료 (`main`) |
| **AI 생성 작업** | `POST` | `/trips/{tripId}/generation-jobs` | AI 일정 생성 비동기 작업 요청 | PR 대기 (`PR #38`) |
|  | `GET` | `/trips/{tripId}/generation-jobs/{jobId}` | 생성 작업 진행 상태 Polling | PR 대기 (`PR #38`) |
|  | `GET` | `/trips/{tripId}/generation-jobs` | 일정 생성 작업 이력 목록 조회 | PR 대기 (`PR #38`) |
| **일정/장소** | `GET` | `/trips/{tripId}/itineraries` | 일정 버전 목록 조회 | 구현 완료 (`main`) |
|  | `GET` | `/trips/{tripId}/itineraries/{itineraryId}` | 특정 버전 상세 일정(일차별/장소별) 조회 | 구현 완료 (`main`) |
|  | `POST` | `/trips/{tripId}/itineraries/{itineraryId}/activate` | 특정 일정 버전을 활성(ACTIVE)으로 채택 | 구현 완료 (`main`) |
|  | `PATCH` | `/trips/{tripId}/itineraries/{itineraryId}` | 일정 플랜 이름/상태 수정 | 구현 완료 (`main`) |
|  | `POST` | `/trips/{tripId}/itineraries/{itineraryId}/days/{dayId}/items` | 수동 일정 항목 추가 | 구현 완료 (`main`) |
|  | `PATCH` | `/trips/{tripId}/itinerary-items/{itemId}` | 일정 세부 항목 수정 (시간, 비용) | 구현 완료 (`main`) |
|  | `DELETE` | `/trips/{tripId}/itinerary-items/{itemId}` | 일정 세부 항목 삭제 | 구현 완료 (`main`) |
|  | `GET` | `/places/search` | 장소(POI) 검색 | 구현 완료 (`main`) |

---

## 3. 도메인별 상세 API 명세

### 3.1 인증 및 사용자 (Auth & Users)

#### `POST /auth/google`

- **설명**: Firebase Google ID Token을 검증하여 로그인합니다. 최초 로그인 사용자는 자동 회원가입 처리됩니다. (`id_token` 필수)
- **Request Body**:

```json
{
  "id_token": "<firebase_id_token>"
}
```

- **Response (`201 Created` 신규 가입 / `200 OK` 기존 회원)**:

```json
{
  "success": true,
  "data": {
    "is_new_user": true,
    "user": {
      "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "email": "user@example.com",
      "nickname": "여행러",
      "profile_image_url": null,
      "created_at": "2026-11-01T10:00:00Z"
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

#### `PATCH /users/me`

- **설명**: 현재 로그인한 사용자의 닉네임과 프로필 이미지 URL을 수정합니다.
  - `nickname`은 필수(trim 후 1~50자)이며, 누락 또는 범위 초과 시 `400 Bad Request`를 반환합니다.
  - `profile_image_url`은 선택 항목이며, 공백 문자열 전달 시 `null`로 처리됩니다.
- **Request Body**:

```json
{
  "nickname": "새닉네임",
  "profile_image_url": "https://example.com/profile.png"
}
```

- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "email": "user@example.com",
    "nickname": "새닉네임",
    "profile_image_url": "https://example.com/profile.png",
    "created_at": "2026-11-01T10:00:00Z"
  }
}
```

#### `GET /users/search`

- **설명**: 여행 친구 초대를 위해 이메일로 회원을 검색합니다. (대소문자 무시 정확 일치 검색, 검색 결과에서 본인은 제외)
- **Query Parameters**:
  - `email` (string, required): 검색할 사용자 이메일 주소
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "id": "a1b2c3d4-0000-0000-0000-000000000001",
      "nickname": "메이트",
      "profile_image_url": null
    }
  ]
}
```

---

### 3.2 취향 분석 프로파일 (Preferences)

> - 취향 퀴즈는 **9개 문항 × 4지선다(복수 선택 가능)** 이미지 선택 퀴즈이며, 문항·이미지·라벨은 클라이언트 정적 에셋으로 관리합니다.
> - 사용자가 퀴즈를 완료하면 문항별 선택 옵션 키 배열을 서버로 전달하여 단일 레코드(`user_preference_profiles`)로 UPSERT합니다. (현재 `PR #44` 리뷰/머지 대기 중)
> - **MVP 단순화 정책**: 별도 AI 분석 없이 선택 응답 원본(`answers`)과 규칙 기반 태그(`selected_tags`)를 `profile_data`(JSONB)에 저장합니다. 벡터 임베딩(`embedding`)은 MVP 범위에서 제외되어 저장·응답하지 않습니다.
> - **유연한 키 검증 정책**: 프론트엔드 에셋 확정 전 단계를 고려해 `question_key`와 `selected_option_keys`는 고정 enum 화이트리스트로 제한하지 않고 문자열 키로 수용합니다. 대신 공백/길이 제한, 요청 내 `question_key` 중복 금지, 동일 문항 내 중복 옵션 제거(순서 유지), 문항 건너뛰기(`[]`) 허용, 전체 최소 1개 이상 선택 필수, `quiz_version` 생략 시 `"v1.0"` 기본값 적용 규칙으로 검증합니다.

#### 퀴즈 문항 및 선택지 기준표 (`quiz_version: "v1.0"`)

> 아래 영문 키/한글 라벨은 퀴즈 화면 기준 초안이며, 구현 전 프론트엔드 정적 에셋과 1:1 매칭을 최종 확인합니다.

| 순서 | `question_key` | 문항 | 선택지 키 (`selected_option_keys`) |
| --- | --- | --- | --- |
| 1 | `Q_DESTINATION` | 어떤 여행지가 가장 끌리나요? | `MOUNTAIN` (산), `CAMPING` (캠핑), `SEA` (바다), `CITY` (도심) |
| 2 | `Q_PLACE` | 여행 중 어떤 장소에 가보고 싶나요? | `LANDMARK` (랜드마크), `HISTORIC_SITE` (유적지), `SCENIC_VIEW` (풍경명소), `ISLAND` (섬) |
| 3 | `Q_TIME` | 여행에서 어떤 시간을 보내고 싶나요? | `EXHIBITION` (전시관람), `TREKKING` (트레킹·등산), `SCENIC_TRAIN` (풍경열차탐방), `NIGHT_VIEW` (야경) |
| 4 | `Q_FOOD` | 여행 중 먹거리를 어떻게 즐기고 싶나요? | `LOCAL_FOOD` (로컬음식), `FINE_DINING` (파인다이닝), `CAFE_TOUR` (카페 투어), `MARKET_FOOD` (시장먹거리) |
| 5 | `Q_EVENING` | 여행지에서 저녁을 어떻게 보내고 싶나요? | `LOCAL_PUB` (전통주점), `WINE_BAR` (와인바), `LOCAL_RESTAURANT` (로컬식당), `NIGHT_MARKET` (야시장) |
| 6 | `Q_ACCOMMODATION` | 여행 중 어떤 숙소에 머물고 싶나요? | `CAMPGROUND` (캠핑장), `HOTEL_RESORT` (호텔·리조트), `GUESTHOUSE` (게스트하우스), `CAPSULE_HOTEL` (캡슐호텔) |
| 7 | `Q_EXPERIENCE` | 새로운 경험을 한다면 무엇을 해보고 싶나요? | `LOCAL_FESTIVAL` (지역 축제), `CRAFT_MAKING` (공예만들기), `EXTREME_SPORTS` (익스트림스포츠), `RURAL_EXPERIENCE` (농촌체험) |
| 8 | `Q_FREE_TIME` | 여행 중 자유 시간이 생기면 무엇을 하고 싶나요? | `SHOPPING` (쇼핑), `PERFORMANCE` (공연 관람), `WATER_PLAY` (물놀이), `ALLEY_WALK` (골목 산책) |
| 9 | `Q_RELAXATION` | 여행 중 몸과 마음을 어떻게 쉬게 하고 싶나요? | `MEDITATION_YOGA` (명상·요가), `HOT_SPRING_SPA` (온천·스파), `ANIMAL_INTERACTION` (동물 교감), `THEME_PARK` (테마파크) |

#### `GET /users/me/preference-profile`

- **설명**: 현재 사용자의 저장된 취향 프로파일을 조회합니다. 등록된 프로파일이 없으면 `404 Not Found`를 반환합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "profile_id": "c1d2e3f4-1111-2222-3333-444455556666",
    "profile_data": {
      "quiz_version": "v1.0",
      "answers": [
        { "question_key": "Q_DESTINATION", "selected_option_keys": ["MOUNTAIN", "SEA"] },
        { "question_key": "Q_PLACE", "selected_option_keys": ["SCENIC_VIEW", "ISLAND"] },
        { "question_key": "Q_TIME", "selected_option_keys": ["TREKKING", "NIGHT_VIEW"] },
        { "question_key": "Q_FOOD", "selected_option_keys": ["LOCAL_FOOD", "CAFE_TOUR"] },
        { "question_key": "Q_EVENING", "selected_option_keys": ["LOCAL_RESTAURANT"] },
        { "question_key": "Q_ACCOMMODATION", "selected_option_keys": ["HOTEL_RESORT"] },
        { "question_key": "Q_EXPERIENCE", "selected_option_keys": ["LOCAL_FESTIVAL"] },
        { "question_key": "Q_FREE_TIME", "selected_option_keys": ["ALLEY_WALK"] },
        { "question_key": "Q_RELAXATION", "selected_option_keys": ["HOT_SPRING_SPA"] }
      ],
      "selected_tags": [
        "MOUNTAIN",
        "SEA",
        "SCENIC_VIEW",
        "ISLAND",
        "TREKKING",
        "NIGHT_VIEW",
        "LOCAL_FOOD",
        "CAFE_TOUR",
        "LOCAL_RESTAURANT",
        "HOTEL_RESORT",
        "LOCAL_FESTIVAL",
        "ALLEY_WALK",
        "HOT_SPRING_SPA"
      ]
    },
    "model_name": "rule-based-v1",
    "version": 1,
    "updated_at": "2026-11-11T17:20:00Z"
  }
}
```

#### `PUT /users/me/preference-profile`

- **설명**: 복수 선택 퀴즈 응답을 전달받아 단일 레코드로 저장/갱신합니다 (UPSERT). 최초 생성 시 `version`은 `1`이며, 재제출 시 기존 프로파일을 덮어쓰고 `version`이 `+1` 증가합니다.
  - `quiz_version` 생략 시 `"v1.0"`으로 저장되며, 문항별 `selected_option_keys`는 빈 배열(`[]`)을 허용하되 전체 문항 합계 최소 1개 이상의 선택지가 있어야 합니다.
- **Request Body**:

```json
{
  "quiz_version": "v1.0",
  "answers": [
    { "question_key": "Q_DESTINATION", "selected_option_keys": ["MOUNTAIN", "SEA"] },
    { "question_key": "Q_PLACE", "selected_option_keys": ["SCENIC_VIEW", "ISLAND"] },
    { "question_key": "Q_TIME", "selected_option_keys": ["TREKKING", "NIGHT_VIEW"] },
    { "question_key": "Q_FOOD", "selected_option_keys": ["LOCAL_FOOD", "CAFE_TOUR"] },
    { "question_key": "Q_EVENING", "selected_option_keys": ["LOCAL_RESTAURANT"] },
    { "question_key": "Q_ACCOMMODATION", "selected_option_keys": ["HOTEL_RESORT"] },
    { "question_key": "Q_EXPERIENCE", "selected_option_keys": ["LOCAL_FESTIVAL"] },
    { "question_key": "Q_FREE_TIME", "selected_option_keys": ["ALLEY_WALK"] },
    { "question_key": "Q_RELAXATION", "selected_option_keys": ["HOT_SPRING_SPA"] }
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
      "quiz_version": "v1.0",
      "answers": [
        { "question_key": "Q_DESTINATION", "selected_option_keys": ["MOUNTAIN", "SEA"] },
        { "question_key": "Q_PLACE", "selected_option_keys": ["SCENIC_VIEW", "ISLAND"] },
        { "question_key": "Q_TIME", "selected_option_keys": ["TREKKING", "NIGHT_VIEW"] },
        { "question_key": "Q_FOOD", "selected_option_keys": ["LOCAL_FOOD", "CAFE_TOUR"] },
        { "question_key": "Q_EVENING", "selected_option_keys": ["LOCAL_RESTAURANT"] },
        { "question_key": "Q_ACCOMMODATION", "selected_option_keys": ["HOTEL_RESORT"] },
        { "question_key": "Q_EXPERIENCE", "selected_option_keys": ["LOCAL_FESTIVAL"] },
        { "question_key": "Q_FREE_TIME", "selected_option_keys": ["ALLEY_WALK"] },
        { "question_key": "Q_RELAXATION", "selected_option_keys": ["HOT_SPRING_SPA"] }
      ],
      "selected_tags": [
        "MOUNTAIN",
        "SEA",
        "SCENIC_VIEW",
        "ISLAND",
        "TREKKING",
        "NIGHT_VIEW",
        "LOCAL_FOOD",
        "CAFE_TOUR",
        "LOCAL_RESTAURANT",
        "HOTEL_RESORT",
        "LOCAL_FESTIVAL",
        "ALLEY_WALK",
        "HOT_SPRING_SPA"
      ]
    },
    "model_name": "rule-based-v1",
    "version": 2,
    "updated_at": "2026-11-11T17:25:00Z"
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
    "trip_id": "e3f4a5b6-7890-4321-ba98-123456789abc",
    "title": "제주 가을 힐링 3박 4일",
    "destination": "대한민국 제주도",
    "start_date": "2026-12-01",
    "end_date": "2026-12-04",
    "status": "PLANNING"
  }
}
```

#### `GET /trips`

- **설명**: 내가 참여 중인 활성(`ACTIVE`) 여행 목록을 조회합니다.
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "trip_id": "e3f4a5b6-7890-4321-ba98-123456789abc",
      "title": "제주 가을 힐링 3박 4일",
      "destination": "대한민국 제주도",
      "start_date": "2026-12-01",
      "end_date": "2026-12-04",
      "status": "PLANNING",
      "my_role": "OWNER",
      "member_count": 2
    }
  ]
}
```

#### `GET /trips/{tripId}` *(미구현 — U2 `has_preference` 연동 필요)*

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

#### 미구현 여행·참여자 엔드포인트 안내

아래 4개 엔드포인트는 권한 정책(`OWNER` 전용 여부, Soft/Hard Delete, `OWNER` 나가기 불가 등)에 대한 팀 합의 후 요청·응답 상세 스펙을 확정할 예정입니다.

- `PATCH /trips/{tripId}` — 여행 메타데이터 수정 (`OWNER`)
- `DELETE /trips/{tripId}` — 여행 삭제 (`OWNER`)
- `DELETE /trips/{tripId}/members/me` — 여행 나가기 (`MEMBER`)
- `DELETE /trips/{tripId}/members/{userId}` — 참여자 강퇴 (`OWNER`)

---

### 3.4 1:1 여행 초대 (Trip Invitations)

#### `POST /trips/{tripId}/invitations`

- **설명**: 여행 참여자(`OWNER`)가 친구를 1:1로 초대합니다. 가입 회원(`invitee_user_id`) 또는 이메일(`invitee_email`) 중 하나를 지정합니다.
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
    "invitee_user_id": "a1b2c3d4-0000-0000-0000-000000000001",
    "invitee_email": null,
    "status": "PENDING",
    "expires_at": "2026-11-18T17:25:00Z"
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
      "trip_id": "e3f4a5b6-7890-4321-ba98-123456789abc",
      "trip_title": "제주 가을 힐링 3박 4일",
      "destination": "대한민국 제주도",
      "start_date": "2026-12-01",
      "end_date": "2026-12-04",
      "invited_by": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "role": "MEMBER",
      "status": "PENDING",
      "expires_at": "2026-11-18T17:25:00Z"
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
    "trip_id": "e3f4a5b6-7890-4321-ba98-123456789abc",
    "role": "MEMBER"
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

#### 미구현 초대 엔드포인트 안내

아래 2개 엔드포인트는 조회·취소 스펙에 대한 팀 합의 후 요청·응답 상세 스펙을 확정할 예정입니다.

- `GET /trips/{tripId}/invitations` — 보낸 초대 목록 및 상태 조회
- `DELETE /trips/{tripId}/invitations/{invitationId}` — 보낸 초대 취소

---

### 3.5 AI 일정 생성 비동기 작업 (AI Generation Jobs)

> AI 생성은 LLM 연산 및 장소 매칭에 시간이 소요되므로 `202 Accepted`로 작업을 큐에 등록하고 Polling하여 결과를 확인합니다. (현재 `PR #38` 리뷰/머지 대기 중)

#### `POST /trips/{tripId}/generation-jobs`

- **설명**: 현재 참여자들의 최신 취향 프로파일을 `trip_member_snapshots`에 복제(Freeze)하고, 비동기 AI 일정 생성 작업을 등록합니다.
  - `ACTIVE` 참여자(`OWNER`/`MEMBER`) 누구나 요청할 수 있습니다.
  - Request Body는 생략 가능하며, `special_requests`는 최대 1000자(초과 시 `400 Bad Request`)입니다.
  - 해당 여행에 진행 중인 작업(`PENDING` 또는 `RUNNING`)이 이미 존재하면 `409 Conflict`를 반환합니다.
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

- **설명**: AI 일정 생성 작업의 현재 진행 상태를 조회합니다. (`@JsonInclude(NON_NULL)` 적용으로 상태에 따라 `null` 필드는 생략됩니다.)
- **Response (`200 OK` - 대기 중 `PENDING`)**:

```json
{
  "success": true,
  "data": {
    "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
    "status": "PENDING",
    "progress_percent": 0,
    "created_at": "2026-11-11T17:27:00Z"
  }
}
```

- **Response (`200 OK` - 진행 중 `RUNNING`)**:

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

- **Response (`200 OK` - 완료 시 `COMPLETED`)**:

```json
{
  "success": true,
  "data": {
    "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
    "status": "COMPLETED",
    "progress_percent": 100,
    "itinerary_id": "88776655-4433-2211-00ff-eeddccbbaa99",
    "completed_at": "2026-11-11T17:27:14Z"
  }
}
```

- **Response (`200 OK` - 실패 시 `FAILED`)**:

```json
{
  "success": true,
  "data": {
    "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
    "status": "FAILED",
    "progress_percent": 10,
    "error_message": "선택한 일정 기간 내 운영되는 장소 풀(POI)이 부족합니다.",
    "completed_at": "2026-11-11T17:27:05Z"
  }
}
```

#### `GET /trips/{tripId}/generation-jobs`

- **설명**: 해당 여행의 일정 생성 작업 이력 목록을 최신순으로 조회합니다. (`null` 필드는 생략됩니다.)
- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": [
    {
      "job_id": "11223344-5566-7788-99aa-bbccddeeff00",
      "status": "COMPLETED",
      "progress_percent": 100,
      "itinerary_id": "88776655-4433-2211-00ff-eeddccbbaa99",
      "created_at": "2026-11-11T17:27:00Z",
      "started_at": "2026-11-11T17:27:02Z",
      "completed_at": "2026-11-11T17:27:14Z"
    }
  ]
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

#### `PATCH /trips/{tripId}/itineraries/{itineraryId}`

- **설명**: 일정 플랜의 이름(`title`)이나 상태(`status`)를 수정합니다. 요청 바디에서 전달한 필드만 수정되며 `null`인 필드는 유지됩니다.
- **Request Body**:

```json
{
  "title": "제주 가을 힐링 플랜 수정본",
  "status": "DRAFT"
}
```

- **Response (`200 OK`)**:

```json
{
  "success": true,
  "data": {
    "itinerary_id": "88776655-4433-2211-00ff-eeddccbbaa99",
    "version": 1,
    "title": "제주 가을 힐링 플랜 수정본",
    "status": "DRAFT",
    "created_at": "2026-11-11T17:27:14Z"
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

- **설명**: 일정 세부 항목의 시간(`start_time`, `end_time`) 및 예상 비용(`estimated_cost`)을 수정합니다.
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
  "data": {
    "message": "일정 항목이 삭제되었습니다."
  }
}
```

#### `GET /places/search`

- **설명**: 사용자가 일정에 직접 장소를 추가할 수 있도록 장소를 검색합니다.
  - 현재 MVP 구현은 내부 `places` 테이블에서 `keyword` 기반 이름 부분 일치 검색만 지원하며, `latitude`/`longitude`/`radius` 파라미터는 추후 외부 POI 연동 시 확장 예정입니다.
- **Query Parameters**:
  - `keyword` (string, required): 검색 키워드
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
