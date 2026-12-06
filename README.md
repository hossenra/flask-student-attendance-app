# Flask Student Attendance App: Docker, CI/CD and Amazon EKS

A two-tier web app (Flask + MySQL) for registering students, marking attendance and viewing analytics. I use it as a DevOps practice project and run it three ways: locally with Docker Compose, on an EC2 server through a GitHub Actions CI/CD pipeline, and on Kubernetes (Amazon EKS).

> Based on [bongodev/flask-student-attendance-app](https://github.com/bongodev/flask-student-attendance-app) from my DevOps bootcamp. My work: fixing and hardening the CI/CD pipeline, deploying it on Amazon EKS, debugging the deployment, and documentation.

## Architecture

```
                 ┌──────────────── Docker network / Kubernetes namespace ────────────────┐
Browser ──► :80 / :5000 ──► Flask app (port 5000) ──► MySQL (port 3306, attendance_db)
                 └───────────────────────────────────────────────────────────────────────┘
```

- **Flask app** (`app/`, `run.py`): web UI and REST endpoints. Creates its tables on startup.
- **MySQL**: stores students and attendance records. Reached by service name (`mysql-db`, `db` or `mysql`, depending on how it runs).

### Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Main page |
| POST | `/register_student` | Add a student |
| POST | `/mark_absent` | Mark a student absent |
| GET | `/get_attendance` | Attendance list |
| GET | `/analytics` | Analytics page |
| GET | `/attendance_stats?start_date=…&end_date=…` | Stats for a date range |

## Project structure

```
.
├── app/                     # Flask app: routes, database, models, templates, static
├── run.py                   # Entry point (port 5000)
├── Dockerfile               # python:3.9 image for the app
├── requirements.txt         # flask, mysql-connector-python
├── docker-compose.yml       # Local run: app + MySQL
├── eks-manifest/            # Kubernetes manifests for Amazon EKS
├── run_containers/          # Plain docker run commands (no Compose)
└── .github/workflows/       # GitHub Actions CI/CD pipeline
```

## Configuration

The app reads its database settings from environment variables:

| Variable | Default | Description |
|---|---|---|
| `DB_HOST` | `localhost` | MySQL host or service name |
| `DB_USER` | `root` | MySQL user |
| `DB_PASSWORD` | `rootpassword` | Must match `MYSQL_ROOT_PASSWORD` of the MySQL container |
| `DB_NAME` | `attendance_db` | Database name |

## 1. Run locally with Docker Compose

```bash
docker compose up --build
```

Open http://localhost:5000.

> `DB_PASSWORD` for the app must equal `MYSQL_ROOT_PASSWORD` for the database, or the app cannot connect.

## 2. CI/CD with GitHub Actions → EC2

The workflow in `.github/workflows/deploy.yml` runs on every push to `main`:

1. **Build and push:** builds the Docker image and pushes it to Docker Hub, tagged `latest` and with the commit SHA (for rollbacks).
2. **Deploy:** connects to an EC2 instance over SSH and:
   - starts MySQL only if it is not running, with a named volume so data survives deployments,
   - waits until MySQL accepts connections (`mysqladmin ping`),
   - replaces only the Flask container with the image built from this commit.

### Required repository secrets

Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `DOCKER_USERNAME` / `DOCKER_PASSWORD` | Docker Hub login (use an access token) |
| `AWS_HOST` | EC2 public IP or DNS |
| `AWS_USER` | SSH user, e.g. `ubuntu` |
| `AWS_KEY` | Contents of the EC2 private key (`.pem`) |
| `MYSQL_ROOT_PASSWORD` | Database password used by MySQL and the app |

The EC2 instance needs Docker installed and its security group must allow port 22 (from GitHub Actions) and 5000 (for the app).

## 3. Kubernetes on Amazon EKS

```bash
eksctl create cluster --name full-stack-cluster --region us-west-2 \
  --node-type t2.medium --nodes-min 2 --nodes-max 3

cd eks-manifest
kubectl apply -f namespace.yaml
kubectl apply -f mysql-secrets.yml -f mysql-deployment.yml -f mysql-svc.yml
kubectl apply -f two-tier-app-deployment.yml -f two-tier-app-svc.yml
kubectl get svc two-tier-app-service -n two-tier-ns   # open EXTERNAL-IP with http://
```

The app Service is type `LoadBalancer`, so AWS creates a load balancer on port 80 → 5000. MySQL stays internal (ClusterIP, port 3306).

📄 Full walkthrough, from the admin EC2 to cleanup: [EKS Step-by-Step Guide (PDF)](docs/EKS-Step-by-Step-Guide.pdf)

**Clean up when finished** (EKS, nodes and the load balancer are billed by the hour). Delete the app first so the load balancer is removed:

```bash
kubectl delete -f .
eksctl delete cluster --name full-stack-cluster --region us-west-2 --wait
```

## Lessons learned and known issues

- **Startup race:** on EKS the app crashed twice with `Can't connect to MySQL server on 'mysql:3306' (111)`, because `init_db()` runs on startup with no retry while MySQL was still initialising. Kubernetes restarted the pod until it worked. Proper fix: an init container that waits for port 3306, plus retry logic in the app.
- **Password mismatch:** the original pipeline started MySQL with one password and connected with another, so every deploy failed. Fixed by using one `MYSQL_ROOT_PASSWORD` secret everywhere.
- **Data loss on deploy:** the original pipeline recreated MySQL on every push without a volume. Fixed with a named volume and by only restarting the app container.
- **Public exposure:** within minutes of the EKS load balancer going public, the logs showed internet scanners probing it, and the app runs Flask's development server in debug mode. For production: disable debug, use Gunicorn, and put HTTPS and a WAF in front.
- **Still to do:** persistent volume for MySQL on EKS, passwords from Kubernetes Secrets instead of plain values, pinned image versions, Terraform for the infrastructure.
