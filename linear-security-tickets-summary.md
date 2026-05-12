# Linear Security Tickets Summary

**Generated:** 2026-05-12
**Purpose:** Deduplication reference for security scan findings

---

## Teams Identified

Key security-relevant teams:
- **Security & IT** (SECIT) — Primary security team
- **Security Requests** (SECREQ) — Security request intake
- **Security Operations** (SECOPS) — Security operations
- **EPD** — Engineering/Product/Design (handles dependency vulns)

---

## Summary Statistics

| Category | Open/Active | Closed/Done | Canceled | Total |
|----------|------------|-------------|----------|-------|
| Vulnerability (labeled) | ~60 | ~35 | ~15 | ~110 |
| Cursor Security Finds | ~35 | 0 | 0 | ~35 |
| XBOW Findings | ~10 | ~1 | 0 | ~11 |
| GETLABS Findings | ~15 | 0 | 0 | ~15 |
| Infra/Wiz Vulns | ~3 | ~20 | 0 | ~23 |
| Pentest Findings | ~5 | 0 | ~2 | ~7 |

---

## OPEN / ACTIVE Tickets (Triage, Todo, In Progress, Backlog, In Review)

### P0/P1 — Urgent/Critical

| ID | Title | Status | Priority | Team |
|----|-------|--------|----------|------|
| SECIT-797 | [Cursor] member-communication: IDOR on Notification Endpoints (Full Patient Data CRUD) | Triage | Urgent | Security & IT |
| SECIT-704 | [RECON] Orchestrator: Scope, State, Scheduling & Agent Coordination | In Progress | Urgent | Security & IT |

### P2 — High Priority

