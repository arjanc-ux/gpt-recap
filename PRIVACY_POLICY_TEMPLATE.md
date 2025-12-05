# ChatGPT Wrapped Privacy Policy (Template)

_Last updated: {{DATE}}_

This privacy policy explains how ChatGPT Wrapped ("we", "us", "our") collects, uses, and protects your information when you use our products and services. Customize the placeholders and ensure legal review before publishing.

## 1. Information We Collect

### 1.1 Account Information
- Name
- Email address
- Password (hashed using bcrypt)
- Consent timestamps

### 1.2 Uploaded Data
- ChatGPT export files (JSON/ZIP)
- Processed conversation metadata
- Generated analytics and metrics

### 1.3 Usage Data
- IP address
- Browser type/version
- Device information
- Pages visited and actions taken

### 1.4 Optional Data
- OAuth provider IDs
- Payment information (handled by Stripe)

## 2. How We Use Your Information

| Purpose | Data Used |
| --- | --- |
| Provide wrapped reports | Uploaded data, analytics |
| Improve services | Aggregated usage analytics |
| Customer support | Account info, logs |
| Process payments | Billing data (via Stripe) |
| Send notifications | Email address |

## 3. Data Processing

### 3.1 Upload Handling
- Files encrypted at rest (S3 SSE-KMS)
- Raw exports automatically deleted after {{RAW_UPLOAD_RETENTION_DAYS}} days unless user opts in

### 3.2 Metrics Generation
- Conversations parsed into structured data
- Metrics stored in Postgres (encrypted)
- Optional enrichment using third-party APIs (OpenAI)

### 3.3 Sharing Controls
- Shareable cards generated only on demand
- PII redaction toggle available before sharing
- No data shared publicly without explicit action

## 4. Legal Bases for Processing

We process data based on:
- **Consent**: For uploading ChatGPT exports and enrichment
- **Contract**: To provide the service you request
- **Legitimate Interest**: For improving and securing the service
- **Legal Obligation**: To comply with applicable laws

## 5. Data Retention

| Data Type | Retention |
| --- | --- |
| Account data | While account is active + 90 days |
| Raw uploads | {{RAW_UPLOAD_RETENTION_DAYS}} days (auto-delete, unless user opts in) |
| Processed metrics | Until deletion request |
| Audit logs | Minimum 1 year |

## 6. Data Sharing

We do not sell personal data. We may share data with:
- **Service Providers**: Cloud hosting, storage, email, analytics
- **Legal Authorities**: If required by law
- **Third-Party APIs**: Optional enrichment (only with consent)

All third parties are bound by contractual obligations to protect data.

## 7. International Data Transfers

If data is transferred outside your country, we ensure appropriate safeguards (e.g., Standard Contractual Clauses).

## 8. Your Rights

Depending on your jurisdiction (e.g., GDPR), you may have rights to:
- Access your data
- Rectify inaccurate data
- Delete your data
- Restrict processing
- Object to processing
- Data portability
- Withdraw consent

### Exercise Your Rights
Contact: privacy@example.com

We respond within 30 days. Identity verification may be required.

## 9. Data Security

- TLS encryption for all network traffic
- Encryption at rest (Postgres, S3)
- Principle of least privilege for access
- Regular security audits and penetration testing
- Monitoring and intrusion detection

## 10. Children’s Privacy

The service is not intended for individuals under 16. If we learn that personal data of a child has been collected, we will delete it promptly.

## 11. Changes to This Policy

We may update this policy periodically. Significant changes will be notified via email or in-app notification. The "Last updated" date will be revised.

## 12. Contact Us

- **Email**: privacy@example.com
- **Address**: {{COMPANY_ADDRESS}}
- **Data Protection Officer**: {{DPO_NAME}} (if applicable)

## 13. Consent

By using ChatGPT Wrapped, you consent to this Privacy Policy. For uploads, explicit consent is collected during the onboarding flow.

---

**Implementation Notes:**
- Ensure this template is reviewed by legal counsel before publishing.
- Update placeholders: `{{DATE}}`, `{{RAW_UPLOAD_RETENTION_DAYS}}`, `{{COMPANY_ADDRESS}}`, `{{DPO_NAME}}`.
- Publish the policy on the marketing site and link it from onboarding, settings, and footer.
- Version the policy and retain historical copies.
