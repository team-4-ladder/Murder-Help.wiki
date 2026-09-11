## AWS 구조

<img width="750" src="https://github.com/user-attachments/assets/b7e58bd3-3cdf-4694-8787-88813702dfd0" />

<img width="750" src="https://github.com/user-attachments/assets/23dcc8f9-a2f4-4f3d-b878-f7c59843a610" />



## CI / CD 도식화

```mermaid
flowchart TB
    subgraph PR["🐙 GitHub · PR 검증"]
        direction LR
        A["📝 PR 생성<br/>develop / main 대상"]
        B["🧪 CI<br/>프론트 빌드 · Java 테스트"]
        C["✅ 리뷰 승인 · 머지"]
        A --> B -->|"통과"| C
    end

    subgraph CD["⚡ GitHub Actions · CD"]
        direction LR
        D["⚡ CD 시작<br/>레지스트리 로그인 · AWS OIDC 인증"]
        E["🐳 ARM64 이미지 빌드<br/>프론트 + Spring Boot"]
        F["📤 이미지 업로드<br/>태그: 브랜치-커밋SHA"]
        D --> E --> F
    end

    PR -->|"머지 → push"| CD

    GHCR[("📦 GHCR<br/>이미지 보관")]
    ECR[("📦 AWS ECR<br/>배포 이미지 저장")]
    ENV{"🎯 배포 환경 선택"}
    DEV["🧪 develop → dev"]
    PROD["🌐 main → prod"]

    CD -->|"이미지 push"| GHCR
    CD -->|"이미지 push"| ECR
    CD -->|"업로드 완료 후"| ENV
    ENV --> DEV
    ENV --> PROD

    subgraph AWS["☁️ AWS · 배포 명령"]
        direction LR
        LOOKUP["🔎 태그로 EC2 조회<br/>Project=murder-help<br/>Environment=dev / prod"]
        SSM["🛰️ SSM Run Command<br/>대상 EC2에 원격 명령 전달"]
        LOOKUP --> SSM
    end

    DEV --> AWS
    PROD --> AWS

    subgraph EC2["🖥️ EC2 · 컨테이너 교체"]
        direction LR
        PULL["📥 ECR 이미지 pull"]
        REPLACE["🔄 기존 컨테이너 삭제<br/>→ 새 컨테이너 실행<br/>8080 · APP_ENV 설정"]
        CHECK["🧹 이미지 정리<br/>docker ps 확인"]
        PULL --> REPLACE --> CHECK
    end

    AWS -.->|"배포 명령 실행"| EC2
    ECR ==>|"이미지 다운로드"| EC2
    EC2 --> DONE["🏁 CD 완료<br/>Actions가 SSM 명령 성공 확인"]

    classDef github fill:#F3E8FF,stroke:#8B5CF6,color:#3B0764
    classDef image fill:#DBEAFE,stroke:#3B82F6,color:#1E3A8A
    classDef aws fill:#FFF3D6,stroke:#F59E0B,color:#78350F
    classDef done fill:#DCFCE7,stroke:#22C55E,color:#14532D

    class A,B,C,D,ENV,DEV,PROD github
    class E,F,GHCR,ECR,PULL image
    class LOOKUP,SSM,REPLACE,CHECK aws
    class DONE done

    style PR fill:transparent,stroke:#C4B5FD
    style CD fill:transparent,stroke:#93C5FD
    style AWS fill:transparent,stroke:#FCD34D
    style EC2 fill:transparent,stroke:#FCD34D
```