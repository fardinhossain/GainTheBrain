# 🌊 TenantTide AI: Intelligent Multi-Tenant Data Isolation & Leakage Auditor

## Category / Domain
Software Engineering / Cybersecurity / SaaS Architecture

## Date
2026-12-27

## Short Description
TenantTide AI is an automated auditing and monitoring platform designed for multi-tenant SaaS applications. it uses static code analysis and dynamic query interception to ensure that every database interaction is strictly scoped to the correct tenant, preventing catastrophic cross-tenant data leaks caused by missing `tenant_id` filters.

## Problem Statement
In multi-tenant SaaS architectures (specifically those using a shared-database, shared-schema approach), the most common security vulnerability is the accidental omission of a `tenant_id` filter in a database query. A single developer forgetting a `.where('tenant_id', current_tenant)` clause in an ORM or raw SQL query can result in one customer seeing another customer's private data. As applications grow in complexity (hundreds of tables, nested joins, and complex background jobs), manual PR reviews are insufficient to guarantee data isolation.

## Proposed Solution
TenantTide AI provides a two-pronged defense:
1.  **Static Analysis (CI/CD):** A linter that scans the codebase to identify database calls (ORM or raw SQL) that do not explicitly include a tenant scoping mechanism.
2.  **Dynamic Query Audit (Proxy/Middleware):** A lightweight database proxy or ORM middleware that analyzes outgoing SQL queries in real-time. If a query targets a "tenant-aware" table but lacks a tenant filter, the query is blocked or flagged for immediate investigation.
3.  **AI Context Resolution:** Uses an LLM to distinguish between legitimate "Global/Admin" queries (which are supposed to see all data) and "Tenant" queries, reducing false positives in the auditing process.

## Target Users
- **SaaS CTOs & Lead Architects:** To ensure the fundamental security of their multi-tenant architecture.
- **DevSecOps Engineers:** To automate data isolation compliance.
- **Full-Stack Developers:** To get real-time feedback during development about potentially unsafe queries.

## Core Features
- **Tenant-Aware Table Registry:** A configuration system where users define which database tables contain sensitive tenant data.
- **ORM Interceptor:** Middleware for popular ORMs (e.g., Prisma, TypeORM, SQLAlchemy) that inspects every generated query object.
- **SQL Syntax Parser:** A robust parser that breaks down raw SQL strings into AST (Abstract Syntax Trees) to verify the presence of `WHERE` clauses on specific columns.
- **CI/CD Integration:** A CLI tool that fails builds if a non-compliant query pattern is detected in the source code.
- **Leakage Dashboard:** A real-time UI showing "Near Misses" (blocked queries) and potential leakage points detected in the code.

## Advanced Features
- **Implicit Scope Injection:** Automatically injecting `tenant_id` filters into queries based on the current execution context (e.g., AsyncLocalStorage in Node.js).
- **Cross-Join Detection:** Detecting complex joins where one side is tenant-scoped but the other is not, which could lead to Cartesian product leaks.
- **Background Job Auditor:** Specifically auditing asynchronous tasks (Celery, BullMQ, Sidekiq) which are notorious for losing tenant context.
- **Anomaly Detection:** Flagging queries that request an unusually high volume of rows for a single tenant, potentially indicating an internal data scraping attempt.

## AI/ML Integration
- **Contextual Intent Analysis:** An LLM scans the code surrounding a database query to determine if the developer *intended* for it to be a cross-tenant query (e.g., an internal analytics dashboard) or if it's a genuine mistake.
- **Automated Fix Suggestions:** When a leak is detected, the AI generates the corrected code snippet (e.g., adding the missing `.where()` clause) based on the project's specific ORM patterns.
- **Risk Scoring:** Machine learning models rank the "criticality" of a potential leak based on the sensitivity of the table (e.g., `Users` vs. `Settings`).

## Suggested Tech Stack
- **Backend/Logic:** Python (for AST parsing and static analysis) or TypeScript.
- **Database Parsing:** `sqlparse` (Python) or `pg-query-emscripten` (JS) for deep SQL analysis.
- **AI Engine:** OpenAI GPT-4o-mini or a fine-tuned Llama-3 model for code context analysis.
- **Frontend:** React with Tailwind CSS for the audit dashboard.
- **Infrastructure:** Docker for the database proxy container.

## Database Design
- **Audit Logs:** Stores metadata about blocked queries (Timestamp, UserID, Table, Query String, Stack Trace).
- **Table Config:** Stores the sensitivity level and tenant-column name for each table in the target application.
- **Exemption Rules:** Stores approved exceptions (e.g., "Admin analytics service is allowed to query the Payments table without a filter").

## API Route Ideas
- `POST /api/v1/audit/scan`: Receives a code snippet or file path for static analysis.
- `POST /api/v1/proxy/validate`: Receives a raw SQL query from the middleware to validate against policies.
- `GET /api/v1/dashboard/leaks`: Retrieves a list of detected vulnerabilities and blocked queries.
- `PATCH /api/v1/config/tables`: Updates the list of tenant-aware tables.

## UI Pages
- **Security Overview:** High-level metrics on query health and total blocked leak attempts.
- **Vulnerability Explorer:** A drill-down view of specific code files/lines identified as high-risk.
- **Live Query Stream:** A real-time view of queries passing through the auditor with color-coded safety status.
- **Table Sensitivity Mapper:** A UI to toggle which database tables require strict tenant isolation.

## MVP Plan
1.  Build a simple SQL AST parser that can detect the presence of a specific column in a `WHERE` clause.
2.  Create a Node.js/Prisma middleware that sends queries to the parser for validation.
3.  Develop a CLI tool that scans a directory for `.ts` or `.py` files and flags missing filters in common ORM patterns.
4.  Build a basic dashboard to visualize the results of the scan.

## Future Scope
- **Database-Level Integration:** Creating a PostgreSQL extension that performs these checks natively in the database engine.
- **Support for NoSQL:** Extending the logic to MongoDB (filtering by `organizationId`) and DynamoDB.
- **Multi-Cloud Support:** Auditing cross-account data access in AWS/Azure/GCP service configurations.

## Difficulty Level
Advanced

## Portfolio Value
- Demonstrates deep understanding of SaaS architecture, security best practices, and database internals.
- Showcases ability to build developer tools that solve high-stakes business problems (data privacy).
- Highlights proficiency in static analysis, AST parsing, and AI-driven code auditing.

## Possible Monetization
- **B2B SaaS:** Monthly subscription for small-to-medium SaaS companies.
- **Enterprise License:** On-premise deployment for companies with strict data governance requirements.
- **Professional Services:** Audit and remediation consulting for legacy monolith-to-SaaS migrations.

## Learning Outcomes
- Deep mastery of SQL Abstract Syntax Trees (AST) and query parsing.
- Understanding of multi-tenant data isolation patterns (Shared Database vs. Schema-per-Tenant).
- Experience building middleware and CI/CD security integrations.
- Practical application of LLMs in structured code analysis and security auditing.
