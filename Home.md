# Murder Help

살인청부업자 전용 쇼핑몰 및 실시간 문의 플랫폼 **MurderHelp**의 개발 문서 및 위키 페이지입니다.

---

## 📌 Project Links & Docs

프로젝트 주요 정책 및 규칙 문서는 노션에서 관리됩니다.

| 구분 | 링크 |
| :--- | :--- |
| **회의록** | [노션 회의록 모음](https://app.notion.com/p/teamsparta/3d42dc3ef514803da721e271aa775aca) |
| **코드 컨벤션** | [코드 컨벤션 가이드](https://app.notion.com/p/teamsparta/3d42dc3ef5148002a4f8c53ad7d096bb) |
| **Git Rules** | [Github 브랜치 전략 및 PR 규칙](https://app.notion.com/p/teamsparta/Github-Rules-3d42dc3ef5148088b62ceae3fc76d7a0) |

---

## 🌐 Environment & URLs

| 환경 | Domain | 인프라 구성 | 설명 |
| :--- | :--- | :--- | :--- |
| **Production (운영)** | [https://murderhelp.click/](https://murderhelp.click/) | AWS EC2 (Docker) + RDS + Redis | 실제 배포 및 상용 서비스 환경 |
| **Develop (개발)** | [https://dev.murderhelp.click/](https://dev.murderhelp.click/) | AWS EC2 (Dev) | 기능 통합 및 배포 전 최종 검증 환경 |

---

## 🛠 Architecture & Specifications

* **Service Flow:** [서비스 플로우 및 화면 기획](https://app.notion.com/p/teamsparta/MurderHelp-3d42dc3ef51480e9b3baff4c9e30f848)
* **Frontend Specification:** [MurderHelp 홈페이지 와이어프레임 사양서](MurderHelp-홈페이지-와이어프레임-사양서)
* **Infra & Deployment:** [CI/CD + AWS Infra Architecture](Infra)
* **Database ERD:** [Database ERD](https://github.com/team-4-ladder/Murder-Help/wiki/%F0%9F%97%84%EF%B8%8F-Database-ERD)

---

## 💻 Local Development Quick Tips

로컬 환경 구동 시 프록시 및 의존성 이슈를 방지하기 위해 **Redis ➔ 백엔드 ➔ 프론트엔드** 순서로 실행하는 것을 권장합니다.

### 1. Redis 실행 (캐시 및 Pub/Sub용)
백엔드가 기동될 때 캐시/챗봇 워밍업 로직이 실행되므로 Redis가 먼저 떠 있어야 합니다.
```bash
docker run -d --name redis-server -p 6379:6379 redis:latest
```

### 2. 백엔드(Spring boot) 실행
기본 활성 프로파일이 `local`로 지정되어 있어 별도 옵션 없이 바로 실행 가능합니다.
```bash
./gradlew bootRun
```
* ⚠️ `localhost:6379`에 Redis가 실행 중이지 않으면 캐시 및 챗봇 워밍업 단계에서 연결 에러가 발생합니다.

### 3. 프론트엔드(React) 실행
```bash
cd frontend
pnpm install
pnpm run dev
```
* **접속 주소:** `http://localhost:8443`

