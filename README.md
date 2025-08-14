# Case Study: Full-Stack React + Node App on AWS with Docker, Custom VPC, and ALB (Frontend public, Backend private)

## Executive Summary
You’ll build a simple full-stack app where a React web UI calls a Node/Express API. Both are containerized with Docker and deployed to **two separate EC2 instances** inside a **custom VPC**. An **internet-facing Application Load Balancer (ALB)** serves the web app and routes `"/api/*"` requests to the backend over **private IP**—so the API is never exposed to the public internet.

---

## 1) Business Context & Goals
- **Goal:** Ship a small, secure, highly-available web app quickly, while keeping the API private.
- **Constraints:** Minimal managed services beyond EC2 and ALB; keep infra simple and explicit.
- **Success Criteria:**
  - Public users reach the app at the ALB DNS name.
  - Frontend loads and successfully fetches data via `/api/...`.
  - Backend EC2 has **no public ingress**; reachable only via VPC (ALB path-routing).

---

## 2) High-Level Architecture

```yaml
flowchart LR
  U[User Browser] -->|HTTPS/HTTP:80/443| ALB[(Internet-facing ALB)]
  subgraph VPC[Custom VPC 10.0.0.0/16]
    direction TB
    subgraph Pub[Public Subnets 10.0.1.0/24, 10.0.2.0/24]
      ALB
      FE[EC2-Frontend (Docker Nginx:80)]
    end
    subgraph Priv[Private Subnets 10.0.11.0/24, 10.0.12.0/24]
      BE[EC2-Backend (Docker Node:3000)]
    end
    IGW[Internet Gateway]:::net
    NAT[NAT Gateway]:::net
  end
  ALB -- "/" --> FE
  ALB -- "/api/*" --> BE
  FE -->|outbound| NAT
  BE -->|outbound (updates etc.)| NAT

classDef net fill:#eef,stroke:#99f
```


```yaml
fullstack-aws-alb/
├─ backend/
│  ├─ server.js
│  ├─ package.json
│  └─ Dockerfile
├─ frontend/
│  ├─ src/App.jsx
│  ├─ package.json
│  ├─ vite.config.js
│  └─ Dockerfile
└─ README.md  (steps in this case study)
```

## Key Points

### ALB Listener
- **Default action**: `/` → Frontend target group (port **80**)
- **Rule**: `path=/api/*` → Backend target group (port **3000**)

### Security
- Backend EC2 is in **private subnets** with **no public IP**.
- ALB reaches backend via **private IP**.

### Networking
- **NAT Gateway** allows private instances to:
  - Install updates
  - Pull containers

## 3) App Code (Minimal but Real)
## 3.1 Node/Express API (backend)

`backend/server.js`

```yaml
const express = require('express');
const app = express();
const PORT = process.env.PORT || 3000;

app.get('/health', (_, res) => res.status(200).send('OK'));
app.get('/api/hello', (_, res) => res.json({ message: 'Hello from private API!' }));

app.listen(PORT, () => console.log(`API listening on ${PORT}`));
```

`backend/package.json`
```yaml
{
  "name": "private-api",
  "version": "1.0.0",
  "main": "server.js",
  "type": "module",
  "scripts": { "start": "node server.js" },
  "dependencies": { "express": "^4.19.2" }
}
```

`backend/Dockerfile`

```yaml
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
ENV PORT=3000
EXPOSE 3000
CMD ["npm", "start"]
```

## 3.2 React UI (frontend)

`frontend/src/App.jsx`
```yaml
import { useEffect, useState } from 'react';

export default function App() {
  const [msg, setMsg] = useState('Loading...');
  useEffect(() => {
    // same-origin call: ALB routes /api/* to backend target group
    fetch('/api/hello')
      .then(r => r.json())
      .then(d => setMsg(d.message))
      .catch(() => setMsg('Error calling API'));
  }, []);
  return (
    <main style={{ fontFamily: 'Inter, system-ui', padding: 24 }}>
      <h1>React + Node on AWS</h1>
      <p>{msg}</p>
    </main>
  );
}
```

