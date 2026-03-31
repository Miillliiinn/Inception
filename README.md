*This project has been created as part of the 42 curriculum by tmilin.*

# Inception

## Description

Inception is a system administration project from the 42 curriculum. Its goal is to deepen knowledge of Docker by having students set up a small infrastructure composed of different services inside a virtual machine, using Docker Compose.

Each service runs in its own dedicated container, built from either Alpine Linux or Debian. The project forbids the use of pre-built images from Docker Hub (with the exception of Alpine/Debian base images), meaning every container must be crafted via a custom `Dockerfile`.

### Services included

The infrastructure is composed of the following containers:

- **NGINX** — the sole entry point to the infrastructure, listening on port 443 (TLS only). It serves as a reverse proxy, routing HTTPS traffic to the WordPress container.
- **WordPress + php-fpm** — the application layer, running WordPress with PHP-FPM (no NGINX inside this container). It communicates with the MariaDB container.
- **MariaDB** — the database server storing WordPress data.

### Docker usage

Docker is used to containerize each service in an isolated, reproducible environment. The `docker-compose.yml` file at `srcs/` orchestrates the three containers, defines named volumes, and connects them through a custom bridge network.

Each service has its own `Dockerfile` that installs dependencies, copies configuration files, and sets the entrypoint. Sensitive data (database credentials, admin passwords, etc.) is passed via a `.env` file and Docker secrets where applicable.

### Design choices

#### Virtual Machines vs Docker

| Virtual Machines | Docker |
|---|---|
| Full OS per VM, heavy in RAM and disk | Shares the host kernel, much lighter |
| Slow to start (minutes) | Near-instant startup |
| Strong isolation at hardware level | Process-level isolation via namespaces and cgroups |
| Better suited for running different OSes | Ideal for packaging and deploying applications |

In this project, Docker runs **inside** a virtual machine (as required by the subject), combining the security boundary of a VM with the reproducibility of containers.

#### Secrets vs Environment Variables

| Secrets | Environment Variables |
|---|---|
| Stored on disk in `/run/secrets/`, not visible in `docker inspect` | Visible in `docker inspect` and child processes |
| Managed by Docker Swarm or bind-mounted files | Simple to pass via `.env` or `docker-compose.yml` |
| More secure for production credentials | Convenient for development and non-sensitive config |

In this project, credentials are passed via a `.env` file (environment variables). For production use, Docker secrets would be the preferred approach to avoid exposing sensitive values in the container metadata.

#### Docker Network vs Host Network

| Docker Network (bridge) | Host Network |
|---|---|
| Containers are isolated in their own virtual network | Container shares the host's network stack directly |
| Inter-container communication via service names (DNS) | No network isolation, potential port conflicts |
| Fine-grained control over exposed ports | Slightly better performance (no NAT overhead) |
| Recommended for multi-container applications | Mostly used for performance-critical or debugging scenarios |

This project uses a **custom bridge network** so that containers can communicate with each other by service name (e.g., `wordpress` can reach `mariadb` by hostname), while only NGINX is exposed to the host on port 443.

#### Docker Volumes vs Bind Mounts

| Docker Volumes | Bind Mounts |
|---|---|
| Managed by Docker, stored under `/var/lib/docker/volumes/` | Directly maps a host path into the container |
| Portable, works the same across environments | Depends on the exact host path existing |
| Recommended for persistent application data | Useful for development (live code reload) |
| Harder to inspect directly from the host | Easy to browse and edit from the host |

This project uses **named Docker volumes** for WordPress files and the MariaDB database, ensuring data persists across container restarts. The volumes are stored on the VM at a path defined in the `.env` file (under `$HOME/data/`).

---

## Instructions

### Prerequisites

- Docker and Docker Compose installed on your machine (or inside your VM)
- A `.env` file placed at `srcs/` with the required variables (see `.env.example` if provided)

### Environment variables