| ID | Title | Status | Priority | Team |
|----|-------|--------|----------|------|
| SECIT-802 | [Cursor] frontend-mono: Overly Broad IAM Roles on member-app-web Cloud Run SA | In Review | High | Security & IT |
| SECIT-833 | [Cursor] data-platform-infra: Privilege Escalation via `resourcemanager.projects.setIamPolicy` | Triage | High | Security & IT |
| SECIT-832 | [Cursor] member-content-services: Shared SA Has `iam.serviceAccountKeyAdmin` at Project Level | Triage | High | Security & IT |
| SECIT-831 | [Cursor] entity-service: SQL Injection via f-string Interpolation in Eligibility Reconciliation | Triage | High | Security & IT |
| SECIT-830 | [Cursor] sre-gitops: All 24 ApplicationSets Use `project: default`, Bypassing AppProject RBAC | Triage | High | Security & IT |
| SECIT-829 | [Cursor] sre-gitops: CI Pipeline Executes PR-Controlled Scripts with Write-Scoped Token | Triage | High | Security & IT |
| SECIT-828 | [Cursor] function-health/website: Sanity CMS Code Snippets — Unsanitized Script Injection | Triage | High | Security & IT |
| SECIT-827 | [Cursor] particle-health-file-service: Overly Permissive Cloud Run SA IAM Roles (12+ admin) | Triage | High | Security & IT |
| SECIT-826 | [Cursor] membership-service: Cross-Environment IAM — Dev SA Granted Staging Invoker Access | Triage | High | Security & IT |
| SECIT-825 | [Cursor] fastnetntlm.py: Command Injection via `shell=True` with Unsanitized Hash File Input | Triage | High | Security & IT |
| SECIT-824 | [Cursor] member-ingest: SA Key Mounted as File in Container at /secrets/sa.json | Triage | High | Security & IT |
| SECIT-823 | [Cursor] carbon (fork): Hardcoded Percy API Tokens in Source and CI | Triage | High | Security & IT |
| SECIT-822 | [Cursor] security-it: Terraform Modules Sourced from Mutable S3 URLs Without Hash Verification | Triage | High | Security & IT |
| SECIT-820 | [Cursor] security-it: Unfiltered Prod Log Sink Exports All Logs (Potential PHI/PII Leakage) | Triage | High | Security & IT |
| SECIT-819 | [Cursor] Health Gorilla services: Secrets Stored as Plaintext `str` Instead of `SecretStr` | Triage | High | Security & IT |
| SECIT-818 | [Cursor] health-gorilla-webhook: JWT `exp` Claim Not Required — Tokens Can Be Permanent | Triage | High | Security & IT |
| SECIT-817 | [Cursor] health-gorilla-webhook: JWT Token Logged in Plaintext | Triage | High | Security & IT |
| SECIT-816 | [Cursor] e2e-integration-tests: `write-all` CI Permissions + Mutable Action Ref | Triage | High | Security & IT |
| SECIT-815 | [Cursor] e2e-integration-tests: Fernet Interservice Key in Git History | Triage | High | Security & IT |
| SECIT-814 | [Cursor] e2e-integration-tests: Firebase OOB Code and Magic Link URL Logged | Triage | High | Security & IT |
| SECIT-813 | [Cursor] e2e-integration-tests: Bearer Token / Firebase JWT Logged in Cleartext in CI | Triage | High | Security & IT |
| SECIT-812 | [Cursor] member-communication: Unauthenticated Push Notification Broadcast | Triage | High | Security & IT |
| SECIT-811 | [Cursor] member-communication: Unauthenticated Iterable Subscriber List Manipulation | Triage | High | Security & IT |
| SECIT-810 | [Cursor] member-communication: Unauthenticated Iterable Email Campaign Triggering | Triage | High | Security & IT |
| SECIT-809 | [Cursor] member-communication: Unauthenticated SMS Sending to Arbitrary Phone Numbers | Triage | High | Security & IT |
| SECIT-808 | [Cursor] [GETLABS] `envsubst` Writes `config.json` Without Input Sanitization | Triage | High | Security & IT |
| SECIT-807 | [Cursor] [GETLABS] CSP `object-src` Not `'none'` — Permits `<object>`/`<embed>` Loading | Triage | High | Security & IT |
| SECIT-806 | [Cursor] [GETLABS] CSP `font-src` Allows Any HTTPS Origin and `data:` URIs | Triage | High | Security & IT |
| SECIT-805 | [Cursor] [GETLABS] CSP `style-src 'unsafe-inline'` Allows CSS Injection | Triage | High | Security & IT |
| SECIT-804 | [Cursor] [GETLABS] Open Redirect via `referrerPath` — Team App | Triage | High | Security & IT |
| SECIT-803 | [Cursor] [GETLABS] Open Redirect via `returnTo` Parameter — Partner App | Triage | High | Security & IT |
| SECIT-801 | [Cursor] frontend-mono: Sentry Org Auth Token Committed to Git | Triage | High | Security & IT |
| SECIT-800 | [Cursor] frontend-mono: OpenTelemetry Bearer Tokens Committed to Git | Triage | High | Security & IT |
| SECIT-799 | [Cursor] member-ingest: Persistent Service Account Key Created via Terraform | Triage | High | Security & IT |
| SECIT-798 | [Cursor] member-communication: Unauthenticated Email Sending to Arbitrary Recipients | Triage | High | Security & IT |
| SECIT-796 | [Cursor] member-communication: No Authentication on Any Endpoint | Triage | High | Security & IT |
| SECIT-795 | [Cursor] HMAC Signing Secret Hardcoded as Plaintext Placeholder Across All Environments | Triage | High | Security & IT |
| SECIT-788 | GKE Master Authorized Networks Open to 0.0.0.0/0 | Triage | High | Security & IT |
| SECIT-790 | Twilio Auth Token Stored in Kubernetes ConfigMap Instead of Secret | Triage | High | Security & IT |
| SECIT-786 | IDOR: Missing Authorization on PATCH /appointment-requests/:id/cancel | Backlog | High | Security & IT |
| SECIT-785 | IDOR: Missing Authorization on GET /appointment/:id/collected-data-raw | Backlog | High | Security & IT |
| SECIT-784 | IDOR: Missing Authorization on GET /appointment/:id/collected-data | Backlog | High | Security & IT |
| SECIT-773 | [GETLABS] Stored HTML Injection / XSS in Partner Portal (PATCH /partner-url/{id}) | Triage | High | Security & IT |
| SECIT-774 | [GETLABS] Stored Link Injection in Partner Portal Patient-Facing Page | Triage | High | Security & IT |
| SECIT-769 | Admin Impersonation Login Page Publicly Accessible — /admin-login | Triage | High | Security & IT |
| SECIT-711 | [GETLABS] Unrestricted File Upload — POST /file accepts SVG, HTML, PHP, JS | Triage | High | Security & IT |
| SECIT-710 | [GETLABS] Stored XSS via SVG upload — CDN serves application/xml without nosniff | Triage | High | Security & IT |
| SECIT-750 | [GETLABS] IDOR Read — Unauthorized Access to Staff User Data | Triage | High | Security & IT |
| SECIT-749 | [GETLABS] Mass Assignment — PIN Field Injection via PATCH /user/staff/:id | Triage | High | Security & IT |
| SECIT-748 | [GETLABS] IDOR Write — Unauthorized Modification of Staff Users | Triage | High | Security & IT |
| SECIT-692 | [XBOW] Authentication Bypass in /login/email — Gift Code Theft Chain | Todo | High | Security & IT |
| SECIT-686 | MCS Unauthenticated PHI Exposure | In Progress | High | Security & IT |
| SECIT-689 | [XBOW] Payment Bypass in Gift Purchase — Unlimited Free Gift Codes | Todo | High (upgraded) | Security & IT |
| SECIT-160 | Hardcoded Secrets in Terraform State Files | In Progress | Medium | Security & IT |
| PLA-1500 | Mobile and Browser Persistent Session Risk | Triage | High | Platform |
| EPD-1849 | Update Particle Health service docker images / dependencies to fix vulnerabilities | Todo | High | EPD |

