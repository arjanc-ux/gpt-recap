# Security Policy

## Supported Versions

Security updates are applied to the following versions:

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take the security of ChatGPT Wrapped seriously. If you discover a security vulnerability, please follow these steps:

### 1. Do Not Open a Public Issue

**DO NOT** create a public GitHub issue for security vulnerabilities. This could expose users to risk before a fix is available.

### 2. Report via Email

Send vulnerability details to: **security@example.com**

Include:
- Type of vulnerability
- Full path of affected source file(s)
- Location of the affected source code (tag/branch/commit or direct URL)
- Step-by-step instructions to reproduce
- Proof-of-concept or exploit code (if possible)
- Impact assessment
- Suggested fix (if you have one)

### 3. Response Timeline

- **Acknowledgment**: Within 48 hours
- **Initial assessment**: Within 7 days
- **Fix timeline**: 30 days for critical issues, 90 days for others
- **Public disclosure**: After fix is deployed and users have time to update

### 4. Recognition

- We maintain a security hall of fame for responsible disclosure
- Credit will be given in release notes (unless you prefer to remain anonymous)

## Security Best Practices for Developers

### Authentication & Authorization

- Always use JWT tokens for API authentication
- Set appropriate token expiration times
- Validate all inputs on both client and server
- Use role-based access control (RBAC) where applicable

### Data Protection

- Encrypt all data at rest (database, S3)
- Use TLS 1.2+ for all data in transit
- Hash passwords with bcrypt (12+ rounds)
- Never log sensitive data (passwords, tokens, PII)

### Upload Security

- Validate file types and sizes before processing
- Scan uploaded files for malware (if applicable)
- Use signed URLs with expiration for S3 access
- Rate limit upload endpoints

### API Security

- Implement rate limiting on all endpoints
- Use CORS with specific origins
- Validate and sanitize all inputs
- Use parameterized queries to prevent SQL injection
- Escape outputs to prevent XSS

### Infrastructure Security

- Use AWS IAM roles instead of access keys where possible
- Enable multi-factor authentication (MFA) for all privileged accounts
- Restrict security groups to minimum necessary access
- Enable AWS CloudTrail for audit logging
- Rotate secrets regularly

### Frontend Security

- Sanitize user inputs before rendering
- Use Content Security Policy (CSP) headers
- Implement CSRF protection
- Store JWT tokens in httpOnly cookies (not localStorage)
- Validate data from API responses

### Dependencies

- Regularly update dependencies
- Use `npm audit` / `pip-audit` to check for vulnerabilities
- Pin dependency versions in production
- Monitor security advisories (GitHub Dependabot)

## Security Checklist for Releases

Before every release, verify:

- [ ] All dependencies are up to date
- [ ] No known vulnerabilities in dependencies
- [ ] Security tests pass
- [ ] Secrets are not committed to repository
- [ ] Rate limiting is configured
- [ ] HTTPS is enforced everywhere
- [ ] Database encryption is enabled
- [ ] S3 encryption is enabled
- [ ] Sensitive data is redacted from logs
- [ ] Authentication tests pass
- [ ] Authorization tests pass
- [ ] Input validation tests pass

## Known Security Considerations

### PII in Uploads

Users may upload ChatGPT exports containing personally identifiable information (PII). Our approach:

- Detect common PII patterns (email, phone, SSN)
- Flag sensitive content
- Provide PII redaction option for share cards
- Inform users during consent flow

### Data Deletion

Users can request complete data deletion. Implementation:

- Delete all database records in transaction
- Remove S3 objects (raw uploads, generated cards)
- Log deletion in audit trail (immutable)
- Verify removal via automated tests

### Token Security

JWT tokens are used for authentication:

- Short-lived access tokens (30 minutes)
- Longer-lived refresh tokens (7 days)
- Tokens are httpOnly, secure cookies
- Implement token revocation for logout
- Rotate JWT secret keys periodically

### Upload Processing

Uploads are processed asynchronously by workers:

- Validate JSON structure before parsing
- Limit memory usage during processing
- Use timeouts to prevent infinite loops
- Handle malformed data gracefully
- Log errors without exposing sensitive info

### S3 Bucket Security

- Block all public access by default
- Use signed URLs with short expiration
- Enable versioning for audit trail
- Use lifecycle policies for data retention
- Enable access logging

## Compliance & Standards

- OWASP Top 10 considerations applied
- GDPR-aligned data handling practices
- SOC 2 readiness considerations
- Regular penetration testing (recommended annually)

## Security Tooling

### Static Analysis
- **Backend**: Bandit (Python security linter)
- **Frontend**: ESLint security plugin
- **Dependencies**: Snyk or Dependabot

### Runtime Protection
- **WAF**: AWS WAF or Cloudflare
- **Rate Limiting**: FastAPI Limiter or nginx
- **DDoS Protection**: Cloudflare or AWS Shield

### Monitoring
- **Error Tracking**: Sentry
- **Logging**: CloudWatch with log analysis
- **Intrusion Detection**: GuardDuty (AWS)

## Security Audit History

| Date | Scope | Findings | Status |
| --- | --- | --- | --- |
| TBD | Full audit | N/A | Planned |

## Contact

For security questions or concerns:

- **Email**: security@example.com
- **Response Time**: 48 hours
- **Encryption**: PGP key available on request

## Acknowledgments

We thank the following researchers for responsible disclosure:

- (List will be maintained as reports are received)

## References

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [AWS Security Best Practices](https://aws.amazon.com/architecture/security-identity-compliance/)
