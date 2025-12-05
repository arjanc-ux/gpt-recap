# Contributing to ChatGPT Wrapped

Thank you for your interest in contributing to ChatGPT Wrapped! This document provides guidelines and instructions for contributing to the project.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Code Standards](#code-standards)
- [Testing Guidelines](#testing-guidelines)
- [Pull Request Process](#pull-request-process)
- [Issue Reporting](#issue-reporting)

## Code of Conduct

This project adheres to a code of professional conduct. By participating, you are expected to:

- Be respectful and inclusive
- Accept constructive criticism gracefully
- Focus on what is best for the community
- Show empathy towards other community members

## Getting Started

### Prerequisites

Before you begin, ensure you have:

- Git installed and configured
- Docker and Docker Compose
- Python 3.11+ (for backend work)
- Node.js 18+ (for frontend work)
- A GitHub account

### Fork and Clone

1. Fork the repository on GitHub
2. Clone your fork locally:

```bash
git clone https://github.com/YOUR-USERNAME/chatgpt-wrapped.git
cd chatgpt-wrapped
```

3. Add upstream remote:

```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/chatgpt-wrapped.git
```

### Set Up Development Environment

1. Copy environment variables:

```bash
cp .env.example .env
```

2. Start services with Docker Compose:

```bash
docker-compose up -d
```

3. Verify setup:

```bash
# Check backend
curl http://localhost:8000/health

# Check frontend
curl http://localhost:3000
```

## Development Workflow

### Branch Strategy

We follow GitHub Flow:

```
main
├── feature/add-user-profile
├── bugfix/fix-upload-validation
├── hotfix/security-patch
└── docs/update-api-documentation
```

### Creating a Feature Branch

```bash
# Sync with upstream
git checkout main
git pull upstream main

# Create feature branch
git checkout -b feature/your-feature-name
```

### Making Changes

1. **Make your changes** in focused, logical commits
2. **Test your changes** thoroughly
3. **Update documentation** if needed
4. **Add tests** for new functionality

### Commit Messages

Follow the Conventional Commits format:

```
type(scope): short description

Longer description if needed

Fixes #123
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `style`: Code style (formatting, missing semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**

```bash
git commit -m "feat(api): add user profile endpoint"
git commit -m "fix(parser): handle malformed timestamps correctly"
git commit -m "docs: update API documentation for uploads"
```

## Code Standards

### Python (Backend)

**Style Guide:** PEP 8

**Tools:**
- `black` for formatting
- `isort` for import sorting
- `mypy` for type checking
- `pylint` for linting

**Run checks:**

```bash
cd backend
black .
isort .
mypy app/
pylint app/
```

**Type Hints:**

```python
def process_conversation(convo: dict) -> Conversation:
    """Process a conversation from the export.
    
    Args:
        convo: Raw conversation dictionary
        
    Returns:
        Processed Conversation model
    """
    pass
```

### TypeScript (Frontend)

**Style Guide:** Airbnb TypeScript Style Guide

**Tools:**
- `prettier` for formatting
- `eslint` for linting
- TypeScript strict mode

**Run checks:**

```bash
cd frontend
npm run lint
npm run type-check
npm run format
```

**Component Structure:**

```typescript
interface ComponentProps {
  title: string;
  onSubmit: (data: FormData) => void;
}

export function Component({ title, onSubmit }: ComponentProps) {
  // Implementation
}
```

### Documentation

- Use clear, concise language
- Include code examples
- Update docstrings when changing functions
- Keep README.md and CHATGPT_WRAPPED_SPEC.md in sync

## Testing Guidelines

### Backend Tests

**Location:** `backend/tests/`

**Run tests:**

```bash
cd backend
pytest
pytest --cov=app tests/  # With coverage
```

**Test structure:**

```python
def test_parse_conversation():
    """Test conversation parsing with valid input."""
    sample_data = load_sample_export()
    result = parse_conversation(sample_data['conversations'][0])
    
    assert result.id is not None
    assert result.title == "Expected Title"
    assert len(result.messages) > 0
```

### Frontend Tests

**Location:** `frontend/__tests__/`

**Run tests:**

```bash
cd frontend
npm test
npm test -- --coverage  # With coverage
```

**Test structure:**

```typescript
describe('UploadWizard', () => {
  it('renders upload form', () => {
    render(<UploadWizard />);
    expect(screen.getByText('Upload ChatGPT Export')).toBeInTheDocument();
  });
});
```

### Integration Tests

Integration tests should cover the full flow:

```python
def test_upload_to_report_flow():
    """Test complete flow from upload to report generation."""
    # 1. Upload file
    response = client.post('/api/v1/uploads', files={'file': sample_file})
    upload_id = response.json()['upload_id']
    
    # 2. Wait for processing
    wait_for_status(upload_id, 'done', timeout=300)
    
    # 3. Fetch report
    report = client.get(f'/api/v1/reports/{user_id}?period=2024')
    
    # 4. Verify metrics
    assert report.json()['summary']['total_messages'] == expected_count
```

### Test Coverage Requirements

- **Minimum coverage:** 80%
- **Critical paths:** 95%+ coverage required
- **Parser logic:** 100% coverage required

## Pull Request Process

### Before Submitting

1. **Sync with upstream:**

```bash
git fetch upstream
git rebase upstream/main
```

2. **Run all checks:**

```bash
# Backend
cd backend
pytest
black --check .
mypy app/

# Frontend
cd frontend
npm test
npm run lint
npm run type-check
```

3. **Update documentation** if needed

### PR Template

When opening a PR, include:

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How was this tested?

## Checklist
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] All tests pass
- [ ] Code follows style guidelines
- [ ] No new warnings
```

### Review Process

1. Automated checks must pass
2. At least one approval required
3. No unresolved comments
4. Up-to-date with main branch

### After Merge

1. Delete your feature branch:

```bash
git branch -d feature/your-feature-name
git push origin --delete feature/your-feature-name
```

2. Update your local main:

```bash
git checkout main
git pull upstream main
```

## Issue Reporting

### Bug Reports

Include:

- Clear, descriptive title
- Steps to reproduce
- Expected vs actual behavior
- Environment details (OS, browser, versions)
- Screenshots if applicable
- Error logs

**Template:**

```markdown
**Describe the bug**
A clear description

**To Reproduce**
1. Go to '...'
2. Click on '...'
3. See error

**Expected behavior**
What should happen

**Environment:**
- OS: [e.g., macOS 13]
- Browser: [e.g., Chrome 120]
- Version: [e.g., 1.0.0]

**Additional context**
Any other relevant information
```

### Feature Requests

Include:

- Clear, descriptive title
- Problem being solved
- Proposed solution
- Alternatives considered
- Impact on existing features

### Security Issues

**DO NOT** open public issues for security vulnerabilities.

Email security concerns to: security@example.com

## Development Tips

### Debugging

**Backend:**

```bash
# Run with debugger
cd backend
python -m pdb app/main.py

# Enable debug logging
export LOG_LEVEL=DEBUG
```

**Frontend:**

```bash
# Run with debug logging
cd frontend
DEBUG=* npm run dev
```

### Database Migrations

```bash
cd backend

# Create migration
alembic revision --autogenerate -m "description"

# Apply migration
alembic upgrade head

# Rollback
alembic downgrade -1
```

### Celery Workers

```bash
# Run worker with auto-reload (development)
cd backend
watchmedo auto-restart -d app/ -p '*.py' -- celery -A app.worker.celery worker --loglevel=info
```

## Getting Help

- **Documentation:** Check `CHATGPT_WRAPPED_SPEC.md` and `IMPLEMENTATION_GUIDE.md`
- **Discussions:** Use GitHub Discussions for questions
- **Issues:** Search existing issues before creating new ones
- **Community:** Join our community chat (link TBD)

## Recognition

Contributors are recognized in:
- GitHub contributors page
- CONTRIBUTORS.md file (auto-generated)
- Release notes for significant contributions

Thank you for contributing to ChatGPT Wrapped! 🎉
