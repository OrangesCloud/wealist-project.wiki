# 📋 프로젝트 종합 문서

> 이 Wiki는 README에서 다루기 어려운 상세 문서들을 정리한 공간입니다.

## 🏗️ 아키텍처 & 인프라

### Infrastructure as Code

**🔗 Infrastructure Repository**:* [wealist-terraform-prod](https://github.com/OrangesCloud/wealist-terraform-prod.git)

**📋 상세 아키텍처 문서**: [ARCHITECTURE.md](https://github.com/OrangesCloud/wealist-terraform-prod/blob/main/ARCHITECTURE.md)
- 상세 아키텍처 문서 주요 내용
- [1. 전체 인프라 개요]
- [2. VPC 및 네트워크 구조]
- [3. Frontend (S3 + CloudFront + Route53)]
- [4. Backend (EC2 + ALB + ASG)]
- [5. Database (RDS PostgreSQL)]
- [6. Cache (ElastiCache Redis)]
- [7. CI/CD (CodeDeploy + ECR)]
- [8. Security Groups 관계도]
- [9. IAM Roles 및 권한]


## 📚 기술 문서

### API 명세서


### 기능 명세서


## 🔧 트러블슈팅

### 개발자별 경험담
- [@A - AWS ECS 배포 이슈 해결](링크)
- [@B - Redis 캐싱 최적화](링크)
- [@C - DB 성능 튜닝 경험](링크)

### 카테고리별 이슈
- [배포 관련 이슈들](링크)
- [성능 최적화 사례들](링크)
- [보안 이슈 대응 기록](링크)