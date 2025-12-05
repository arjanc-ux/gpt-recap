# Changelog

All notable changes to the ChatGPT Wrapped project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Complete specification document (CHATGPT_WRAPPED_SPEC.md)
- Implementation guide for developers
- Sample ChatGPT export with 10 conversations
- Reference metrics for testing
- Comprehensive documentation (README, CONTRIBUTING, DEPLOYMENT)
- Security and privacy policy templates
- .gitignore covering Python, Node, and common tooling

### Changed
- N/A

### Deprecated
- N/A

### Removed
- N/A

### Fixed
- N/A

### Security
- N/A

---

## [1.0.0] - YYYY-MM-DD (Future Release)

### Added
- Backend: FastAPI application with authentication
- Backend: Upload endpoint with S3 integration
- Backend: Parser for ChatGPT exports
- Backend: Celery workers for async processing
- Backend: Metrics computation engine
- Backend: Share card generator (SVG to PNG)
- Backend: Deletion and export endpoints
- Frontend: Next.js 14 application with App Router
- Frontend: Upload wizard with consent flow
- Frontend: Interactive report page with charts
- Frontend: Share modal with PII redaction toggle
- Frontend: Settings page with delete/export options
- Database: PostgreSQL schema with migrations
- Infrastructure: Docker Compose for local development
- Infrastructure: AWS deployment configurations
- Tests: Unit tests for parser and metrics
- Tests: Integration tests for upload flow
- Tests: E2E tests for user flows
- Documentation: API documentation (Swagger/OpenAPI)
- CI/CD: GitHub Actions workflow

### Security
- JWT-based authentication
- Bcrypt password hashing
- S3 encryption at rest (SSE-KMS)
- PostgreSQL encryption at rest
- HTTPS enforcement
- Rate limiting on API endpoints
- PII detection and redaction
- Audit logging for sensitive operations

---

## Version Guidelines

### Types of Changes

- **Added** for new features
- **Changed** for changes in existing functionality
- **Deprecated** for soon-to-be removed features
- **Removed** for now removed features
- **Fixed** for any bug fixes
- **Security** for vulnerability fixes

### Version Numbering

Given a version number MAJOR.MINOR.PATCH:

- **MAJOR**: Incompatible API changes
- **MINOR**: Backwards-compatible functionality
- **PATCH**: Backwards-compatible bug fixes

### Release Process

1. Update CHANGELOG.md with release date
2. Commit: `git commit -am "Release v1.0.0"`
3. Tag: `git tag -a v1.0.0 -m "Version 1.0.0"`
4. Push: `git push origin main --tags`
5. Create GitHub release with notes
6. Deploy to production

---

## Template for New Releases

```markdown
## [X.Y.Z] - YYYY-MM-DD

### Added
- Feature description

### Changed
- Change description

### Deprecated
- Deprecated feature

### Removed
- Removed feature

### Fixed
- Bug fix description

### Security
- Security fix description
```

---

[Unreleased]: https://github.com/OWNER/chatgpt-wrapped/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/OWNER/chatgpt-wrapped/releases/tag/v1.0.0