### P3 — Medium Priority

| ID | Title | Status | Priority | Team |
|----|-------|--------|----------|------|
| SECIT-165 | Vulnerability: LLM – Information Exposure via Prompt Injection | Todo | Medium | Security & IT |
| SECIT-361 | Promo Code Brute-Force Vulnerability Due to Missing Rate Limiting | In Review | Medium | Security & IT |
| SECIT-471 | AI-Chat Vulnerable to Serialization Injection in LangChain | Todo | Medium | Security & IT |
| SECIT-141 | GoLang Vulnerability in Production Environment (CVE-2024-45337) | Todo | Medium | Security & IT |
| SECIT-694 | [XBOW] Internal Guardrail Prompt & Orchestration Metadata Leaked via CopilotKit | Todo | Medium | Security & IT |
| SECIT-693 | [XBOW] Missing Access Control on /medical-docs/version | Todo | Medium | Security & IT |
| SECIT-691 | [XBOW] GraphQL Introspection Enabled + Verbose Error on CopilotKit | Todo | Medium | Security & IT |
| SECIT-690 | [XBOW] Information Disclosure in CopilotKit /info Endpoint | Todo | Medium | Security & IT |
| SECIT-696 | [XBOW] IDOR in Appointment API — Enumeration of Patient Appointments | Todo | Medium | Security & IT |
| SECIT-695 | [XBOW] Auth Tokens Exposed in localStorage — Full Account Takeover | Todo | Medium | Security & IT |
| SECIT-697 | [XBOW] Exposed Developer Tools Page at /devTools | Todo | Medium | Security & IT |
| SECIT-688 | [XBOW] Source Code Disclosure via Exposed Source Map on dev | Todo | Medium | Security & IT |
| SECIT-794 | ExternalDNS SA Has Overly Broad dns.admin Role | Triage | Medium | Security & IT |
| SECIT-793 | Long-Lived GCP Service Account Keys Created Alongside Workload Identity | Triage | Medium | Security & IT |
| SECIT-792 | Missing Network Policy in GKE — Unrestricted Pod-to-Pod Communication | Triage | Medium | Security & IT |
| SECIT-791 | Missing Binary Authorization in GKE Cluster | Triage | Medium | Security & IT |
| SECIT-789 | Missing Application-Layer Secrets Encryption in GKE | Triage | Medium | Security & IT |
| SECIT-787 | IDOR: Missing Authorization on GET /appointment/:id/group | Backlog | Medium | Security & IT |
| SECIT-753 | [GETLABS] Unauthenticated Partner Data Enumeration — 136 production partners | Triage | Medium | Security & IT |
| SECIT-751 | [GETLABS] Sensitive Data Exposure — Lockscreen PIN Stored in Plaintext | Triage | Medium | Security & IT |
| SECIT-772 | [GETLABS] Missing Rate Limiting on POST /lab-sample-guidelines | Triage | Medium | Security & IT |
| SECIT-771 | [GETLABS] Missing Rate Limiting on POST /routing-groups | Triage | Medium | Security & IT |
| SECIT-747 | [XBOW][EZRA] DOM XSS in Homepage via lucid_core Parameter | Backlog | Medium | Security & IT |
| SECIT-744 | [XBOW][EZRA] DOM XSS in /care-team via lucid_core Parameter | Backlog | Medium | Security & IT |
| SECIT-746 | [XBOW][EZRA] Reflected XSS in /en-gb/care-team via lucid_core Parameter | Backlog | Medium | Security & IT |
| SECIT-745 | [XBOW][EZRA] Open Redirect in /care-team via lucid_core Parameter | Backlog | Medium | Security & IT |
| SECIT-740 | [GETLABS] Missing Uniqueness Constraint on Product `key` Field | Triage | Medium | Security & IT |
| SECIT-739 | [GETLABS] Unauthenticated Access to Partner Configuration Data | Triage | Medium | Security & IT |
| SECIT-650 | Exposed Google Maps API Key Enables Access to Gemini AI API | Done | Medium | Security & IT |
| SECOPS-250 | Fix DMARC/SPF email spoofing vulnerabilities on functionhealth.ai/.com | Todo | Low | Security Operations |
| SECIT-821 | [Cursor] security-it: Compliance Log Bucket Retention Unlocked | In Progress | Low | Security & IT |

