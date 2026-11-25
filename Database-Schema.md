# DB 데이터 모델링

## 1. 테이블 목록 (총 11개)

| 도메인 | 테이블명 | 설명 | 비고 |
| --- | --- | --- | --- |
| 사용자 | `users` | 사용자 계정 및 프로필 기본 정보 | 외부 인증 연동 고려 |
| 여행 | `trips` | 그룹 여행 기본 메타데이터 | 목적지, 기간, 예산, 상태 |
| 여행 | `trip_members` | 여행 확정 참여자 및 권한 | N:M 매핑, OWNER 1명 유지 |
| 여행 | `trip_invitations` | 닉네임/이메일 기반 1:1 여행 초대 | PENDING, ACCEPTED 등 상태 추적 |
| 취향 | `user_preference_profiles` | 사용자별 최종 취향 프로파일 | `users`와 1:1 UNIQUE, JSONB |
| 스냅샷 | `trip_member_snapshots` | 일정 생성 시점 참여자 취향 Freeze 보존 | 일정 생성 근거 불변성 유지 |
| 장소 | `places` | 여행지 POI 마스터 및 좌표 정보 | 외부 지도 Place ID 연동 |
| 일정 | `itineraries` | 일정 버전 관리 및 활성 상태 | 여행당 ACTIVE 1개 유지 |
| 일정 | `itinerary_days` | 일정별 일자(Day 1, Day 2...) 정보 |  |
| 일정 | `itinerary_items` | 일자별 방문 장소 및 세부 활동 항목 | 자유시간/이동 지원 (`place_id` NULL 허용) |
| AI | `generation_jobs` | 비동기 AI 일정 생성 작업 및 로그 | 상태(PENDING, RUNNING 등)/결과 분리 |

---

## 2. 테이블 상세 명세

### 1) `users` (사용자 기본 정보)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 사용자 고유 식별자 |
| `firebase_uid` | VARCHAR(128) | UNIQUE | NULL | Firebase 인증 고유 UID |
| `email` | VARCHAR(255) | UNIQUE | NOT NULL | 사용자 이메일 계정 |
| `nickname` | VARCHAR(50) | - | NOT NULL | 사용자 닉네임 |
| `profile_image_url` | TEXT | - | NULL | 프로필 이미지 URL |
| `created_at` | TIMESTAMPTZ | - | NOT NULL | 계정 생성 일시 |
| `updated_at` | TIMESTAMPTZ | - | NOT NULL | 회원 정보 수정 일시 |

### 2) `trips` (여행 기본 정보)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 여행 고유 식별자 |
| `title` | VARCHAR(100) | - | NOT NULL | 여행 이름 및 제목 |
| `destination` | VARCHAR(255) | - | NOT NULL | 여행 목적지 (도시/지역) |
| `start_date` | DATE | - | NOT NULL | 여행 시작일 |
| `end_date` | DATE | - | NOT NULL | 여행 종료일 |
| `budget` | BIGINT | - | NULL | 여행 예상 예산 |
| `currency` | VARCHAR(3) | DEFAULT 'KRW' | NOT NULL | 통화 코드 (KRW, USD 등) |
| `created_by` | UUID | FK (`users.id`) | NOT NULL | 여행 생성자 (Owner) ID |
| `status` | VARCHAR(20) | - | NOT NULL | 여행 상태 (PLANNING, CONFIRMED, COMPLETED 등) |
| `created_at` | TIMESTAMPTZ | - | NOT NULL | 여행 생성 일시 |
| `updated_at` | TIMESTAMPTZ | - | NOT NULL | 여행 정보 수정 일시 |

### 3) `trip_members` (여행 참여자 및 권한)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 참여 정보 고유 식별자 |
| `trip_id` | UUID | FK (`trips.id`) | NOT NULL | 대상 여행 식별자 |
| `user_id` | UUID | FK (`users.id`) | NOT NULL | 참여 사용자 식별자 |
| `role` | VARCHAR(20) | - | NOT NULL | 여행 내 역할 (OWNER, MEMBER) |
| `status` | VARCHAR(20) | DEFAULT 'ACTIVE' | NOT NULL | 참여 상태 (ACTIVE, LEFT) |
| `joined_at` | TIMESTAMPTZ | - | NOT NULL | 참여 확정 일시 |

