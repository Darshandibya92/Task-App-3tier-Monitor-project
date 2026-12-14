# 3-Tier DevOps Project

## Stack
- **Frontend:** Nginx + HTML/JS (`frontend/`)
- **Backend:** Python Flask REST API + Prometheus client (`backend/`)
- **Database:** PostgreSQL 16 with persistent volume (`pgdata`)
- **CI/CD:** Jenkins Pipeline (`Jenkinsfile`) + Git
- **Monitoring:** Prometheus + Node Exporter + Grafana (`monitoring/prometheus.yml`)
- **Cloud:** AWS EC2 (Ubuntu Linux)

## Quick Start on AWS EC2
1. Launch an Ubuntu EC2 instance (`t3.small` or `t3.medium` recommended) and open ports `80`, `3000`, `9090`, and `8080` (Jenkins) in the Security Group as needed.
2. Install Docker, Docker Compose plugin, Git, and Jenkins on the Linux host.
3. Clone the repository and run:
   ```bash
   docker compose up -d --build
   ```
4. Access:
   - App: `http://<EC2_PUBLIC_IP>/`
   - Prometheus: `http://<EC2_PUBLIC_IP>:9090`
   - Grafana: `http://<EC2_PUBLIC_IP>:3000` (default login `admin` / `admin_change_me`) ok 1