Create a `srcs/.env` file with at least the following variables:

```PY
# Domain
DOMAIN_NAME=your_login.42.fr

# MariaDB
MYSQL_DATABASE=wordpress
MYSQL_USER=your_db_user
MYSQL_PASSWORD=your_db_password
DB_ROOT_PASSWORD=your_root_password

# WordPress
WP_TITLE=Inception
WP_ADMIN=your_admin_login
WP_ADMIN_PASSWORD=your_admin_password
WP_ADMIN_EMAIL=your_admin@student.42.fr
WP_USER=your_user
WP_USER_PASSWORD=your_user_password
WP_USER_EMAIL=your_user@student.42.fr

# Host paths & Docker volumes (adjust to your VM user)
HOST_DB_DIR=/home/your_login/data/mysql
HOST_WP_DIR=/home/your_login/data/wordpress
DOCKER_DB_VOLUME=srcs_mariadb_v
DOCKER_WP_VOLUME=srcs_wordpress_v
MKDIR_CMD=mkdir -p
REMOVE_CMD=rm -rf
```

### Build and run

From the root of the repository, use the provided `Makefile`:

```bash
# Build all images and start the containers in detached mode
make

# Stop running containers (without removing them)
make stop

# Stop and remove containers
make down

# Remove stopped containers
make clean

# Full cleanup: remove containers, volumes, images and host data directories
make fclean

# Rebuild everything from scratch
make re
```

Alternatively, you can use Docker Compose directly from the `Inception/` directory:

```bash
cd Inception
docker compose -f srcs/docker-compose.yml up --build -d
```

### Access the site

Once running, open your browser and navigate to:

```
https://your_login.42.fr
```

> **Note:** Since TLS uses a self-signed certificate, your browser will warn you about an untrusted certificate. You can safely proceed for local testing.

---

## Resources

### Docker & Docker Compose

- [Docker official documentation](https://docs.docker.com/)
- [Docker Compose file reference](https://docs.docker.com/compose/compose-file/)
- [Best practices for writing Dockerfiles](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

### NGINX

- [NGINX beginner's guide](https://nginx.org/en/docs/beginners_guide.html)
- [NGINX SSL/TLS configuration](https://nginx.org/en/docs/http/configuring_https_servers.html)

### WordPress & PHP-FPM

- [WordPress CLI documentation](https://wp-cli.org/)
- [PHP-FPM configuration](https://www.php.net/manual/en/install.fpm.configuration.php)

### MariaDB

- [MariaDB documentation](https://mariadb.com/kb/en/documentation/)

### 42-specific references

- [42 Inception subject (PDF)](https://cdn.intra.42.fr/pdf/pdf/48538/en.subject.pdf)

### AI usage

- **Dockerfile debugging** - troubleshooting entrypoint scripts and understanding error messages from Docker build output.
- **Concept clarification** - explaining differences between Docker volumes and bind mounts, secrets vs environment variables, and bridge vs host networking.

_AI was used as a reference and productivity tool. All code was reviewed, tested, and understood before being included in the project._

# Windows Configuration
If you are running this project on Windows, your browser will not automatically recognize the `your_login`.42.fr domain. You must redirect this domain name to your local address (localhost) in both environments.

1. **Linux Side Configuration (WSL)**

Add the domain to your internal /etc/hosts file so that commands like curl function correctly:

Bash
sudo echo "127.0.0.1 `your_login`.42.fr" >> /etc/hosts

2. **Windows Side Configuration (Browser)**

To access the site via Chrome, Firefox, or Edge, you need to modify the Windows hosts file:

Open your terminal as Administrator (Right-click > Run as administrator).

Open the following file: C:\Windows\System32\drivers\etc\hosts

Add this line to the end of the file:

127.0.0.1    `your_login`.42.fr

Save the file.

3. **Accessing the Site**

Once these steps are completed, you can access the infrastructure via:

URL: https://`your_login`.42.fr
