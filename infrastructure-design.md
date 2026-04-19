# GCP Infrastructure Design for sync-service

## 1. Compute Choice

Chosen: Compute Engine Managed Instance Group

Why:

- Existing app already runs on GCP VMs
- Lower cost than GKE
- Easier management
- Supports autoscaling

---

## 2. Auto Scaling

Use Managed Instance Group:

- Min instances: 2
- Max instances: 5
- CPU threshold: 70%

---

## 3. MongoDB Hosting

Use MongoDB Atlas.

Why:

- Managed backups
- Replication
- Monitoring
- Secure private networking

---

## 4. Networking

- Custom VPC
- Private subnet for app servers
- Public Load Balancer
- Firewall only allow 80 / 443

---

## 5. Secure Access

- SSH disabled
- Use IAP / Bastion
- Service Accounts for VM access

---

## 6. Secrets & IAM

Use GCP Secret Manager.

IAM Roles:

- Jenkins deploy SA
- VM runtime SA
- Least privilege model

---

## 7. Logging & Monitoring

Use:

- Cloud Logging
- Cloud Monitoring
- Uptime checks
- Alerts to Slack / Email

---

## 8. Cost Optimization

- e2-medium instances
- Autoscaling
- Shutdown non-prod at night
- Sustained use discounts
