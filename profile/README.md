# Meeny

크루 단위로 모임 일정과 지출·정산을 관리하는 서비스.

## Repositories

| Repo | 역할 | 주요 스택 |
|---|---|---|
| [backend](https://github.com/meeny-team/backend) | REST API 서버 | Spring Boot 3.5 (Java 21), PostgreSQL, Flyway |
| [frontend](https://github.com/meeny-team/frontend) | 모바일 앱 | React Native 0.85, TypeScript |
| [infrastructure-as-code](https://github.com/meeny-team/infrastructure-as-code) | 운영 IaC | Terraform, AWS (S3, IAM 등) |

## Branch / PR 정책

- `main` 은 release baseline — 배포 직전에만 머지
- 일상 작업은 `dev` 에서 `feat/*` · `chore/*` · `fix/*` · `refactor/*` · `test/*` 로 분기
- 모든 PR 은 `dev` 를 base 로
- 머지 후 head 브랜치는 자동 삭제됨 (Settings → Automatically delete head branches)

## CI

각 repo 의 `.github/workflows/ci.yml` 가 push / PR 시 자동 실행:

- **backend** — `./gradlew build` (compile + test)
- **frontend** — `tsc --noEmit` (strict) + ESLint / Jest (informational)
- **infrastructure-as-code** — `terraform fmt -check` + `init -backend=false` + `validate`

## 인프라 메모

- 이미지 업로드: S3 presigned PUT (10분) + 백엔드가 응답 시 자동 서명하는 GET (60분). 버킷은 완전 private.
- IaC repo 의 `main` 은 학습 자료 보존, 운영 모듈은 `dev` / `feat/*` 위에 누적.
