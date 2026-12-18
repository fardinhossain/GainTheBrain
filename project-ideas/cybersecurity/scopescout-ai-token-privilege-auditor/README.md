# 🛡️ ScopeScout AI: Intelligent API Token Over-Privilege & Least-Privilege Auditor

## Category / Domain
Cybersecurity / Developer Tools

## Date
2026-12-18

## Short Description
ScopeScout AI is a security auditing tool that analyzes application source code to identify the exact API permissions (scopes) required by integrated third-party services (e.g., AWS, Stripe, GitHub, Slack) and compares them against the actual permissions granted to the tokens in use, flagging over-privileged keys and suggesting least-privilege configurations.

## Problem Statement
Developers often provision API tokens with broad permissions (e.g., `AdministratorAccess` or `repo:all`) to avoid development friction or due to a lack of clarity on which specific scopes are required. If these tokens are leaked, the potential blast radius is massive. Existing secret scanners find *where* secrets are, but they don't tell you if the secret has *too much power* based on how the code actually uses it. Manually mapping code calls to documentation-defined scopes is tedious and error-prone.

## Proposed Solution
ScopeScout AI combines static code analysis (AST parsing) with AI-driven documentation mapping. It scans the codebase to identify SDK calls and API requests. It then uses an LLM to correlate these calls with the provider's official documentation to determine the minimum required scopes. Finally, it interfaces with the provider's API (when possible) to check the current token's capabilities, highlighting the "Privilege Gap" and providing a copy-pasteable least-privilege configuration.

## Target Users
- Security Engineers performing audits.
- DevOps/SREs managing infrastructure secrets.
- Backend Developers practicing "Shift Left" security.
- Compliance Officers ensuring adherence to SOC2/ISO27001 (Least Privilege principle).

## Core Features
- **Multi-SDK Static Analysis:** Support for popular SDKs (Boto3, Stripe-node, Octokit, etc.) to extract API method calls.
- **Dynamic Request Interception:** An optional lightweight proxy to capture real-world API usage during integration tests.
- **Scope Mapping Engine:** A database/model that maps specific function calls (e.g., `s3.get_object`) to specific permissions (e.g., `s3:GetObject`).
- **Privilege Gap Dashboard:** A visual representation of "Granted Scopes" vs "Used Scopes."
- **Remediation Generator:** Automatic generation of IAM policies, Scoped Tokens, or OAuth scope lists.

## Advanced Features
- **CI/CD Integration:** Fail builds if a PR introduces code requiring a scope not currently granted to the environment's token.
- **Historical Usage Analysis:** Integration with CloudTrail or provider logs to verify if certain permissions were *ever* used in production.
- **Automatic Token Rotation Advice:** Suggestions for when a token should be rotated based on scope changes.
- **Support for Custom Internal APIs:** Ability to train the model on internal company API documentation to audit internal service-to-service tokens.

## AI/ML Integration
- **NLP Documentation Parser:** Uses LLMs to ingest and update the "Call-to-Scope" mapping by reading online API documentation (OpenAPI specs or HTML docs).
- **Heuristic Usage Prediction:** Predicts if a conditional code path (e.g., an error handler that deletes a resource) is likely to be triggered, helping determine if a "Delete" scope is truly necessary or a risk.
- **Semantic Code Search:** Identifies obfuscated or wrapped API calls that traditional regex-based scanners might miss.

## Suggested Tech Stack
- **Backend:** Python (FastAPI) for heavy lifting and AST analysis (using `ast` or `tree-sitter`).
- **Frontend:** React with Tailwind CSS for the security dashboard.
- **Analysis Engine:** Semgrep or custom Tree-sitter queries for multi-language support.
- **LLM:** OpenAI GPT-4o or Anthropic Claude 3.5 Sonnet (for doc parsing and mapping).
- **Database:** PostgreSQL (to store provider scope maps) and Redis (for task queuing).

## Database Design
- **Providers:** `id, name, doc_url, auth_type (OAuth/IAM/Key)`.
- **Mappings:** `id, provider_id, sdk_method, required_scope, risk_level`.
- **Audits:** `id, project_name, timestamp, total_keys_found, overprivileged_count`.
- **Token_Findings:** `id, audit_id, key_alias, granted_scopes, used_scopes, remediation_step`.

## API Route Ideas
- `POST /api/v1/scan`: Upload a repository URL or zip for analysis.
- `GET /api/v1/audit/{id}`: Retrieve the full breakdown of a specific scan.
- `GET /api/v1/providers`: List supported API providers and their current mapping status.
- `POST /api/v1/verify-token`: Securely check a provided token's current scopes against a known requirement list.

## UI Pages
- **Security Overview:** High-level metrics showing the percentage of over-privileged tokens across the organization.
- **Project Detail View:** List of files, the API calls found in them, and the suggested scope changes.
- **Policy Workbench:** A side-by-side editor showing the current (broad) policy and the new (narrow) policy.
- **Provider Lab:** A tool to test specific SDK methods and see what scopes they trigger.

## MVP Plan
1. Build a static analysis engine for one language (Python) and one provider (AWS S3/IAM).
2. Implement the LLM-based mapping logic to convert Boto3 calls into IAM actions.
3. Create a CLI tool that outputs a JSON report of used vs. unused actions.
4. Build a basic dashboard to visualize the JSON report.

## Future Scope
- Support for Kubernetes Service Accounts and RBAC roles.
- Integration with HashiCorp Vault to automatically provision the suggested dynamic secrets.
- Browser extension to audit OAuth scopes requested by websites during "Login with..." flows.

## Difficulty Level
Advanced (Requires deep understanding of ASTs, security principles, and cross-referencing disparate data sources like docs and code).

## Portfolio Value
- Demonstrates expertise in "Shift Left" security and DevSecOps.
- Shows ability to handle complex data mapping and static analysis.
- Highly relevant to modern cloud-native companies concerned about supply chain and token security.

## Possible Monetization
- **B2B SaaS:** Subscription-based for enterprises to monitor their GitHub/GitLab orgs.
- **Self-Hosted Enterprise:** Licensed version for high-security environments.
- **Freemium CLI:** Free for open-source projects, paid for private repo features.

## Learning Outcomes
- Mastering Abstract Syntax Trees (AST) for code analysis.
- Understanding the complexities of IAM and OAuth 2.0 implementations.
- Implementing AI-driven data extraction from unstructured documentation.
- Building secure handling processes for sensitive metadata.
