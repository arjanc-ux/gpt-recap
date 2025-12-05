# Deployment Guide

This document outlines the deployment strategy for the ChatGPT Wrapped application. It covers infrastructure choices, environment configuration, CI/CD pipelines, and operational considerations.

## 1. Overview

- **Infrastructure Provider:** AWS (recommended) or equivalent cloud provider
- **Compute:** ECS Fargate or Kubernetes (EKS); alternative: Render/Heroku for MVP
- **Storage:** Amazon S3 (or compatible) with encryption
- **Database:** Amazon RDS for PostgreSQL
- **Cache/Queue:** Amazon ElastiCache for Redis
- **CI/CD:** GitHub Actions or CircleCI
- **Observability:** CloudWatch, Datadog, or equivalent

## 2. Architecture Diagram

```
+-------------+        +------------------+        +-------------------+
|  Frontend   |        |    API Gateway   |        |  FastAPI Service  |
|  (Next.js)  | <----> |  / Load Balancer | <----> |  (ECS/EKS Pod)    |
+-------------+        +------------------+        +-------------------+
          |                        |                         |
          |                        |                         |
          v                        |                         v
+-------------------+              |              +--------------------+
|  S3 Bucket        | <------------+------------> |  Worker Service     |
|  (Uploads & Cards)|                             |  (Celery + Redis)   |
+-------------------+                             +--------------------+
          |                                                |
          v                                                v
+----------------+                               +-----------------+
| PostgreSQL RDS | <----------------------------> | Redis (Queue)  |
+----------------+                               +-----------------+
```

## 3. Environment Configuration

### Backend Environment Variables

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis connection for Celery |
| `S3_BUCKET_NAME` | Bucket for uploads and cards |
| `S3_REGION` | AWS region for S3 |
| `JWT_SECRET_KEY` | Secret key for JWT tokens |
| `OPENAI_API_KEY` | Optional for advanced enrichment |
| `MAX_UPLOAD_SIZE_MB` | Upload size limit |
| `RAW_UPLOAD_RETENTION_DAYS` | Days to keep raw uploads |

### Frontend Environment Variables

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Backend API URL |
| `NEXTAUTH_URL` | Base URL for NextAuth |
| `NEXTAUTH_SECRET` | Secret for NextAuth |

### Secrets Management

- Use AWS Secrets Manager or Parameter Store
- Rotate keys regularly
- Never commit secrets to the repo

## 4. Deployment Steps

### 4.1 Infrastructure Provisioning (IaC)

1. **VPC & Networking**
   - Create VPC with public/private subnets
   - Configure NAT Gateway for private subnets
   - Set up security groups and NACLs

2. **Database (RDS)**
   - PostgreSQL 15
   - Multi-AZ for production
   - Enable automated backups
   - Apply least-privilege security groups

3. **Redis (ElastiCache)**
   - Single-node for staging, clustered for production
   - Place in private subnet

4. **S3 Bucket**
   - Enable encryption (SSE-KMS)
   - Block public access by default
   - Configure lifecycle policies for raw uploads

5. **Compute**
   - ECS Fargate (recommended) or EKS
   - Define task definitions for API, worker, and frontend

6. **Load Balancer**
   - Application Load Balancer (ALB)
   - HTTPS listener with ACM certificate

7. **CloudFront (optional)**
   - Serve Next.js static assets via CDN

### 4.2 CI/CD Pipeline

1. **GitHub Actions Workflow**
   - Trigger on `main` branch and PRs
   - Steps:
     - Checkout code
     - Install dependencies
     - Run linting & tests
     - Build Docker images
     - Run unit/integration tests
     - Push images to ECR
     - Deploy using ECS deploy step

2. **Docker Images**
   - Backend API image
   - Worker image
   - Frontend image

3. **Versioning**
   - Use semantic versioning (`v1.0.0`)
   - Tag Docker images with git SHA + version

### Sample GitHub Actions Workflow

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
      - name: Install backend deps
        run: |
          cd backend
          pip install -r requirements.txt
      - name: Run backend tests
        run: |
          cd backend
          pytest
      - name: Install frontend deps
        run: |
          cd frontend
          npm install
      - name: Run frontend tests
        run: |
          cd frontend
          npm run test
      - name: Build Docker images
        run: |
          docker build -t backend:ci backend
          docker build -t worker:ci backend
          docker build -t frontend:ci frontend
