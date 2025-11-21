# Team CAT

**SoftBank Hackathon 2025 예선팀 레포**

---

## Repositories

### Demo Application

| Repository | Description | Tech Stack |
|------------|-------------|------------|
| [Demo_web_frontend](https://github.com/sh2025-cat/Demo_web_frontend) | React + TypeScript + Vite 기반 메모 보드 프론트엔드. Tailwind CSS 스타일링, TanStack React Query 상태관리, Docker 멀티스테이지 빌드 지원 | React, TypeScript, Vite, Tailwind CSS |
| [Demo_web_backend](https://github.com/sh2025-cat/Demo_web_backend) | 메모 보드 백엔드 API 서버. Gradle 기반 Java 프로젝트, Docker 컨테이너화 지원 | Java, Gradle, Docker |
| [demo-app](https://github.com/sh2025-cat/demo-app) | 요구사항 구체화를 위한 프로토타입 애플리케이션 | TypeScript |

### CI/CD Dashboard

| Repository | Description | Tech Stack |
|------------|-------------|------------|
| [CICD_web_frontend](https://github.com/sh2025-cat/CICD_web_frontend) | CI/CD 파이프라인 시각화 웹 대시보드. 레포지토리 관리, 배포 상태 모니터링, 6단계 파이프라인 시각화(Testing → Security → Build → Infrastructure → Deployment → Monitoring), Blue/Green 배포 지원 | React, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| [CICD_web_backend](https://github.com/sh2025-cat/CICD_web_backend) | GitHub Actions와 AWS ECS를 연동한 CI/CD 자동화 백엔드. GitHub 워크플로우 조회/실행/취소, AWS ECS 배포 관리, Swagger API 문서 제공 | Spring Boot, Java, AWS SDK |

### Infrastructure as Code

| Repository | Description | Tech Stack |
|------------|-------------|------------|
| [demo-infra-iac](https://github.com/sh2025-cat/demo-infra-iac) | Demo 애플리케이션을 위한 AWS 인프라. VPC, ECS Fargate 클러스터, RDS MySQL, ALB, ECR, Blue/Green 배포, CloudWatch 모니터링, Secrets Manager 연동 | Terraform, AWS |
| [cicd-infra-iac](https://github.com/sh2025-cat/cicd-infra-iac) | CI/CD 대시보드를 위한 AWS 인프라. VPC, ECS Fargate 클러스터, ALB 호스트 기반 라우팅, ECR, Blue/Green 배포, CloudWatch 로깅, S3 원격 상태 관리 | Terraform, AWS |

---

## Tech Stack

| Category | Technologies |
|----------|--------------|
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack React Query |
| **Backend** | Java, Spring Boot, Gradle |
| **Infrastructure** | AWS (VPC, ECS Fargate, ALB, ECR, RDS, CloudWatch, Secrets Manager) |
| **IaC** | Terraform |
| **CI/CD** | GitHub Actions, Docker, AWS CodeDeploy |