### P4 — Low Priority

| ID | Title | Status | Priority | Team |
|----|-------|--------|----------|------|
| SECIT-178 | Android – Vulnerable dependencies (Pentest) | Todo | Low | Security & IT |
| EPD-32 | Android – Vulnerable dependencies (Pentest) | Todo | Low | EPD |
| SECIT-407 | Missing Permissions-Policy Header | In Review | Low | Security & IT |

---

## CLOSED / DONE Tickets (for deduplication — already resolved)

| ID | Title | Completed | Priority | Team |
|----|-------|-----------|----------|------|
| SECIT-658 | IDOR in Agent Endpoint — Cross-Patient Medical Record Access via `patient_id` | 2026-03-13 | Urgent | Security & IT |
| SECIT-347 | Critical PHI Exposure via Unauthenticated API Endpoint | 2025-12-08 | Urgent | Security & IT |
| SECIT-383 | IDOR in /get-recommendations Exposes User Biomarker Data Without Auth | 2025-12-15 | High | Security & IT |
| SECIT-382 | Unauthenticated User Creation via /api/v1/new-patient (Pre-Account Takeover) | 2026-02-02 | High | Security & IT |
| SECIT-56 | Intercom/Decagon Chat Session Hijack via Unauthenticated PID Access | 2025-06-04 | High | Security & IT |
| SECIT-687 | [XBOW] Missing Access Control in Firebase Storage Bucket | 2026-04-09 | High | Security & IT |
| SECIT-638 | member-app — Internet-facing with initial access vulns and data access | 2026-04-09 | High | Security & IT |
| SECIT-643 | production-admin-app-fe-next-00231-xqq — Internet-facing vulns | 2026-03-03 | High | Security & IT |
| SECIT-517 | production-admin-app-fe-next-00217-mf5 — Internet-facing vulns | 2026-01-21 | High | Security & IT |
| SECIT-402 | production-admin-app-fe-next-00209-kdk — Internet-facing Cloud Run vulns | 2025-12-29 | High | Security & IT |
| SECIT-195 | Publicly exposed Production Cloud Run with initial access vulnerabilities | 2025-09-22 | High | Security & IT |
| SECIT-705 | Internet-facing VM with cleartext cloud keys — Andrei-flash-infra | 2026-04-17 | High | Security & IT |
| SECIT-706 | Internet-facing serverless with initial access vulns — admin-app-backend | 2026-04-17 | High | Security & IT |
| SECIT-770 | Publicly exposed container with validated runtime vulns — enterprise-sftp | 2026-05-11 | High | Security & IT |
| SECIT-657 | basic-ftp MEDIUM vulnerability — admin-app-fe-next | 2026-03-05 | Medium | Security & IT |
| SECIT-404 | Missing Strict-Transport-Security (HSTS) Header | 2026-04-07 | Low | Security & IT |
| SECIT-405 | Missing Referrer-Policy Header | 2026-03-26 | Low | Security & IT |
| SECREQ-626 | Critical Vulnerabilities in React and Next.js | 2025-12-04 | High | Security Requests |
| SECREQ-628 | Critical Vulnerabilities in React and Next.js - FunctionHealth | 2025-12-05 | No priority | Security Requests |
| SECIT-514 | CVE-2026-22028 - HTML Injection in Admin app | Canceled | Medium | Security & IT |
| SECIT-725-735 | Multiple infra vulns (inetutils-telnet, Node.js, telnet, httpd, Windows patches) | 2026-04-24 | High | Security & IT |
| SECIT-660-662 | Missing Critical Windows Server patches (Ezra AI) | 2026-03-12 | High | Security & IT |
| SECIT-659 | Outdated Microsoft 365 on datawarehouse EC2 | 2026-03-12 | High | Security & IT |
| EPD-5640 | Multiple High Severity Vulns in pdf-service-middleware | 2025-07-16 | Low | EPD |
| EPD-5642 | Multiple High Severity Vulns in pdf-service | 2024-12-27 | Low | EPD |
| EPD-4864 | Evaluate sendgrid dependabot security vulnerability | 2025-07-29 | High | EPD |
| DEVOPS-81 | Multiple High Severity Vulns in devops-utility-scripts | 2025-01-22 | No priority | DevOps |
| MCOM-5 | Multiple High Severity Vulns in mso-utils | 2025-04-05 | No priority | Member Comms |

