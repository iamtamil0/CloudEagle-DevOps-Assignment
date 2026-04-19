# CI/CD Pipeline Design for sync-service

## Application Overview

sync-service is a Spring Boot backend service connected to MongoDB.

Deployment environments:

- QA
- Staging
- Production

Build tool: Jenkins

---

# 1. Branching Strategy

We follow GitFlow strategy.

Branches:

- feature/* → new development
- develop → QA environment
- release/* → Staging environment
- main → Production

## Mapping

| Branch | Environment |
|--------|------------|
| develop | QA |
| release/* | Staging |
| main | Production |

## Prevent accidental prod deployment

- Production deploy only from main branch
- Jenkins approval gate before prod deploy
- Only admins can merge into main
- Protected branch rules enabled

---

# 2. Jenkins Pipeline

## PR Build

When Pull Request created:

- Checkout code
- Maven build
- Unit tests
- SonarQube scan
- Fail if tests fail

## Merge Build

After merge:

- Build JAR
- Create Docker image
- Push to registry
- Deploy based on branch

## Stages

1. Checkout
2. Build
3. Test
4. Code Scan
5. Package
6. Docker Build
7. Push Image
8. Deploy
9. Health Check

---

# 3. Rollback Strategy

If deployment fails:

- Keep previous version active
- Revert traffic to old version
- Jenkins auto rollback script

---

# 4. Configuration Management

Use separate config files:

- application-qa.yml
- application-staging.yml
- application-prod.yml

Inject via Spring profiles.

---

# 5. Secrets Handling

Secrets stored in:

- Jenkins Credentials Manager
- GCP Secret Manager

Examples:

- MongoDB Username
- MongoDB Password
- API Keys

Never store secrets in Git.

---

# 6. Deployment Strategy

Use Rolling Deployment.

Reason:

- Zero downtime
- Low resource cost
- Easy rollback
- Better than Recreate

Blue/Green costs more for startup.

---

# 7. Downtime Strategy

Use Load Balancer + Rolling updates.

Health checks ensure traffic only goes to healthy instances.