```

## 5. Deployment Environments

| Environment | Purpose | Branch | Notes |
| --- | --- | --- | --- |
| `dev` | Developer sandbox | feature branches | Optional |
| `staging` | Pre-production testing | `main` | Same config as prod |
| `prod` | Production | `main` tagged releases | High availability |

### Promotion Process

1. Merge to `main`
2. CI runs all tests
3. Deploy to staging
4. Run smoke tests
5. Approve promotion
6. Deploy to production

## 6. Database Migrations

1. Generate migration: `alembic revision --autogenerate -m "description"`
2. Apply migration in CI (staging): `alembic upgrade head`
3. Apply migration during deployment (production)
4. Rollback if needed: `alembic downgrade -1`

**Best Practices:**
- Use zero-downtime migration patterns
- Lock writes when necessary
- Backup DB before major migrations

## 7. Monitoring & Alerts

### Metrics

- API latency (p95/p99)
- Request throughput
- Error rates (4xx, 5xx)
- Worker queue depth
- Upload processing time
- Database connections
- CPU/Memory usage

### Logs

- Centralize logs via CloudWatch Logs
- Use structured logging (JSON)
- Mask sensitive data

### Alerts

- High error rate (>5% for 5 minutes)
- Worker backlog (queue length > threshold)
- Upload processing failures
- Storage usage (>80% bucket quota)

## 8. Backup & Recovery

### Database
- Automated snapshots daily
- Point-in-time recovery enabled
- Monthly manual snapshot retained for 3 months

### S3
- Versioning enabled for uploads and cards
- Lifecycle policy for raw uploads (delete after 30 days)

### Redis
- Multi-AZ replication (production)
- Daily backup (if using ElastiCache snapshot)

## 9. Security Considerations

- Use IAM roles for ECS tasks
- Restrict security groups to necessary ports
- Enforce HTTPS only
- Enable WAF for ALB (rate limits, IP blocking)
- Use AWS KMS for encryption keys
- Rotate secrets through Secrets Manager
- Enable CloudTrail for auditing

## 10. Post-Deployment Checklist

- [ ] Smoke tests pass
- [ ] Upload pipeline verified
- [ ] Metrics dashboards updated
- [ ] Alerting in place
- [ ] Documentation updated
- [ ] Release notes published
- [ ] Rollback plan verified

## 11. Rollback Strategy

1. If deployment fails, revert to previous task definition in ECS/EKS
2. Roll back database migration if necessary
3. Revoke new secrets if compromised
4. Notify stakeholders

## 12. Disaster Recovery

- Multi-AZ database deployment
- Replicate S3 bucket to second region (optional)
- Document RTO/RPO targets
- Run DR drills quarterly

## 13. Scaling Strategy

- Configure auto-scaling policies:
  - Scale API service based on CPU (>70%) or request count
  - Scale workers based on queue depth
  - Scale database vertically when needed
- Use AWS Application Auto Scaling or Kubernetes HPA

## 14. Cost Optimization

- Use reserved instances/Savings Plans for RDS/ECS
- Enable S3 lifecycle policies
- Right-size ECS task memory/CPU
- Monitor data transfer costs
- Turn off unused environments

## 15. Compliance

- Enable CloudWatch logging for API & load balancer
- Store audit logs for 1 year
- Document data retention policies
- Ensure deletion requests are verifiable

## 16. Useful CLI Commands

```bash
# Login to ECR and push image
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <aws-account-id>.dkr.ecr.us-east-1.amazonaws.com

docker tag backend:latest <account>.dkr.ecr.us-east-1.amazonaws.com/chatgpt-wrapped-backend:latest
docker push <account>.dkr.ecr.us-east-1.amazonaws.com/chatgpt-wrapped-backend:latest

# Update ECS service
aws ecs update-service \
  --cluster chatgpt-wrapped \
  --service backend \
  --force-new-deployment
```

## 17. References

- [CHATGPT_WRAPPED_SPEC.md](./CHATGPT_WRAPPED_SPEC.md)
- [IMPLEMENTATION_GUIDE.md](./IMPLEMENTATION_GUIDE.md)
- [CONTRIBUTING.md](./CONTRIBUTING.md)

---

Following this guide ensures consistent, reliable deployments of ChatGPT Wrapped across all environments.
