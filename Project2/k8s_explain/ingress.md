# `ingress.yaml` — AWS Application Load Balancer Ingress

## Purpose

Defines how external HTTP traffic reaches the Chat Application through an AWS Application Load Balancer (ALB) managed by **Amazon EKS Auto Mode**.

The Ingress:

- Requests an **internet-facing ALB**.
- Uses the `alb` IngressClass.
- Uses a fixed/existing ALB Security Group.
- Configures an ALB target health-check path.
- Routes `/api` requests to the backend Service.
- Routes `/` requests to the frontend Service.
- Does **not** contain Pod IP addresses. Pod IPs are dynamic and are managed by EKS Auto Mode.

> **Important:** The ALB is associated with the Ingress configuration, not with a particular Docker image or Pod IP. Updating the application image replaces Pods without requiring a new ALB.

## Complete YAML

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: chatapp-ingress
  namespace: chatapp

  annotations:
    # Create an internet-facing ALB
    alb.ingress.kubernetes.io/scheme: internet-facing

    # Use the existing/fixed ALB Security Group
    alb.ingress.kubernetes.io/security-groups: sg-XXXXXXXXXXXX

    # ALB target health check
    alb.ingress.kubernetes.io/healthcheck-path: /health

spec:
  # Use the ALB IngressClass
  ingressClassName: alb

  rules:
    - http:
        paths:

          # Backend API
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 5001

          # Frontend
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Replace `sg-XXXXXXXXXXXX` with the actual Security Group ID used for the ALB.

---

## 1. API Version and Kind

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
```

Uses the Kubernetes `networking.k8s.io/v1` API and creates an Ingress resource.

An Ingress defines HTTP routing rules from the external load balancer to Kubernetes Services.

---

## 2. Name and Namespace

```yaml
metadata:
  name: chatapp-ingress
  namespace: chatapp
```

Creates:

```text
chatapp-ingress
```

inside the:

```text
chatapp
```

namespace.

The referenced Services must be available in the same namespace.

---

## 3. Internet-Facing ALB

```yaml
alb.ingress.kubernetes.io/scheme: internet-facing
```

Requests an **internet-facing Application Load Balancer**.

The ALB can therefore receive traffic from the public internet.

The ALB is managed by EKS Auto Mode and uses the appropriate subnets for the load balancer.

---

## 4. Fixed Security Group

```yaml
alb.ingress.kubernetes.io/security-groups: sg-XXXXXXXXXXXX
```

Specifies the existing Security Group to be used for the ALB.

The Security Group should contain the required inbound rules, for example:

```text
TCP 443 → Internet
TCP 80  → Internet (if HTTP is required)
```

and appropriate outbound access to the application targets.

> Replace the placeholder with the actual ALB Security Group ID. Do not hard-code Pod IP addresses in the Security Group.

---

## 5. ALB Health Check

```yaml
alb.ingress.kubernetes.io/healthcheck-path: /health
```

Configures the ALB to use `/health` when checking target health.

A healthy application target should return a successful HTTP response.

Example:

```text
ALB
 │
 │ GET /health
 ▼
Application target
 │
 └── HTTP 200
```

Make sure the health-check path is actually available on the targets used by the ALB.

---

## 6. IngressClass

```yaml
spec:
  ingressClassName: alb
```

References the `alb` IngressClass defined in `ingressclass.yaml`.

The IngressClass is:

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: alb
spec:
  controller: eks.amazonaws.com/alb
```

The controller value identifies the AWS ALB implementation used by EKS Auto Mode.

Therefore:

```text
Ingress
   │
   │ ingressClassName: alb
   ▼
IngressClass
   │
   │ controller: eks.amazonaws.com/alb
   ▼
EKS Auto Mode
   │
   ▼
AWS ALB
```

---

## 7. Path-Based Routing

The Ingress defines two application routes:

```text
/api
/
```

The ALB uses these rules to forward requests to the appropriate Kubernetes Service.

### Backend API

```yaml
- path: /api
  pathType: Prefix
  backend:
    service:
      name: backend-service
      port:
        number: 5001
```