---

## CANCELED Tickets (for reference)

| ID | Title | Team |
|----|-------|------|
| EPD-6517 | High Severity Vulns in biological-calculation-service | EPD |
| EPD-6518 | High Severity Vuln in addon-recommendations | EPD |
| EPD-6621 | Multiple High Severity Vulns in member-crm | EPD |
| EPD-6622 | High Severity Vuln in member-app-mobile | EPD |
| EPD-6624 | Multiple High Severity Vulns in member-results-metrics | EPD |
| EPD-6703 | High Severity Vulns in cloud_functions | EPD |
| EPD-6713 | Multiple High Severity Vulns in twilio-service | EPD |
| EPD-6717 | Multiple High Severity Vulns in google-calendar-service | EPD |
| EPD-6718 | Multiple High Severity Vulns in google-task-service | EPD |
| QA-1 | Multiple High Severity Vulns in member-app-automation | QA |
| AIRD-3 | Multiple High Severity Vulns in data-science-tools | AI R&D |
| SRD-13 | High Severity Vulns in ai-health-summary | self-reported-data |
| SECIT-164 | Vulnerable dependencies in use (Pentest) | Security & IT |
| SECIT-71 | Username Enumeration via Password Reset Endpoint | Security & IT |
| SECIT-52 | Use of Personal Email Addresses in Slack | Security & IT |
| SECIT-197 | Publicly readable bucket (allows direct anonymous read) | Security & IT |
| SECIT-403 | Missing Content-Security-Policy (CSP) Header | Security & IT |
| SECIT-140 | Exposed Prometheus Metrics | Security & IT |

