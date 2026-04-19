# Part 1 – Deployment & CI/CD Design

## Branching Strategy

Use GitFlow model:

- feature/* → new features
- qa → QA environment
- staging → Staging environment
- main → Production

## Environment Mapping

| Branch | Environment |
|--------|------------|
| qa | QA |
| staging | Staging |
| main | Production |

## Prevent Accidental Production Deployment

- Only admins can merge to main
- Pull Request approvals required
- Jenkins manual approval before prod deploy

---

## Jenkins Pipeline Stages

1. Checkout code
2. Build using Maven
3. Run Unit Tests
4. SonarQube Scan
5. Build Docker Image
6. Push Image to GCR
7. Deploy to environment
8. Smoke Test
9. Rollback if failed

---

## PR vs Merge

### Pull Request

- Run tests
- Code quality scan
- Build validation only

### Merge

- Full CI/CD pipeline
- Auto deploy based on branch

---

## Rollback Strategy

Use previous stable Docker image tag:

Example:

docker image sync-service:v1.0.3

If deployment fails:

kubectl rollout undo deployment/sync-service

---

## Configuration Management

Use separate config files:

application-qa.yml  
application-staging.yml  
application-prod.yml

---

## Secrets Handling

Use:

- GCP Secret Manager
- Jenkins Credentials Store

Store:

- Mongo URI
- API Keys
- Passwords

---

## Deployment Strategy

Use Rolling Update

Why:

- Zero downtime
- Easy rollback
- Cost effective

Blue/Green costs more.

Recreate causes downtime.

---

## Minimal Downtime

Use health checks and readiness probes.
