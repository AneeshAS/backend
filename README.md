# zen-pharma-backend

Backend monorepo for the Zen Pharma platform. Seven services use Java 17 and Spring Boot, and the notification service uses Node.js. The lab deploys to Amazon EKS in Sydney (`ap-southeast-2`) through Argo CD.

> **Companion repos:**
> - [`AneeshAS/infra`](https://github.com/AneeshAS/infra) for Terraform and EKS bootstrap
> - [`AneeshAS/frontend`](https://github.com/AneeshAS/frontend) for the React frontend
> - [`AneeshAS/gitops`](https://github.com/AneeshAS/gitops) for Argo CD Applications and Helm values

---

## Services

| Service | Description | Port | DB |
|---|---|---|---|
| `api-gateway` | Spring Cloud Gateway — routes all external traffic | 8080 | No |
| `auth-service` | JWT authentication and user management | 8081 | PostgreSQL |
| `drug-catalog-service` | Drug catalogue — search, categories, formulary | 8082 | PostgreSQL |
| `inventory-service` | Stock levels, replenishment, batch tracking | 8083 | PostgreSQL |
| `supplier-service` | Supplier management and purchase orders | 8084 | PostgreSQL |
| `manufacturing-service` | Production orders and batch manufacturing | 8085 | PostgreSQL |
| `qc-service` | Quality control inspections | 8086 | In-memory H2 |
| `notification-service` | Notifications (Node.js 22 and Express) | 3000 | No |

---

## Repository Structure

```
backend/
├── api-gateway/
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── auth-service/
│   └── ...
├── drug-catalog-service/
│   └── ...
├── inventory-service/
│   └── ...
├── manufacturing-service/
│   └── ...
├── notification-service/          ← Node.js (not Java)
│   └── ...
├── qc-service/
│   └── ...
├── supplier-service/
│   └── ...
└── .github/
    └── workflows/
        ├── _java-build.yml        ← Reusable: full Java CI pipeline
        ├── _java-pr-check.yml     ← Reusable: lightweight PR check
        ├── _node-build.yml        ← Reusable: full Node.js CI pipeline
        ├── _node-pr-check.yml     ← Reusable: lightweight Node PR check
        ├── ci-<service>.yml       ← Full build and DEV deploy (8 files)
        ├── ci-pr-<service>.yml    ← Feature branch check (8 files)
        ├── promote-qa.yml         ← Manual QA promotion trigger
        └── promote-prod.yml       ← Manual PROD promotion trigger
```

---

## CI Pipeline Overview

Pushes to `develop` run the full pipeline for services whose paths changed. You can also trigger a service manually on that branch.

```
1. Maven verify and JaCoCo for Java, or npm lint and tests for Node.js
2. SonarCloud analysis
3. OWASP Dependency Check for Java, or npm audit for Node.js
4. Docker build and Trivy image scan
5. Push to Sydney ECR with a sha-<7chars> tag, then sign with Cosign
6. Update envs/dev/values-<service>.yaml in AneeshAS/gitops → Argo CD syncs DEV
```

Feature branch pushes and pull requests to `develop` run the lightweight checks for matching service paths.

**Authentication to AWS:** GitHub OIDC (no `AWS_ACCESS_KEY_ID` stored as a secret).

For the lab, run full CI on `develop`. QA and PROD promotion workflows run manually and open PRs in `AneeshAS/gitops`.

---

## Branching Strategy

| Branch | Purpose | CI |
|---|---|---|
| `feat-*`, `fix-*`, `chore-*` | Feature development | Lightweight checks |
| `develop` | Integration branch | Full pipeline + DEV deploy |
| `main` | Default branch | Defines the manually dispatched workflows |

PROD is promoted manually via `promote-prod.yml` (workflow_dispatch with service dropdown).

---

## Local Development

### Prerequisites
- Java 17 (`sdk install java 17-tem`)
- Maven 3.9+
- A running Podman machine for local container builds on macOS
- PostgreSQL 15 (for DB services)

### Run a service locally

```bash
# Auth service example
cd auth-service

# Start a local PostgreSQL container
podman run -d --name pharma-db \
  -e POSTGRES_DB=pharma \
  -e POSTGRES_USER=pharma \
  -e POSTGRES_PASSWORD=pharma \
  -p 5432:5432 postgres:15-alpine

# Set environment variables
export SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/pharma
export SPRING_DATASOURCE_USERNAME=pharma
export SPRING_DATASOURCE_PASSWORD=pharma
export JWT_SECRET="$(openssl rand -hex 32)"

# Run
mvn spring-boot:run
```

### Run tests

```bash
cd auth-service
mvn verify                        # unit + integration tests + JaCoCo coverage
mvn verify -Pintegration-tests    # integration tests only
```

### Build an image locally with Podman

```bash
cd auth-service
mvn package -DskipTests
podman build -t auth-service:local .
```

---

## GitHub Actions settings

Set in **Settings → Secrets and variables → Actions**:

| Secret | Description |
|---|---|
| `AWS_ACCOUNT_ID` | `810995309001` |
| `GITOPS_TOKEN` | GitHub PAT with write access to the contents and pull requests of `AneeshAS/gitops` |
| `SONAR_TOKEN` | SonarCloud token authorized for the backend project |
| `NVD_API_KEY` | NIST NVD API key for OWASP Dep Check (optional, faster) |

| Variable | Value |
|---|---|
| `GITOPS_REPO` | `AneeshAS/gitops` |
| `SONAR_ORG` | `aneeshas` |
| `SONAR_PROJECT_KEY_BACKEND` | Exact project key shown by SonarCloud after importing `AneeshAS/backend` |

---

## Full Deployment Guide

See [Module 7 in the lab documentation](https://github.com/AneeshAS/-zenpharma_documents/blob/main/MODULE-7-DOCKERIZE-AND-DEPLOY-BACKEND-MICROSERVICES.md). Provision EKS and ECR through `AneeshAS/infra`, bootstrap the cluster, then run backend CI on `develop`. Argo CD reads the deployed image tags from `AneeshAS/gitops`.
