# CI/CD Pipeline

이 문서는 Travel Maker 백엔드(`travel-maker-backend`)의 테스트 자동화, 컨테이너 빌드 및 Google Cloud Run 프로덕션 배포 파이프라인과 환경변수 관리 기준을 정리합니다.

> 실제 GCP 프로젝트 ID, 서비스 계정 이메일, Supabase 연결 호스트 및 운영 Cloud Run URL은 팀 내부 문서(Notion)에서 관리합니다.

## 1. 배포 아키텍처

본 프로젝트는 `release` 브랜치 푸시 시 GitHub Actions를 통해 테스트, Docker 이미지 빌드, Artifact Registry 푸시, Google Cloud Run 배포까지 자동으로 수행합니다.

```mermaid
graph TB
  push["1. release 브랜치 Push 또는 수동 실행"]
  test["2. test Job (Java 17 / ./gradlew test)"]
  auth["3. GCP Workload Identity Federation (OIDC 인증)"]
  build["4. Docker 멀티스테이지 빌드 & Artifact Registry Push"]
  deploy["5. Google Cloud Run 배포 (travel-maker-backend)"]

  push --> test
  test --> auth
  auth --> build
  build --> deploy
```

### 1.1 주요 인프라 구성

| 구분 | 항목 | 구성 |
| --- | --- | --- |
| **Compute** | Google Cloud Run | 서비스명 `travel-maker-backend`, 리전 `asia-northeast3` (서울) |
| **Runtime 스펙** | 리소스 및 스케일링 | CPU `1`, Memory `1Gi`, Min `0` / Max `3`, Timeout `120s`, `--no-cpu-throttling` |
| **Container** | Dockerfile | Temurin 17 멀티스테이지 빌드 (`jdk-jammy` → `jre-jammy`), 비루트(`appuser`) 실행, `SPRING_PROFILES_ACTIVE=prod` |
| **Registry** | Artifact Registry | Docker 저장소 (`<GCP_REGION>-docker.pkg.dev/<GCP_PROJECT_ID>/<GAR_REPOSITORY>`) |
| **Secret** | Secret Manager | DB 비밀번호를 런타임 환경변수(`DB_PASSWORD`)로 마운트 |
| **CI/CD 인증** | Workload Identity Federation | GitHub Actions OIDC 기반 키리스 인증 (`refs/heads/release` 브랜치 제한) |
| **Database** | Supabase PostgreSQL | Seoul 리전, **Session Pooler (`5432`, IPv4 호환)** 연결, HikariCP 최대 풀 크기 `5` |
| **Auth** | Firebase Auth | Google 로그인 ID 토큰 검증 (Cloud Run 런타임 서비스 계정 ADC 사용) |

## 2. 워크플로우 상세 (`.github/workflows/deploy-cloud-run.yml`)

### 2.1 트리거 및 동시성 제어

- **자동 트리거**: `release` 브랜치에 `push` 발생 시 실행합니다.
- **수동 트리거**: GitHub Actions UI의 `workflow_dispatch`로 재배포할 수 있습니다. *(WIF 조건상 반드시 `release` 브랜치에서 실행해야 합니다.)*
- **동시성 제어**: `concurrency` 설정(`cancel-in-progress: false`)으로 진행 중인 배포를 중단하지 않고 순차 처리합니다.

### 2.2 Job 구성

1. **`test` Job**
   - `ubuntu-latest` 환경에서 Temurin Java 17 및 Gradle 캐시를 설정하고 `./gradlew test`를 실행합니다.
   - 테스트가 실패하면 `deploy` Job은 실행되지 않습니다.
2. **`deploy` Job (`needs: test`)**
   - `id-token: write` 권한으로 GitHub OIDC 토큰을 발급받아 GCP Workload Identity Federation으로 인증합니다.
   - `Dockerfile`을 `linux/amd64` 타깃으로 빌드하고 커밋 SHA 태그(`:<github.sha>`)와 `:latest` 태그로 Artifact Registry에 푸시합니다.
   - `google-github-actions/deploy-cloudrun@v2`로 해당 커밋 SHA 이미지를 Cloud Run에 배포하고, 배포 완료 후 GitHub Actions Step Summary에 서비스 URL을 출력합니다.