`frontend/package.json (using Vite for speed)`
```yaml
{
  "name": "react-frontend",
  "version": "1.0.0",
  "private": true,
  "scripts": { "dev": "vite", "build": "vite build", "preview": "vite preview" },
  "dependencies": { "react": "^18.3.1", "react-dom": "^18.3.1" },
  "devDependencies": { "vite": "^5.3.3", "@vitejs/plugin-react": "^4.3.1" }
}
```

`frontend/vite.config.js`
```yaml
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
export default defineConfig({ plugins: [react()] });
```

`frontend/Dockerfile (multi-stage, serve via Nginx)`

```yaml
# Build stage
FROM node:20-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Runtime stage
FROM nginx:1.27-alpine
COPY --from=build /app/dist /usr/share/nginx/html
# health and caching tweaks
RUN sed -i 's/try_files.*/try_files $uri $uri\/ \/index.html;/' /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx","-g","daemon off;"]
```

*(Optional) Local dev with a docker-compose.yml to verify end-to-end before AWS.*

## 4) Build & Push Images

You can use Docker Hub for simplicity.
```yaml
# From project root
docker build -t <DOCKERHUB_USER>/private-api:1.0 ./backend
docker build -t <DOCKERHUB_USER>/react-frontend:1.0 ./frontend

docker login
docker push <DOCKERHUB_USER>/private-api:1.0
docker push <DOCKERHUB_USER>/react-frontend:1.0
```

---

## 5) AWS Infrastructure (Custom VPC + EC2 + ALB)

### 5.1 VPC & Subnets
- **VPC:** `10.0.0.0/16`
- **Public Subnets:**
  - `10.0.1.0/24` (az-a)
  - `10.0.2.0/24` (az-b)
- **Private Subnets:**
  - `10.0.11.0/24` (az-a)
  - `10.0.12.0/24` (az-b)
- **Internet Gateway (IGW):** Attached to VPC; route public subnets `0.0.0.0/0 → IGW`.
- **NAT Gateway:** In a public subnet; route private subnets `0.0.0.0/0 → NAT`.

---

### 5.2 Security Groups
#### alb-sg
- **Inbound:** 80 (or 443) from `0.0.0.0/0`.
- **Outbound:** All (default).

#### fe-sg (Frontend EC2)
- **Inbound:** 80 from `alb-sg`.
- **Optional:** 22 from your IP for SSH, or use SSM.
- **Outbound:** All.

#### be-sg (Backend EC2)
- **Inbound:** 3000 from `alb-sg` (not from public).
- **Outbound:** All.

> The rule **"from alb-sg"** ensures only the ALB can hit your instances.

---

### 5.3 EC2 Instances
- **AMI:** Amazon Linux 2023 (or latest).
- **Frontend EC2:**  
  - In a public subnet  
  - Security group: `fe-sg`  
  - Public IP optional if using SSM
- **Backend EC2:**  
  - In a private subnet  
  - Security group: `be-sg`  
  - No public IP
- **IAM Role:**  
  - Attach `AmazonSSMManagedInstanceCore` for Session Manager access (no SSH keys needed).  
  - Allow pulling from Docker Hub (no IAM needed) or from ECR (needs ECR policy).

---

### 5.4 ALB & Target Groups
- **ALB:** Internet-facing, in both public subnets; attach `alb-sg`.

#### Target Group A (Frontend)
- **Type:** Instance
- **Port:** 80
- **Health Check:** HTTP `/` (200)
- **Register:** Frontend EC2

#### Target Group B (Backend)
- **Type:** Instance (or IP)
- **Port:** 3000
- **Health Check:** HTTP `/health` (200)
- **Register:** Backend EC2 (private)

#### Listener (HTTP:80)
- **Default Action:** Target Group A (frontend)
- **Rule:** Path `/api/*` → Target Group B (backend)
- **Recommendation:** Add HTTPS:443 using ACM certificate and redirect 80→443.

---