- 제약 조건: `UNIQUE(trip_id, user_id)`

### 4) `trip_invitations` (1:1 여행 초대)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 초대 고유 식별자 |
| `trip_id` | UUID | FK (`trips.id`) | NOT NULL | 대상 여행 식별자 |
| `invited_by` | UUID | FK (`users.id`) | NOT NULL | 초대를 보낸 사용자 ID |
| `invitee_user_id` | UUID | FK (`users.id`) | NULL | 피초대자 회원 ID |
| `invitee_email` | VARCHAR(255) | - | NULL | 피초대자 이메일 주소 |
| `role` | VARCHAR(20) | DEFAULT 'MEMBER' | NOT NULL | 수락 시 부여 권한 |
| `status` | VARCHAR(20) | DEFAULT 'PENDING' | NOT NULL | 초대 상태 (PENDING, ACCEPTED, REJECTED, CANCELED, EXPIRED) |
| `created_at` | TIMESTAMPTZ | - | NOT NULL | 초대 발송 일시 |
| `expires_at` | TIMESTAMPTZ | - | NOT NULL | 초대 유효 만료 일시 |
| `responded_at` | TIMESTAMPTZ | - | NULL | 수락/거절/취소 응답 일시 |

- 제약 조건: `CHECK (invitee_user_id IS NOT NULL OR invitee_email IS NOT NULL)`
- 인덱스: `UNIQUE(trip_id, invitee_user_id) WHERE status = 'PENDING'`

### 5) `user_preference_profiles` (사용자 최종 취향 프로파일)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 프로파일 고유 식별자 |
| `user_id` | UUID | FK (`users.id`), UNIQUE | NOT NULL | 사용자 식별자 (1:1 관계) |
| `profile_data` | JSONB | - | NOT NULL | 취향 퀴즈 응답 원본 및 선택 태그 (JSONB) |
| `model_name` | VARCHAR(100) | - | NOT NULL | 분석 모델 또는 규칙 버전 (MVP: `rule-based-v1`) |
| `version` | INTEGER | DEFAULT 1 | NOT NULL | 프로파일 갱신 버전 |
| `updated_at` | TIMESTAMPTZ | - | NOT NULL | 최근 프로파일 갱신 일시 |

- 참고: `embedding` (`VECTOR(1536)`) 컬럼은 MVP 범위에서 제외했으며, 추후 벡터 유사도 검색 도입 시 확장할 예정입니다.

### 6) `trip_member_snapshots` (여행별 참여자 취향 Snapshot)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 스냅샷 식별자 |
| `trip_id` | UUID | FK (`trips.id`) | NOT NULL | 대상 여행 식별자 |
| `trip_member_id` | UUID | FK (`trip_members.id`) | NOT NULL | 여행 참여자 식별자 |
| `preference_profile_id` | UUID | FK (`user_preference_profiles.id`) | NOT NULL | 참조한 취향 프로파일 식별자 |
| `profile_snapshot` | JSONB | - | NOT NULL | 생성 시점의 프로파일 데이터 복사본 |
| `created_at` | TIMESTAMPTZ | - | NOT NULL | 스냅샷 저장 일시 |

### 7) `places` (여행 장소 정보)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 장소 식별자 |
| `external_place_id` | VARCHAR(255) | UNIQUE | NULL | 외부 지도 API 고유 ID |
| `name` | VARCHAR(255) | - | NOT NULL | 장소 명칭 |
| `address` | TEXT | - | NULL | 주소 |
| `latitude` | DOUBLE PRECISION | - | NOT NULL | 위도 (WGS84) |
| `longitude` | DOUBLE PRECISION | - | NOT NULL | 경도 (WGS84) |
| `category` | VARCHAR(100) | - | NULL | 장소 유형 (관광지, 맛집, 카페 등) |
| `description` | TEXT | - | NULL | 장소 상세 설명 |
| `image_url` | TEXT | - | NULL | 대표 이미지 URL |
| `created_at` | TIMESTAMPTZ | - | NOT NULL | 장소 등록 일시 |

