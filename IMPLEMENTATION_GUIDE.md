# Implementation Guide

This guide provides step-by-step instructions for engineering teams implementing the ChatGPT Wrapped application based on the specification in `CHATGPT_WRAPPED_SPEC.md`.

## Prerequisites

Before starting implementation, ensure you have:

1. **Development Environment**
   - Docker Desktop or Docker + Docker Compose
   - Python 3.11 or higher
   - Node.js 18 or higher
   - PostgreSQL client tools
   - Git

2. **Accounts & Services**
   - AWS account (or alternative cloud provider)
   - S3-compatible storage service (AWS S3, MinIO, etc.)
   - OpenAI API key (optional, for enrichment features)
   - SMTP service for emails (optional)

3. **Knowledge Requirements**
   - FastAPI and Python async patterns
   - Next.js 14 App Router
   - PostgreSQL and SQL
   - Redis and Celery
   - Docker containerization

## Phase 1: Project Setup (Sprint 1, Week 1)

### Step 1: Create Project Structure

```bash
mkdir -p backend/{app/{api/v1,core,db,services,worker},alembic/versions,tests}
mkdir -p frontend/{src/{app,components,lib},public}
```

### Step 2: Backend Foundation

1. **Create `backend/requirements.txt`**:
```txt
fastapi[all]==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
alembic==1.12.1
psycopg2-binary==2.9.9
pydantic==2.5.0
pydantic-settings==2.1.0
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6
celery==5.3.4
redis==5.0.1
boto3==1.29.7
tiktoken==0.5.1
```

2. **Create `backend/app/main.py`**:
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.core.config import settings