---

## Vulnerability Categories Present in Linear

Use these for deduplication when filing new scan findings:

| Category | Example Identifiers | Count |
|----------|-------------------|-------|
| **IDOR / Broken Access Control** | SECIT-383, SECIT-658, SECIT-797, SECIT-750, SECIT-748, SECIT-784-787, SECIT-696 | ~12 |
| **Unauthenticated Endpoints / Missing Auth** | SECIT-347, SECIT-382, SECIT-796, SECIT-798, SECIT-809-812, SECIT-693, SECIT-753 | ~12 |
| **XSS (Stored/Reflected/DOM)** | SECIT-710, SECIT-709, SECIT-773, SECIT-828, SECIT-747, SECIT-744, SECIT-746, SECIT-805 | ~8 |
| **Hardcoded Secrets / Credentials** | SECIT-160, SECIT-795, SECIT-801, SECIT-800, SECIT-815, SECIT-823, SECIT-819 | ~7 |
| **SQL Injection** | SECIT-831 | 1 |
| **Command Injection** | SECIT-825 | 1 |
| **Prompt Injection / LLM** | SECIT-165, SECIT-694 | 2 |
| **Overly Broad IAM / Privilege Escalation** | SECIT-802, SECIT-827, SECIT-832, SECIT-833, SECIT-788, SECIT-794 | ~6 |
| **Open Redirect** | SECIT-803, SECIT-804, SECIT-745 | 3 |
| **Infra Vulnerabilities (CVEs, Patches)** | SECIT-725-735, SECIT-660-662, SECIT-737, SECIT-770, SECIT-743 | ~15 |
| **Dependency Vulnerabilities** | SECIT-178, EPD-32, SECIT-164, SECIT-471, EPD-* series | ~20 |
| **CI/CD Security** | SECIT-816, SECIT-822, SECIT-829, SECIT-830 | 4 |
| **Secrets in Logs** | SECIT-813, SECIT-814, SECIT-817 | 3 |
| **Session / Auth Token Issues** | SECIT-695, SECIT-692, SECIT-818, PLA-1500 | 4 |
| **Missing Security Headers** | SECIT-404, SECIT-405, SECIT-407, SECIT-403, SECIT-708 | 5 |
| **DMARC/SPF/Email** | SECOPS-250 | 1 |
| **Payment Bypass** | SECIT-689 | 1 |
| **File Upload** | SECIT-711 | 1 |
| **Information Disclosure** | SECIT-688, SECIT-690, SECIT-697, SECIT-712, SECIT-738, SECIT-768, SECIT-775 | ~7 |
| **Mass Assignment** | SECIT-749 | 1 |
| **Rate Limiting Missing** | SECIT-361, SECIT-771, SECIT-772 | 3 |

---

## Repositories with Known Vulnerabilities

From Cursor Security Review Agent findings (SECIT-795 through SECIT-833):
- `frontend-mono` (member-app-web)
- `member-communication`
- `member-ingest`
- `member-content-services`
- `entity-service`
- `sre-gitops`
- `function-health/website`
- `particle-health-file-service`
- `membership-service`
- `e2e-integration-tests`
- `health-gorilla` (webhook + services)
- `data-platform-infra`
- `security-it` (Terraform)
- `getlabs-frontend`
- `carbon` (fork)
- `fastnetntlm`

From XBOW scanner findings:
- `member-app-mid.dev.functionhealth.com`
- `ai-chat-runtime.dev.functionhealth.com`
- `my.dev.functionhealth.com`
- `www.ezra.com`

From GETLABS assessment:
- `internal.api.getlabs-sandbox.com`
- `internal.api.getlabs.com`
- `app.getlabs-sandbox.com`
- `public.getlabs-sandbox.com`
