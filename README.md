# 3-Tier DevOps Project

A beginner-friendly 3-tier web application deployment project. It demonstrates how a frontend, backend API, and database work together, and how DevOps tools can be used to build, deploy, and monitor the application.

## 1. Project at a glance

This project contains three application layers:

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation tier | HTML, JavaScript, Nginx | Displays the application to users and serves the frontend |
| Application tier | Python, Flask REST API | Handles application logic and API requests |
| Data tier | PostgreSQL 16 | Stores application data persistently |

The delivery and operations tools are:

- **Git:** Source-code version control.
- **Jenkins:** Runs the CI/CD pipeline defined in `Jenkinsfile`.
- **Docker:** Packages application components into containers.
- **Docker Compose:** Runs the multi-container application as a stack.
- **Prometheus:** Collects application and service metrics. The backend uses the Prometheus client.
- **Grafana:** Provides dashboards for visualizing monitoring data.
- **AWS EC2 (Ubuntu Linux):** Target cloud environment for hosting the project.

## 2. Architecture

### Application architecture

```mermaid
flowchart TD
    U[User / Web Browser] -->|HTTP request| F[Frontend: Nginx + HTML/JS]
    F -->|API request| B[Backend: Python Flask REST API]
    B -->|Read / write data| D[(PostgreSQL 16)]
    D -->|Query result| B
    B -->|API response| F
    F -->|Web page| U
    D --- V[(Persistent volume: pgdata)]
```

### CI/CD and monitoring architecture

```mermaid
flowchart LR
    DEV[Developer] -->|Push code| G[Git Repository]
    G -->|Pipeline trigger| J[Jenkins]
    J -->|Build and deploy| DOCKER[Docker / Docker Compose]
    DOCKER --> APP[Frontend + Backend + PostgreSQL]
    B[Backend: Prometheus client] -->|Metrics endpoint| P[Prometheus]
    P -->|Metric data| GR[Grafana]
    GR -->|Dashboards| OPS[Developer / Operations]
```

### How the components work together

1. A user opens the application in a web browser.
2. Nginx serves the frontend HTML and JavaScript files.
3. The frontend sends API requests to the Flask backend.
4. The backend processes requests and communicates with PostgreSQL.
5. PostgreSQL stores the data in a persistent volume, so container recreation does not normally erase the database files.
6. Jenkins automates the pipeline steps defined in the repository's `Jenkinsfile`.
7. Prometheus collects metrics exposed by the backend, and Grafana displays those metrics in dashboards.

> **Note:** The diagrams show the logical architecture. Actual container names, ports, environment variables, health checks, and network settings depend on the project's Docker Compose configuration.

## 3. Project structure

The known project files and directories are:

```text
3-tier-devops-project/
├── frontend/                  # Nginx and HTML/JavaScript frontend
├── backend/                   # Flask REST API and Prometheus client
├── monitoring/
│   └── prometheus.yml         # Prometheus scrape configuration
├── Jenkinsfile                # Jenkins CI/CD pipeline
├── docker-compose.yml         # Docker Compose stack definition (if present)
└── README.md                  # Project documentation
```

`pgdata` is the persistent PostgreSQL volume named in the project configuration. Depending on the Compose file, Docker may manage it as a named volume rather than as a normal project directory.

## 4. Prerequisites

Install or arrange access to the following:

- Git
- Docker
- Docker Compose (the `docker compose` command)
- A Jenkins instance, if you want to run the CI/CD pipeline
- Prometheus and Grafana services, as defined by your deployment configuration
- An AWS account and an Ubuntu EC2 instance for cloud deployment

Check that Docker is available:

```bash
docker --version
docker compose version
git --version
```

## 5. Run the application locally

Run these commands from the project root directory, where `docker-compose.yml` is located.

### Step 1: Get the source code

If you have not already cloned the repository:

```bash
git clone <YOUR_GIT_REPOSITORY_URL>
cd <YOUR_PROJECT_DIRECTORY>
```

If the project is already on your computer, simply open a terminal in its root directory.

### Step 2: Build and start the containers

```bash
docker compose up -d --build
```

This asks Docker Compose to build the configured images and start the services in the background.

### Step 3: Check running containers

```bash
docker compose ps
```

### Step 4: View application logs

```bash
docker compose logs
```

To follow logs continuously:

```bash
docker compose logs -f
```

To view logs for one service, replace `<service-name>` with the service name from `docker-compose.yml`:

```bash
docker compose logs -f <service-name>
```

### Step 5: Open the application

Find the frontend's published host port in `docker-compose.yml`, then open this address in your browser:

```text
http://localhost:<FRONTEND_PORT>
```

