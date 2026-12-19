# Twenty CRM — AWS EC2 Docker Deployment

A self-hosted deployment of [Twenty CRM](https://github.com/twentyhq/twenty) on an Ubuntu Amazon EC2 instance using Docker Compose, PostgreSQL, Redis, and Nginx as a reverse proxy.

> **Project scope:** This repository documents and stores the deployment configuration maintained for this lab. Twenty CRM itself is developed and maintained by [twentyhq/twenty](https://github.com/twentyhq/twenty). This is not a fork of the Twenty application source code.

## 1. Architecture

```text
                     Internet
                        |
                  HTTP :80 / HTTPS :443
                        |
                   Nginx (EC2 host)
                        |
                127.0.0.1:3000
                        |
              Twenty CRM application
                 /             \
          PostgreSQL 16       Redis 8
             :5432             :6379
                 |
          Persistent Docker volume

          Twenty Worker
          (background jobs)
```

Nginx accepts public web traffic and proxies it to the Twenty application on the EC2 host. The application, worker, PostgreSQL, and Redis run as Docker Compose services.

## 2. Technologies used

This deployment uses the following technologies:

| Technology | Purpose |
|---|---|
| Amazon EC2 | Cloud virtual machine hosting the application |
| Ubuntu Server | EC2 operating system |
| Docker Engine | Runs application and infrastructure containers |
| Docker Compose | Defines and operates the multi-container stack |
| Twenty CRM | Open-source customer relationship management application |
| Node.js / NestJS | Backend application technologies used by Twenty |
| React | Frontend technology used by Twenty |
| PostgreSQL 16 | Persistent relational database |
| Redis 8 | Cache and queue infrastructure |
| Nginx | Host-level reverse proxy and HTTP entry point |
| Linux systemd | Manages host services such as Nginx |
| Git / GitHub | Source control and project documentation |
| Bash | Linux administration and deployment commands |

Twenty's upstream project describes its stack as TypeScript, Nx, NestJS, BullMQ, PostgreSQL, Redis, and React. See the [official Twenty repository](https://github.com/twentyhq/twenty) for the application source and current technology details.

## 3. Deployment prerequisites

- An AWS account with permission to create and manage EC2 and security groups.
- An Ubuntu EC2 instance. This lab was deployed on an Ubuntu EC2 host.
- Recommended starting point for this lab: at least 2 vCPUs and 4 GB RAM. Actual requirements depend on usage and workload.
- A security group allowing:
  - TCP 22 from your trusted public IP only.
  - TCP 80 from the intended users.
  - TCP 443 from the intended users after HTTPS is configured.
- A domain name is recommended for a production deployment with HTTPS.
- SSH access to the EC2 instance.
- A GitHub account to store this deployment repository.

Do not expose application port 3000, PostgreSQL port 5432, or Redis port 6379 publicly.

## 4. Repository layout

A deployment repository should contain only the files needed to reproduce and document the deployment. For example:

```text
twenty-crm-aws-ec2-docker-deployment/
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
└── nginx/
    └── twenty.conf
```

The `docker-compose.yml` should be based on the official Twenty Docker Compose deployment file, with the server published only on loopback:

```yaml
ports:
  - "127.0.0.1:3000:3000"
```

Keep the upstream service definitions and volume declarations intact unless you understand the operational consequences of changing them. Review the current official deployment instructions before updating the Compose file:
[Twenty Docker Compose self-hosting documentation](https://docs.twenty.com/developers/self-host/capabilities/docker-compose).

## 5. Install Docker and required host packages

Connect to the Ubuntu EC2 instance over SSH, then update packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install the host utilities:

```bash
sudo apt install -y git curl ca-certificates openssl nginx
```

Install Docker Engine and the Docker Compose plugin using the current official Docker instructions for Ubuntu:
[Docker Engine installation guide](https://docs.docker.com/engine/install/ubuntu/).

Verify the installation:

```bash
docker --version
docker compose version
sudo systemctl status docker --no-pager
```

If your deployment user needs to run Docker without `sudo`, add that user to the Docker group and start a new login session:

```bash
sudo usermod -aG docker "$USER"
```

Membership in the Docker group grants root-equivalent privileges. Only do this for trusted administrators.

## 6. Obtain the Twenty deployment files

Twenty's source repository is maintained separately:

```bash
git clone https://github.com/twentyhq/twenty.git or https://github.com/SACHIN-ST3/twenty-20CRM.git
cd twenty/packages/twenty-docker 
```

Use the official `packages/twenty-docker` deployment files as the basis for your installation. If using this portfolio repository, copy its reviewed `docker-compose.yml`, `.env.example`, and Nginx configuration into the appropriate deployment locations.

Before deploying, compare your Compose file with the current upstream version and review release notes. Do not assume that an old Compose file is compatible with every future Twenty release.

## 7. Configure environment variables

Create a local environment file from the example:

```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` on the EC2 host. At minimum, review and configure the database credentials, public application URL, and encryption/application secrets.

Example values and variable names (use the exact variables required by the upstream Compose file you deploy):

```dotenv
TAG=latest
PG_DATABASE_USER=twenty
PG_DATABASE_PASSWORD=REPLACE_WITH_A_LONG_RANDOM_SECRET
PG_DATABASE_HOST=db
PG_DATABASE_PORT=5432
PG_DATABASE_NAME=twenty
REDIS_URL=redis://redis:6379
SERVER_URL=http://YOUR_DOMAIN_OR_EC2_PUBLIC_IP
DISABLE_DB_MIGRATIONS=false
DISABLE_CRON_JOBS_REGISTRATION=false
STORAGE_TYPE=local
ENCRYPTION_KEY=REPLACE_WITH_A_GENERATED_SECRET
FALLBACK_ENCRYPTION_KEY=
APP_SECRET=REPLACE_WITH_A_GENERATED_SECRET
```

Generate strong random values on the server. For example:

```bash
openssl rand -hex 32
openssl rand -base64 32
```

Use the format and length required by the current Twenty release. Do not reuse example values. Do not commit the real `.env` file to Git.

## 8. Configure Nginx reverse proxy

Create an Nginx site configuration, for example `/etc/nginx/sites-available/twenty`:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name YOUR_DOMAIN_OR_EC2_PUBLIC_IP;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
    }
}
```

Enable and validate the site:

```bash
sudo ln -s /etc/nginx/sites-available/twenty /etc/nginx/sites-enabled/twenty
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
```

If the site is already enabled, do not create a duplicate symbolic link.

For a production deployment, configure HTTPS with a valid domain and a trusted TLS certificate. Update `SERVER_URL` to the final HTTPS URL after TLS is configured. Follow the certificate provider's current instructions and verify renewal.

## 9. Start the application

From the directory containing the Compose file and local `.env`:

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
```

Check service status:

```bash
docker compose ps -a
```

Follow application logs:

```bash
docker compose logs -f --tail=100 server
```

Check all services:

```bash
docker compose logs --tail=100 worker
docker compose logs --tail=100 db
docker compose logs --tail=100 redis
```

## 10. Verify the deployment

### Twenty backend health endpoint

```bash
curl -i http://127.0.0.1:3000/healthz
```

A healthy application should return HTTP 200 and a healthy status response.

### Nginx response

```bash
curl -I http://127.0.0.1
```

### PostgreSQL readiness

```bash
docker compose exec db pg_isready -U twenty -d twenty
```

### Connect to PostgreSQL

```bash
docker compose exec db psql -U twenty -d twenty
```

Useful SQL and `psql` commands:

```sql
SELECT version();
SELECT current_database();
SELECT current_user;
\dn
\dt core.*
\dt workspace_3q4x2o0evufrar4vom0ataguk.*
\q
```

The workspace schema name is generated and can differ between installations. List schemas with `\dn` and substitute the actual schema name when inspecting its tables. `\dt` without a schema pattern shows tables visible through the current search path; it does not necessarily list every table in the database.

### Redis readiness

```bash
docker compose exec redis redis-cli ping
```

Expected response:

```text
PONG
```

### Nginx service status

```bash
sudo systemctl status nginx --no-pager
```

## 11. First-time application setup

1. Open the public EC2 URL or configured domain in a browser.
2. Complete the initial Twenty account/workspace setup.
3. Register with an email address you control and create a strong password.
4. Store credentials in a password manager.
5. Create a test contact and add a note to verify basic CRM functionality.

There is no universal default Gmail address or password. The administrator account is created through the application's setup flow.

## 12. Useful operations

Run these commands from the directory containing `docker-compose.yml`:

```bash
# List services
docker compose ps -a

# Follow all service logs
docker compose logs -f

# View only backend logs
docker compose logs --tail=200 server

# Restart the stack
docker compose restart

# Pull configured image updates
docker compose pull

# Recreate services after a reviewed configuration change
docker compose up -d

# Stop containers without deleting persistent volumes
docker compose down

# Check disk usage
df -h
docker system df
```

**Data safety:** `docker compose down` stops and removes Compose containers and network resources but normally retains named volumes. Never use `docker compose down -v` for routine maintenance: the `-v` option removes named volumes and can permanently delete the PostgreSQL database and uploaded application data. Back up data before upgrades or maintenance.

## 13. Backup and recovery

The Compose stack uses persistent volumes for PostgreSQL and application-local files. Back up both database data and uploaded files before upgrades or destructive maintenance.

Example PostgreSQL logical backup:

```bash
mkdir -p ~/twenty-backups
docker compose exec -T db pg_dump -U twenty -d twenty \
  > ~/twenty-backups/twenty-$(date +%F-%H%M%S).sql
```

Verify that the backup file exists and is non-empty:

```bash
ls -lh ~/twenty-backups/
```

Store backups securely outside the EC2 instance as well. A database dump alone does not back up uploaded files in the application storage volume. Define and test a separate backup and restore procedure for that volume before treating the deployment as production-ready.

## 14. Security checklist

- [ ] `.env` is excluded from Git and has restrictive permissions (`chmod 600 .env`).
- [ ] No passwords, API keys, tokens, private SSH keys, or encryption secrets are committed.
- [ ] SSH (22) is restricted to trusted source IP addresses.
- [ ] Only intended public web ports (80/443) are open.
- [ ] PostgreSQL (5432), Redis (6379), and application port (3000) are not publicly exposed.
- [ ] The Twenty server is bound to `127.0.0.1:3000` behind Nginx.
- [ ] HTTPS is configured for production use.
- [ ] Backups are stored securely and restore tests are performed.
- [ ] Image updates and database migrations are reviewed before deployment.

## 15. Troubleshooting

### Application is not healthy

```bash
docker compose ps -a
docker compose logs --tail=200 server
docker compose logs --tail=200 db
```

### Nginx returns 502 Bad Gateway

```bash
curl -i http://127.0.0.1:3000/healthz
sudo nginx -t
sudo tail -n 100 /var/log/nginx/error.log
sudo systemctl status nginx --no-pager
```

A 502 commonly means Nginx cannot reach the application on `127.0.0.1:3000`, or the application is not ready.

### PostgreSQL is unavailable

```bash
docker compose ps db
docker compose logs --tail=200 db
docker compose exec db pg_isready -U twenty -d twenty
```

### Worker is not running

```bash
docker compose ps -a
docker compose logs --tail=200 worker
```

Do not delete volumes to troubleshoot startup or migration errors. Diagnose logs and configuration first.

## 16. Known lab configuration

The original learning deployment used:

- Ubuntu EC2 host.
- Docker Engine 29.1.3.
- Docker Compose 2.40.3.
- Twenty image tag configured as `latest` at the time of deployment.
- PostgreSQL 16.
- Redis 8.
- Nginx listening on port 80.
- Twenty server published on host loopback `127.0.0.1:3000`.
- Local Docker volumes for database and application data.

Versions change. The commands and configuration should be checked against the current official Twenty and Docker documentation before reproducing the deployment.

## 17. References and attribution

- [Twenty CRM source repository](https://github.com/twentyhq/twenty)
- [Twenty self-hosting documentation](https://docs.twenty.com/developers/self-host/capabilities/docker-compose)
- [Docker Engine installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Nginx documentation](https://nginx.org/en/docs/)
- [GitHub repository limits](https://docs.github.com/en/repositories/creating-and-managing-repositories/repository-limits)

Twenty CRM is an upstream open-source project. Retain its original license and notices when redistributing any upstream code or files. This deployment repository should clearly identify your own infrastructure and documentation changes and should not imply that you own or maintain the Twenty application itself.