## 6) Bootstrapping the EC2 Instances

### 6.1 User Data (Frontend EC2)
User data script (installs Docker, runs the frontend container, restarts on boot):

> **Networking Note:** NAT Gateway lets private instances install updates/pull containers.

```yaml
#!/bin/bash
set -eux
dnf update -y
dnf install -y docker
systemctl enable --now docker

docker pull <DOCKERHUB_USER>/react-frontend:1.0
docker run -d --name web --restart unless-stopped -p 80:80 <DOCKERHUB_USER>/react-frontend:1.0

6.2 User Data (Backend EC2, Private Subnet)
#!/bin/bash
set -eux
dnf update -y
dnf install -y docker
systemctl enable --now docker

docker pull <DOCKERHUB_USER>/private-api:1.0
docker run -d --name api --restart unless-stopped -p 3000:3000 <DOCKERHUB_USER>/private-api:1.0
```

The backend will fetch the image via the NAT Gateway.

### 7) Validate the End-to-End Flow

- **Instance health:** In each Target Group, confirm targets show healthy.  
- **Open the app:** In your browser, hit `http://<ALB-DNS-Name>/`.  
- **API call:** The React app calls `GET /api/hello`.  
- **Routing:** ALB routes `/api/*` → Backend Target Group (private EC2:3000).  
- **Expected result:** You should see `Hello from private API!` on the page.  

**Direct API test (optional):**  
From frontend EC2 or SSM Session (same VPC), run:
```bash
curl http://<backend-private-ip>:3000/health
```

(Will succeed inside VPC; fails from the internet, by design.)

---

## 8) Observability & Logs (Quick Wins)

- **ALB access logs**: Enable to S3 (for request tracing).
- **EC2 & Docker logs**: Use `journalctl -u docker` or `docker logs`.
- **CloudWatch Agent**: Optional to ship container logs to CloudWatch.
- **Health checks**: `/` on frontend, `/health` on backend.

---

## 9) Security & Hardening

- **HTTPS first**: Use ACM cert on ALB, redirect `80 → 443`.
- **Principle of least privilege**: Security group ingress only from `alb-sg`.
- **No public API**: Backend subnets are private, no public IPs.
- **OS & Package updates**: Bake AMIs or use SSM Patch Manager.
- **Secrets**: If needed, use SSM Parameter Store/Secrets Manager; inject via container env.

---

## 10) Cost Considerations (Rough)

- **ALB**: ~$0.02/hr + LCU usage.
- **Compute**: 2× `t3.small` EC2 (or `t4g` if ARM is ok).
- **NAT Gateway**: ~$0.045/hr + data.
- **Data transfer**: Minimal for small demo.

**Cheaper dev options**:
- Single AZ with one NAT + small instances.
- Use ECS on Fargate + internal service later.

---

## 11) Troubleshooting Tips

- **Target “unhealthy”**:  
  - Check security groups (ALB must reach ports 80/3000).  
  - Verify instance health endpoints.  
  - Check NACLs (keep default allow).

- **Frontend loads but API fails**:  
  - Check listener rule `/api/*` → backend TG.  
  - Verify backend container is running and listening on port 3000.

- **Can’t pull images on backend**:  
  - Ensure NAT Gateway route in private route table.  
  - DNS hostnames enabled on VPC.

- **CORS issues**:  
  - Should not occur with same-origin path routing.  
  - If domains are split, enable CORS on Express.

---

## 12) Stretch Enhancements (Optional)

- Auto Scaling Groups for FE/BE target groups.
- Blue/Green deployment via separate Target Groups and weighted rules.
- ECR + lifecycle policies; GitHub Actions or CodeBuild CI.
- WAF on ALB; AWS Shield for DDoS.
- EKS/ECS migration as you grow.

---

## 13) Clean-Up Checklist

- Delete:
  - ALB + listeners + target groups
  - EC2 instances
  - NAT Gateway
  - IGW
  - Route tables
  - Subnets
  - VPC
  - S3 logs bucket (if created)
  - ECR repos (if used)