## 3. 일상 배포 절차

```mermaid
graph LR
  feature["feature / chore 브랜치"]
  main["main 브랜치 (PR 머지)"]
  release["release 브랜치 (Push)"]
  prod["Cloud Run 프로덕션 반영"]

  feature --> main
  main --> release
  release --> prod
```

1. 작업 브랜치의 PR을 코드 리뷰 및 테스트 통과 후 `main`에 병합합니다.
2. 배포할 시점에 `main`의 최신 커밋을 `release` 브랜치로 반영해 원격에 푸시합니다.
3. GitHub **Actions → Deploy to Cloud Run**에서 `test` 및 `deploy` 성공 여부를 확인합니다.
4. 배포 후 스모크 체크를 수행합니다.
   - `GET https://<CLOUD_RUN_URL>/api/v1/users/me` 요청 시 `401 UNAUTHENTICATED` JSON 응답이 반환되면 서버 기동, 보안 필터, DB 연결이 정상입니다.
5. 프론트엔드 도메인이 새로 추가되거나 변경된 경우 아래 2곳을 함께 갱신합니다.
   - GitHub Repository Variable `FRONTEND_ORIGIN` (쉼표로 다중 Origin 지정 가능)
   - Firebase Console → Authentication → Settings → **Authorized domains**

## 4. 환경변수 및 시크릿 관리

비밀번호와 접속 정보는 코드·Wiki에 기록하지 않고 GitHub Repository `Settings → Secrets and variables → Actions`와 GCP Secret Manager로 분리 관리합니다.

### 4.1 GitHub Repository Secrets & Variables

| 구분 | 이름 | 설명 | 기본값 / 비고 |
| --- | --- | --- | --- |
| Secret | `GCP_WORKLOAD_IDENTITY_PROVIDER` | WIF OIDC Provider 리소스 경로 | `projects/<PROJECT_NUMBER>/locations/global/workloadIdentityPools/...` |
| Secret | `GCP_SERVICE_ACCOUNT` | 배포용 GCP 서비스 계정 이메일 | `run.admin`, `artifactregistry.writer`, `iam.serviceAccountUser` |
| Secret | `DB_URL` | Supabase Session Pooler JDBC URL | `jdbc:postgresql://<POOLER_HOST>:5432/postgres?sslmode=require` |
| Secret | `DB_USERNAME` | Supabase Pooler 사용자명 | `postgres.<PROJECT_REF>` |
| Variable | `FRONTEND_ORIGIN` | CORS 허용 프론트엔드 Origin | 쉼표(`,`)로 다중 지정 가능 |
| Variable (선택) | `GCP_PROJECT_ID`, `GCP_REGION`, `CLOUD_RUN_SERVICE`, `GAR_REPOSITORY` | 배포 대상 리소스 재정의 시 사용 | 워크플로우 기본값 존재 |
| Variable (선택) | `FIREBASE_PROJECT_ID`, `DB_PASSWORD_SECRET` | Firebase 프로젝트 / Secret 이름 재정의 시 사용 | 워크플로우 기본값 존재 |
| Variable (선택) | `JPA_DDL_AUTO` | Hibernate DDL 모드 | 기본값 `update` (안정화 후 `validate` 권장) |
| Variable (선택) | `AI_GENERATOR`, `AI_SERVER_BASE_URL` | AI 일정 생성기 모드(`ai` / `stub`) 및 AI 서버 주소 | AI 서버 미연동 시 `stub` 사용 가능 |

### 4.2 GCP Secret Manager

- DB 비밀번호는 GCP Secret Manager 시크릿으로 관리하며, Cloud Run 런타임 서비스 계정에 `roles/secretmanager.secretAccessor` 권한을 부여해 배포 시 `DB_PASSWORD` 환경변수로 주입합니다.
- 비밀번호 변경 시 Secret Manager에 새 버전을 추가한 뒤 재배포하면 `:latest` 버전이 자동 반영됩니다.

## 5. 참고 문서

- [[Git 워크플로우 및 PR 규칙|Git-Convention]]
- [[트러블슈팅 로그|Troubleshooting]]
