# 3️⃣ Git 워크플로우(Workflow)

## 논의 내용 및 결정 사항

### Git Branch 전략

- [x] **`main`**: 실제 배포 및 운영을 위한 브랜치 (직접 push/commit 절대 금지)
- [x] **`develop`**: 기능 개발 완료 후 1차로 모여 테스트하는 **개발 통합 브랜치**
- [x] **작업 브랜치**: 개인 기능 개발 및 버그 수정을 위한 브랜치
- [x] **브랜치 명 규칙**: `작업 타입/기능명` (예: `feat/cart-api`, `fix/login-error`)

#### 작업 순서

1. 로컬에서 최신 `develop` 기준으로 새 작업 브랜치 생성
2. 코드 작업 후 커밋(Commit)
3. 원격 저장소로 푸시(Push)
4. GitHub에서 `develop` 브랜치를 대상(base)으로 Pull Request(PR) 생성 및 리뷰 요청
5. 리뷰 완료(승인 2명 이상) 후 `develop` 브랜치로 병합 (`Squash and merge`)
6. 작업이 끝난 원격/로컬 작업 브랜치 삭제
7. 배포 주기 도래 시 `develop`의 내용을 `main`으로 최종 병합

### Git PR

#### 필수 설정

- **Base Branch**: 무조건 `develop`으로 지정 (`main` 지정 금지)
- **Reviewers**: 팀원 지정 (최소 1명 이상의 Approve 필요)
- **Assignees**: 작업자 본인 지정

#### 템플릿 (`.github/pull_request_template.md`)

```markdown
## 📌 작업 개요

- 작업 목적 및 배경을 간단히 작성해주세요.

## 🛠️ 작업 내용

- [ ] 주요 구현 및 변경 사항 1
- [ ] 주요 구현 및 변경 사항 2

## 📸 스크린샷 / 테스트 결과 (선택)

- Postman 결과나 실행 화면 캡처 첨부
```

### 배포

- **📅 적용 일정**
  - **시작일:** 이번 주 금요일부터 (9/11)
  - **주기:** 매일 오전 정기 배포
- **🔄 배포 프로세스**
  - **개발 서버 배포:** `develop` → `main` PR 생성 시 개발 서버로 자동 배포
    - 브랜치 방향: `base: main` ← `compare: develop`
  - **검증 및 테스트:** 개발 서버에서 기능 테스트 진행
  - **운영 서버 배포:** 테스트 통과 후 `main`에 Merge되면 운영 서버로 자동 배포
    - merge: `Create a merge commit`
    - 릴리즈 태그 생성: `Releases` → `Draft a new release` (예: `v1.0.0`)

### 기타

- [x] RDS → 테스트를 위해 public에 설치 예정
- [x] API 명세서 작성

공통 응답 포맷:

```json
{
  "success": true,
  "code": 200,
  "message": "요청에 성공하였습니다.",
  "data": {}
}
```

## 다음 회의까지 할 일

원본에는 두 종류의 ToDoList 소스가 함께 존재합니다.

- 별도 ToDoList 데이터 소스에는 제목이 비어 있는 빈 행 1개가 있습니다.
- 메인 [ToDoList](ToDoList) Linked View는 **`완료 = false`** 필터가 적용되어 있습니다.
- 현재 메인 ToDo 8개가 모두 완료되어, 이 필터 기준 표시되는 항목은 없습니다.

## 다음 회의 일정

📆 9/8(화) 5시