app = FastAPI(
    title="ChatGPT Wrapped API",
    version="1.0.0",
    docs_url="/docs",
    redoc_url="/redoc"
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.CORS_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

3. **Create `backend/app/core/config.py`**:
```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    DATABASE_URL: str
    REDIS_URL: str
    JWT_SECRET_KEY: str
    S3_BUCKET_NAME: str
    
    class Config:
        env_file = ".env"

settings = Settings()
```

### Step 3: Database Setup

1. **Create `backend/alembic.ini`** (standard Alembic config)
2. **Initialize database models** in `backend/app/db/models.py`
3. **Create first migration**: `alembic revision --autogenerate -m "Initial schema"`
4. **Run migration**: `alembic upgrade head`

### Step 4: Frontend Foundation

1. **Initialize Next.js**:
```bash
cd frontend
npx create-next-app@latest . --typescript --tailwind --app --no-src-dir
```

2. **Install dependencies**:
```bash
npm install axios @tanstack/react-query chart.js react-chartjs-2
```

3. **Create API client** in `frontend/lib/api.ts`

### Step 5: Docker Compose

Create `docker-compose.yml` in project root with services for:
- PostgreSQL
- Redis
- MinIO (S3-compatible storage)
- Backend API
- Celery worker
- Frontend

## Phase 2: Authentication (Sprint 1, Week 2)

### Backend Tasks
1. Create user model with password hashing
2. Implement JWT token generation and validation
3. Create `/api/v1/auth/signup` endpoint
4. Create `/api/v1/auth/login` endpoint
5. Add authentication dependency for protected routes

### Frontend Tasks
1. Create signup page with form validation
2. Create login page
3. Implement JWT storage (httpOnly cookies recommended)
4. Create auth context/provider
5. Add protected route wrapper

### Testing
- Unit tests for password hashing
- Integration tests for signup/login flow
- Frontend E2E test for auth

## Phase 3: Upload Pipeline (Sprint 2)

### Backend Tasks
1. Create upload endpoint accepting multipart files
2. Implement file validation (size, type)
3. Store file to S3 with encryption
4. Create import record in database
5. Enqueue parsing job

### Worker Tasks
1. Set up Celery with Redis
2. Create parsing task that:
   - Downloads file from S3
   - Validates JSON structure
   - Extracts conversations and messages
   - Estimates tokens
   - Stores in database
3. Update import status throughout process

### Frontend Tasks
1. Create upload wizard with 3 steps
2. Add consent checkbox
3. Implement file drag-and-drop
4. Show upload progress
5. Poll status endpoint

### Testing
- Unit tests for parser with sample exports
- Integration test: upload → parse → verify DB
- Load test with 100MB file

## Phase 4: Analytics & Reports (Sprint 3)

### Backend Tasks
1. Create metrics computation service:
   - Top prompts extraction
   - Topic clustering (keyword-based MVP)
   - Time-of-day analysis
   - Token aggregation
   - Conversation statistics
2. Store computed metrics in cache table
3. Create report endpoint

### Frontend Tasks
1. Create report page layout
2. Implement metric tiles
3. Add interactive charts (Chart.js/Recharts):
   - Time heatmap
   - Topic bar chart
   - Prompt frequency
4. Add search/filter for prompts

### Testing
- Unit tests for metric calculations
- Verify against reference output
- Visual regression tests for charts

## Phase 5: Share Cards (Sprint 3)

### Backend Tasks
1. Create SVG templates for cards
2. Implement SVG → PNG conversion
3. Store generated images in S3
4. Add PII detection service
5. Implement redaction option

### Frontend Tasks
1. Create share modal
2. Add template selection
3. Implement redaction toggle
4. Add social media share buttons
5. Show preview before sharing

### Testing
- Visual tests for card rendering
- Verify redaction works correctly
- Test on multiple social platforms

## Phase 6: Privacy & Deletion (Sprint 4)

### Backend Tasks
1. Create deletion endpoint
2. Implement cascade delete (DB + S3)
3. Add audit logging
4. Create export endpoint
5. Add consent management

### Frontend Tasks
1. Create settings page
2. Add delete confirmation flow
3. Implement export download
4. Show consent history

### Testing
- Verify complete data removal
- Test audit log entries
- Export data format validation

## Best Practices

### Code Quality
- Use type hints in Python (mypy)
- Enable strict TypeScript mode
- Write docstrings for all public functions
- Follow PEP 8 (Python) and ESLint rules (TypeScript)

### Security
- Never log sensitive data
- Use parameterized queries
- Validate all inputs
- Rate limit API endpoints
- Rotate secrets regularly

### Performance
- Index database columns used in queries
- Use connection pooling
- Implement caching where appropriate
- Optimize worker task execution
- Use CDN for static assets

### Testing
- Aim for >80% code coverage
- Write integration tests for critical paths
- Include edge cases in unit tests
- Run security scans (Bandit, npm audit)
- Performance test worker queues

## Deployment Checklist

- [ ] Environment variables configured
- [ ] Database migrations applied
- [ ] S3 bucket created with encryption
- [ ] Redis instance provisioned
- [ ] SSL certificates installed
- [ ] CORS origins configured
- [ ] Rate limiting enabled
- [ ] Monitoring and alerting set up
- [ ] Backup strategy implemented
- [ ] Secrets rotated from defaults

## Common Issues & Solutions

### Database Connection Errors
- Verify DATABASE_URL format
- Check network connectivity
- Ensure PostgreSQL is running
- Verify credentials

### Worker Not Processing Jobs
- Check Redis connectivity
- Verify Celery configuration
- Check worker logs
- Ensure queue names match

### S3 Upload Failures
- Verify bucket permissions
- Check IAM role/credentials
- Ensure bucket exists
- Verify endpoint URL

### Frontend API Errors
- Check CORS configuration
- Verify API URL in frontend
- Check network tab for errors
- Ensure JWT token is sent

## Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Next.js Documentation](https://nextjs.org/docs)
- [Celery Documentation](https://docs.celeryq.dev/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [SQLAlchemy ORM](https://docs.sqlalchemy.org/)

## Support

For implementation questions:
1. Check the main specification (`CHATGPT_WRAPPED_SPEC.md`)
2. Review this implementation guide
3. Search existing issues
4. Open a new issue with detailed context

Remember: The specification is the source of truth. When in doubt, refer back to `CHATGPT_WRAPPED_SPEC.md` for requirements, acceptance criteria, and design decisions.