Requests beginning with `/api` are forwarded to:

```text
backend-service:5001
```

Examples:

```text
/api/login
/api/register
/api/messages
```

### Frontend

```yaml
- path: /
  pathType: Prefix
  backend:
    service:
      name: frontend-service
      port:
        number: 80
```

Requests beginning with `/` are forwarded to:

```text
frontend-service:80
```

Examples:

```text
/
/login
/chat
/profile
```

The more specific `/api` path is used for API requests.

---

## 8. Pod IPs Are Not Hard-Coded

The Ingress does **not** contain Pod IP addresses.

Pod IPs can change whenever Pods are recreated:

```text
Old Pod
10.0.1.20
    │
    ▼
Pod replaced
    │
    ▼
New Pod
10.0.2.15
```

EKS Auto Mode keeps the load-balancer targets synchronized with the current workload.

Therefore the application can be deployed repeatedly without manually changing the Ingress for every new Pod IP.

---

## 9. New Docker Image Does Not Create a New ALB

A normal application deployment follows:

```text
New application code
        ↓
Jenkins
        ↓
New Docker image
        ↓
Amazon ECR
        ↓
GitOps repository
        ↓
Argo CD
        ↓
Kubernetes Deployment
        ↓
New Pods
        ↓
Existing ALB continues serving traffic
```

For example:

```text
Image v1 → existing ALB
Image v2 → existing ALB
Image v3 → existing ALB
```

The ALB is associated with the Ingress, not with the Docker image.

---

## 10. Traffic Flow

```text
                         Internet
                            │
                            ▼
                       Route 53 / DNS
                            │
                            ▼
                 Internet-Facing ALB
                     │         │
                   /api         /
                     │          │
                     ▼          ▼
             backend-service  frontend-service
                  :5001            :80
                     │              │
                     ▼              ▼
               Backend Pods    Frontend Pods
```

Route 53 is responsible for DNS resolution. The ALB is responsible for receiving the application traffic and performing its configured target health checks and routing.

---

## 11. IngressClass vs Ingress

These two resources have different responsibilities.

### IngressClass

```text
IngressClass
     ↓
Identifies the ALB implementation
```

### Ingress

```text
Ingress
     ↓
Defines application routing
     ↓
/api → backend-service
/    → frontend-service
```

Together:

```text
IngressClass
     ↓
EKS Auto Mode ALB implementation
     ↓
Ingress
     ↓
Routing rules
     ↓
AWS ALB
     ↓
Kubernetes Services
     ↓
Pods
```

---

## 12. HTTP / HTTPS

This manifest intentionally does not define an HTTP-to-HTTPS redirect or ACM certificate configuration.

HTTPS/ACM can be configured separately according to the project's AWS load-balancer setup.

The Ingress shown here focuses on:

- ALB provisioning
- Security Group association
- Health checking
- Application routing

---

## 13. Verify the Ingress

Apply the resources:

```bash
kubectl apply -f ingressclass.yaml
kubectl apply -f ingress.yaml
```

Check the Ingress:

```bash
kubectl get ingress chatapp-ingress -n chatapp
```

Describe it:

```bash
kubectl describe ingress chatapp-ingress -n chatapp
```

After provisioning completes, the Ingress status should show the AWS Load Balancer hostname.

---

## Summary

```text
IngressClass
    ↓
Identifies AWS ALB implementation

Ingress
    ↓
Defines routing and ALB configuration

EKS Auto Mode
    ↓
Manages the ALB

ALB
    ↓
Routes external traffic

Service
    ↓
Provides stable Kubernetes access to workloads

Pods
    ↓
Run the application
```

### Key points

- **IngressClass** identifies the ALB implementation.
- **Ingress** defines routing rules.
- **Security Group** controls ALB network access.
- **Health check** allows the ALB to determine target health.
- **Services** are referenced by the Ingress; Pod IPs are not hard-coded.
- **Pod IPs can change** without requiring changes to the Ingress.
- **New Docker images do not create new ALBs** during normal deployments.
- **Route 53 handles DNS**, while the ALB handles application traffic and target health checks.