Use the published ports in the Compose file for any backend, Prometheus, or Grafana web interfaces. Do not assume default ports: the actual mappings are project-specific.

### Step 6: Stop the application

```bash
docker compose down
```

This stops and removes the containers and Compose network. It does not normally remove named volumes.

To also remove the database volume and its stored data, use the following only when you intentionally want to delete that data:

```bash
docker compose down -v
```

## 6. Useful Docker commands

| Command | Purpose |
|---|---|
| `docker compose up -d --build` | Build images and start services |
| `docker compose ps` | Show Compose service status |
| `docker compose logs -f` | Follow logs from all services |
| `docker compose logs -f <service-name>` | Follow logs from one service |
| `docker compose restart` | Restart services |
| `docker compose down` | Stop and remove containers and network |
| `docker images` | List local images |
| `docker ps -a` | List all containers, including stopped ones |

## 7. CI/CD with Jenkins

The `Jenkinsfile` contains the pipeline definition. At a high level, a typical workflow for this project is:

1. A developer pushes a code change to the Git repository.
2. Jenkins checks out the latest source code.
3. Jenkins runs the stages configured in the `Jenkinsfile`.
4. The pipeline builds and deploys the application using the commands and configuration defined in the project.
5. The deployment can be checked by reviewing the container status and application logs.

**Important:** The exact pipeline stages, triggers, credentials, and deployment commands are determined by the actual `Jenkinsfile`. Configure Jenkins credentials securely; do not store passwords, tokens, or private keys in source code.

## 8. Monitoring with Prometheus and Grafana

Monitoring components in this project:

- **Prometheus:** Uses `monitoring/prometheus.yml` to determine which targets to scrape.
- **Flask backend:** Uses the Prometheus client library to expose application metrics.
- **Grafana:** Connects to Prometheus as a data source and displays metrics in dashboards.

Basic monitoring flow:

```text
Flask application → Prometheus metrics endpoint → Prometheus → Grafana dashboard
```

To troubleshoot monitoring:

1. Confirm the backend container is running.
2. Check the backend logs for errors.
3. Review `monitoring/prometheus.yml` and verify the configured scrape target is reachable from Prometheus.
4. Open the Prometheus interface using its published Compose port and check target health.
5. Confirm Grafana can connect to Prometheus as a data source.

The exact metrics endpoint and web-interface ports must be confirmed from the backend and Compose configuration.

## 9. AWS EC2 deployment overview

The project identifies **AWS EC2 running Ubuntu Linux** as its cloud hosting environment. A high-level deployment process is:

1. Launch an Ubuntu EC2 instance.
2. Configure access securely using an SSH key.
3. Install Docker and the Docker Compose plugin on the instance.
4. Clone the project repository onto the instance.
5. Review the Compose configuration and set the required environment variables.
6. Start the stack with `docker compose up -d --build`.
7. Verify container health and review logs.
8. Configure the EC2 security group to allow only the required inbound traffic.

Do not expose the database publicly. Restrict administrative interfaces such as Jenkins and Grafana to trusted IP addresses or a private network. Use HTTPS and secure credentials for a real deployment.

## 10. Troubleshooting

**A container is not starting**

```bash
docker compose ps
docker compose logs -f
```

Check the error message, required environment variables, image build, and port mappings.

**The frontend cannot reach the backend**

- Confirm both services are running.
- Check the API URL configured in the frontend.
- Check the Compose network and backend service name.
- Review browser developer tools and backend logs.

**The backend cannot connect to PostgreSQL**

- Confirm the database service is running.
- Check the database hostname, credentials, and database name used by the backend.
- From one container, use the database service name on the Compose network rather than `localhost` to reach another container.

**Prometheus cannot scrape the backend**

- Check the metrics endpoint exposed by Flask.
- Confirm the Prometheus target uses a hostname and port reachable from the Prometheus container.
- Review the scrape configuration and Prometheus target status.

## 11. Project learning outcomes

After completing this project, you should be able to explain:

- How a three-tier application separates frontend, backend, and database responsibilities.
- How Docker images and containers are used to package and run services.
- How Docker Compose connects multiple services.
- How PostgreSQL data can persist using a volume.
- How Git and Jenkins support a CI/CD workflow.
- How Prometheus and Grafana support application monitoring.
- How an application can be hosted on an Ubuntu EC2 instance.

---

## Configuration details to verify

Before treating this README as an exact runbook, compare it with the repository's `docker-compose.yml`, `Jenkinsfile`, backend configuration, and Prometheus configuration. Add the actual service names, host port mappings, environment variable names (never their secret values), health-check paths, metrics endpoint, and Jenkins pipeline stages. These details were not included in the original README, so this document intentionally does not guess them.
