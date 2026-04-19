# Part 2 – Infrastructure Design

## Compute Choice: GKE

Chosen: Google Kubernetes Engine

Why:

- Auto Scaling
- Rolling Deployments
- High Availability
- Easy Monitoring
- Future Growth Ready

Cloud Run good for stateless apps, but GKE better control.

---

## MongoDB Hosting

Use MongoDB Atlas

Why:

- Managed backups
- Auto scaling
- High availability
- Security

---

## Networking

- Custom VPC
- Private Subnet for nodes
- Public Load Balancer
- Firewall allow only HTTP/HTTPS

---

## Secrets & IAM

Use:

- GCP Secret Manager
- Least privilege IAM roles
- Service Accounts

---

## Logging & Monitoring

Use:

- Cloud Logging
- Cloud Monitoring
- Prometheus
- Grafana

---

## Cost Optimization

- Small node pool initially
- Auto scaling enabled
- Preemptible nodes for non-prod