### 8) `itineraries` (여행 일정 및 버전)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 일정 고유 식별자 |
| `trip_id` | UUID | FK (`trips.id`) | NOT NULL | 대상 여행 식별자 |
| `version` | INTEGER | DEFAULT 1 | NOT NULL | 일정 버전 번호 |
| `title` | VARCHAR(100) | - | NOT NULL | 일정 플랜 제목 |
| `status` | VARCHAR(20) | - | NOT NULL | 일정 상태 (DRAFT, ACTIVE, ARCHIVED) |
| `generation_job_id` | UUID | FK (`generation_jobs.id`) | NULL | 생성 작업 ID |
| `created_by` | UUID | FK (`users.id`) | NOT NULL | 생성 요청 사용자 식별자 |
| `created_at` | TIMESTAMPTZ | - | NOT NULL | 일정 버전 생성 일시 |

- 제약 조건: `UNIQUE(trip_id, version)`

### 9) `itinerary_days` (날짜별 일정)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 일자 식별자 |
| `itinerary_id` | UUID | FK (`itineraries.id`) | NOT NULL | 상위 일정 식별자 |
| `day_number` | INTEGER | - | NOT NULL | 여행 일차 (1, 2, 3...) |
| `date` | DATE | - | NOT NULL | 실제 해당 날짜 |
| `title` | VARCHAR(100) | - | NULL | 일자별 테마/제목 |

### 10) `itinerary_items` (방문 장소 및 활동 세부 항목)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 세부 항목 식별자 |
| `day_id` | UUID | FK (`itinerary_days.id`) | NOT NULL | 소속 일자 식별자 |
| `place_id` | UUID | FK (`places.id`) | NULL | 장소 식별자 (자유시간/이동 시 NULL 허용) |
| `title` | VARCHAR(255) | - | NOT NULL | 활동/방문지 이름 |
| `description` | TEXT | - | NULL | 활동 설명 |
| `start_time` | TIME | - | NULL | 시작 예정 시간 |
| `end_time` | TIME | - | NULL | 종료 예정 시간 |
| `display_order` | INTEGER | - | NOT NULL | 하루 내 방문 순서 |
| `estimated_cost` | BIGINT | DEFAULT 0 | NULL | 예상 비용 |
| `recommendation_reason` | TEXT | - | NULL | AI 추천 및 장소 선정 사유 |

### 11) `generation_jobs` (AI 일정 생성 작업)

| 컬럼명 | 데이터 타입 | 제약 조건 | Nullable | 설명 |
| --- | --- | --- | --- | --- |
| `id` | UUID | PK | NOT NULL | 작업 고유 식별자 |
| `trip_id` | UUID | FK (`trips.id`) | NOT NULL | 대상 여행 식별자 |
| `requested_by` | UUID | FK (`users.id`) | NOT NULL | 생성 요청 사용자 식별자 |
| `status` | VARCHAR(20) | - | NOT NULL | 작업 상태 (PENDING, RUNNING, COMPLETED, FAILED) |
| `progress_percent` | INTEGER | DEFAULT 0 | NOT NULL | 작업 진행률 (0~100) |
| `input_data` | JSONB | - | NOT NULL | AI 입력 데이터 스냅샷 |
| `result_data` | JSONB | - | NULL | AI 모델 응답 결과 원본 |
| `error_message` | TEXT | - | NULL | 오류 내용 |
| `started_at` | TIMESTAMPTZ | - | NULL | 작업 시작 일시 |
| `completed_at` | TIMESTAMPTZ | - | NULL | 작업 완료 일시 |
| `created_at` | TIMESTAMPTZ | - | NOT NULL | 요청 접수 일시 |
