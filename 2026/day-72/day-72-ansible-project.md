# Day 72 – Ansible Project: Docker Deployment with Nginx Reverse Proxy

## 1. Project goal

In this project, Ansible is used to prepare an AWS EC2 server, install Docker, run a web application in a container, and configure Nginx as a reverse proxy.

The main idea is to automate server setup instead of manually repeating commands on the EC2 machine.

By the end of the completed deployment:

- Ansible connects from the controller EC2 instance to the managed web EC2 instance over SSH.
- The managed server has Docker installed and running.
- A Docker container named `web-app` runs the `nginx:latest` image.
- The container is reachable directly on host port `8080`.
- Nginx on the EC2 host listens on port `80` and forwards requests to the container.
- The deployment can be run again without unnecessary changes (idempotency).

**Important status note:** The main Nginx-based deployment and its verification were completed successfully. The Docker Hub Vault login and the optional custom-image bonus were not fully verified because the Vault password supplied at the prompt could not decrypt the existing Vault file. Those items are clearly marked as pending below.

---

## 2. Architecture – how the pieces work together

```text
                  Your browser / HTTP client
                             |
                             | HTTP request to EC2 port 80
                             v
                +---------------------------+
                |       AWS EC2 Web         |
                |                           |
                |     Nginx (host)          |
                |       listens :80         |
                |            |              |
                |            | proxy_pass   |
                |            v              |
                |   Docker container        |
                |   web-app                 |
                |   container port :80      |
                |            ^              |
                |            |              |
                |   host port :8080         |
                +---------------------------+
                             ^
                             |
                  Ansible configures server
                             |
                +---------------------------+
                | Ansible Controller EC2    |
                | playbook + inventory      |
                | roles + variables         |
                +---------------------------+
```

### Request flow in simple words

1. A browser sends an HTTP request to the EC2 server on port `80`.
2. Nginx receives that request.
3. Nginx forwards it to `http://127.0.0.1:8080`.
4. Docker publishes host port `8080` to port `80` inside the container.
5. The container's Nginx web server handles the request and returns the response.
6. The response travels back through the host Nginx to the browser.

### Why use a reverse proxy?

A reverse proxy provides one public entry point for the application. Users access the server through port `80`, while the application can run separately inside a container. Nginx can later route different paths or hostnames to different applications.

---

## 3. The two EC2 machines

| Machine | Role | Purpose |
|---|---|---|
| Controller EC2 | Ansible control node | Stores the project and runs Ansible commands |
| Web EC2 | Managed node | Runs Docker, the application container, and host Nginx |

Ansible connects to the managed node over SSH. The inventory uses the managed server's private IP because both EC2 instances are in the same AWS network.

Example inventory entry:

```ini
[web]
172.31.85.139 ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/ansible-lab-key.pem
```

Replace the example IP or key path if your infrastructure changes. Never commit a private SSH key to GitHub.

---

## 4. Project directory structure

The project was organized using Ansible roles:

```text
ansible-docker-project/
├── ansible.cfg
├── inventory.ini
├── site.yml
├── group_vars/
│   └── web/
│       ├── vars.yml
│       └── vault.yml
└── roles/
    ├── common/
    │   └── tasks/
    │       └── main.yml
    ├── docker/
    │   └── tasks/
    │       └── main.yml
    └── nginx/
        ├── tasks/
        │   └── main.yml
        ├── templates/
        │   └── nginx.conf.j2
        └── handlers/
            └── main.yml
```

### What each important file does

| File / directory | Purpose |
|---|---|
| `ansible.cfg` | Project-level Ansible settings, such as inventory and role paths |
| `inventory.ini` | Lists the managed EC2 hosts and SSH connection details |
| `site.yml` | Main playbook that calls the roles |
| `group_vars/web/vars.yml` | Non-secret variables applied to hosts in the `web` group |
| `group_vars/web/vault.yml` | Encrypted variables for sensitive credentials |
| `roles/common/` | Common packages and basic server preparation |
| `roles/docker/` | Docker installation and container deployment |
| `roles/nginx/` | Nginx installation and reverse-proxy configuration |
| `nginx.conf.j2` | Jinja2 template used to configure Nginx |
| `handlers/main.yml` | Contains the Nginx restart handler |

A role separates one area of configuration from another. This makes the project easier to read, maintain, and reuse.

---

## 5. Ansible configuration and inventory

### `ansible.cfg`

The project configuration sets defaults so commands can be shorter and consistent. In this project it points Ansible to the inventory and the local roles directory, and disables SSH host-key checking for this disposable lab environment.

**Security note:** Disabling host-key checking is convenient in a temporary lab, but production environments should use SSH host-key verification.

### `inventory.ini`

The inventory tells Ansible which machine to manage and how to connect to it.

- `[web]` is an inventory group.
- `172.31.85.139` is the managed EC2 instance's private IP in this lab.
- `ansible_user=ubuntu` selects the SSH user.
- `ansible_ssh_private_key_file` points to the SSH private key on the controller.

Test connectivity with:

```bash
ansible web -m ping
```

A successful `pong` response confirms that Ansible can connect and run its basic module.

---

## 6. Main playbook – `site.yml`

The main playbook calls the three roles in order:

```yaml
---
- name: Deploy Docker application with Nginx reverse proxy
  hosts: web
  become: yes

  roles:
    - role: common
      tags: common

    - role: docker
      tags: docker

    - role: nginx
      tags: nginx
```

### Understand the important lines

- `hosts: web` means run this play against the inventory group named `web`.
- `become: yes` means use privilege escalation (sudo) for tasks that need administrator access.
- `roles:` lists the reusable units of work.
- `tags:` let you select a role or group of tasks when running the playbook with `--tags`.

The order matters: prepare the server first, install and configure Docker next, then configure the Nginx reverse proxy.

---

## 7. Variables – `group_vars/web/vars.yml`

The application settings are stored separately from the tasks:

```yaml
---
app_image: nginx
app_image_tag: latest
app_container_name: web-app
app_host_port: 8080
app_container_port: 80
```

### What do these variables mean?

| Variable | Meaning | Current value |
|---|---|---|
| `app_image` | Docker image repository/name | `nginx` |
| `app_image_tag` | Image version/tag | `latest` |
| `app_container_name` | Name assigned to the running container | `web-app` |
| `app_host_port` | Port opened on the EC2 host | `8080` |
| `app_container_port` | Port used by the application inside the container | `80` |

### Understand port mapping

The Docker port mapping is:

```text
8080:80
  |   |
  |   +---- port inside the container
  +-------- port on the EC2 host
```

When someone connects to EC2 port `8080`, Docker forwards the connection to port `80` inside the container.

Keeping these values in a variables file means you can change the image or ports without rewriting the Docker tasks.

---

## 8. Common role – prepare the server

The common role updates the APT package cache and installs basic utilities.

Packages used:

- `curl` – makes HTTP requests and checks web endpoints.
- `wget` – downloads files.
- `git` – works with Git repositories.
- `unzip` – extracts ZIP archives.
- `ca-certificates` – provides trusted certificate authorities for TLS connections.
- `gnupg` – provides tools used for package-signing key operations.

The role uses Ansible's `apt` module. This is preferable to manually typing package installation commands because Ansible can check whether the packages are already installed.

---

## 9. Docker role – install Docker and run the application

The Docker role performs the following operations.

### Step 1: Install repository prerequisites

It installs packages needed to add and use Docker's official APT repository.

### Step 2: Prepare the APT keyrings directory

It creates `/etc/apt/keyrings` with appropriate permissions. This is where the Docker repository signing key is stored.

### Step 3: Download Docker's signing key

The role downloads Docker's official GPG key. APT uses the key to verify packages from the Docker repository.

### Step 4: Add Docker's official repository

The role configures the Docker APT repository for the managed server's Ubuntu release.

This was necessary in the lab because the default Ubuntu package sources did not provide a suitable `docker.io` package candidate for the server's Ubuntu release.

### Step 5: Install Docker packages

The role installs:

- `docker-ce` – Docker Community Edition Engine.
- `docker-ce-cli` – Docker command-line client.
- `containerd.io` – container runtime used by Docker.
- `docker-buildx-plugin` – extended Docker build functionality.
- `docker-compose-plugin` – Docker Compose v2 plugin.
- `python3-docker` – Python Docker SDK required by the Ansible Docker modules.

**Compose clarification:** The Compose plugin was installed. The completed project did not include a Compose YAML template or a Compose-based application deployment, so do not claim that the application was deployed with Docker Compose.

### Step 6: Add the Ubuntu user to the Docker group

The `user` module adds the Ansible SSH user to the `docker` group without removing its existing supplementary groups.

This allows that user to run Docker commands without prefixing every command with `sudo` after a new login session.

**Security note:** Membership in the Docker group effectively grants highly privileged control over the host. Only trusted users should receive this access.

### Step 7: Start and enable Docker

The service task ensures that Docker is running now and is enabled to start automatically when the server boots.

### Step 8: Pull the configured image

The `community.docker.docker_image` module downloads the selected image and tag if needed.

### Step 9: Create and start the container

The `community.docker.docker_container` module ensures that the container exists and is running.

Important settings include:

- A stable container name: `web-app`.
- The selected image and tag.
- A restart policy of `unless-stopped`.
- Port mapping from host `8080` to container `80`.

### Step 10: Check application health

The `uri` module sends an HTTP request to:

```text
http://127.0.0.1:8080
```

The task expects HTTP status `200`. It retries, waiting between attempts, until the application responds successfully or the retries are exhausted.

This check confirms that the application responds on the published host port.

---

## 10. Nginx role – configure the reverse proxy

The Nginx role:

1. Installs the Nginx package.
2. Places the project template at `/etc/nginx/sites-available/default`.
3. Notifies a handler to restart Nginx if the configuration file changes.
4. Ensures that the Nginx service is running and enabled.

### `roles/nginx/templates/nginx.conf.j2`

The important proxy configuration is:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Explanation

- `listen 80` makes Nginx accept HTTP requests on port 80.
- `server_name _` acts as a catch-all server name for this default server block.
- `location /` matches requests under the root URL path.
- `proxy_pass` forwards the request to the application published on host port `8080`.
- The `proxy_set_header` directives pass the original host and client/protocol information to the upstream application.

### Nginx handler

The handler restarts Nginx when the template task reports a change.

A handler is different from an ordinary task: it runs when notified, rather than running every time the playbook reaches that point. This avoids unnecessary restarts.

---

## 11. Ansible Vault – protect sensitive information

The project contains:

```text
group_vars/web/vault.yml
```

This file is encrypted with Ansible Vault. It is intended to hold Docker Hub credentials, using the variable names:

- `dockerhub_username`
- `dockerhub_password`

The Docker Hub login task uses those variables and has `no_log: true` so Ansible does not print the sensitive task arguments in its normal output.

### Useful Vault commands

Create a new encrypted file:

```bash
ansible-vault create group_vars/web/vault.yml
```

Edit an existing encrypted file:

```bash
ansible-vault edit group_vars/web/vault.yml
```

View it after entering the Vault password:

```bash
ansible-vault view group_vars/web/vault.yml
```

Run a playbook that needs Vault variables:

```bash
ansible-playbook site.yml --ask-vault-pass
```

### Important Vault troubleshooting note

During this project, the Vault file header was checked and showed:

```text
$ANSIBLE_VAULT;1.1;AES256
```

That confirms that the file is encrypted. However, an attempted command returned:

```text
Decryption failed (no vault secrets were found that could decrypt).
```

This means the Vault password supplied did not decrypt that file (or the file was encrypted with a different Vault password/ID). The file's existence and encrypted header do not prove that a particular password is correct.

Do not delete or recreate the Vault file until the correct original password or a safe recovery plan is available. Do not publish the Vault password or decrypted values.

**Completion status:** The Vault file exists and is encrypted. The Docker Hub login using it was not successfully verified in this run.

---

## 12. Run the deployment

Run commands from the project directory on the Ansible controller.

### Check inventory and connectivity

```bash
ansible-inventory --graph
ansible web -m ping
```

### Check playbook syntax

```bash
ansible-playbook site.yml --syntax-check
```

### Run the full playbook

When the Vault password is available:

```bash
ansible-playbook site.yml --ask-vault-pass
```

Ansible connects to the `web` group, escalates privileges where needed, and runs the roles in the order defined in `site.yml`.

---

## 13. Verification – prove that the deployment works

The following command was run from the controller. The `ansible` command executes the shell command on the remote `web` host; Docker does not need to be installed on the controller.

```bash
ansible web -b -m shell -a "docker ps && echo '--- DIRECT CONTAINER ---' && curl -I http://localhost:8080 && echo '--- NGINX PROXY ---' && curl -I http://localhost:80" --ask-vault-pass
```

### What each part checks

- `docker ps` lists running containers on the managed EC2 instance.
- `curl -I http://localhost:8080` checks the application directly through Docker's published host port.
- `curl -I http://localhost:80` checks the Nginx reverse proxy.

### Observed successful result

The project verification showed:

- Container name: `web-app`.
- Image: `nginx:latest`.
- Container state: running.
- Port mapping: host `8080` to container `80`.
- Direct request to port `8080`: `HTTP 200 OK`.
- Reverse-proxy request to port `80`: `HTTP 200 OK`.

This proves that both the container endpoint and the Nginx proxy endpoint responded successfully at the time of testing.

---

## 14. Idempotency – why it matters

Idempotency means that running the same automation repeatedly should leave the machine in the desired state without making unnecessary changes.

For example, if Docker is already installed and running, Ansible should not reinstall it on every run. If the container already has the requested configuration, Ansible should not recreate it unnecessarily.

The second successful playbook run reported:

```text
ok=16
changed=0
unreachable=0
failed=0
```

### Understand the recap

| Recap field | Meaning |
|---|---|
| `ok` | Tasks that completed successfully |
| `changed` | Tasks that changed the server |
| `unreachable` | Hosts Ansible could not contact |
| `failed` | Tasks that failed |

`changed=0` is the important result here: the second run did not need to change the server.

---

## 15. Bonus task – use a different Docker Hub image

The assignment's bonus is to replace the default application image with another image, while keeping the Nginx reverse proxy working.

The Docker Hub account shown during the project was `snigdhach`, and `snigdhach/flask_app` was selected as a possible custom image.

Before deploying a different image, check which port the application listens on. A Flask application may listen on port `5000`, while the current Nginx image listens on port `80`. Do not assume the internal port.

A remote inspection command, once Vault access is working, is:

```bash
ansible web -b -m shell -a "docker pull snigdhach/flask_app:latest && docker image inspect snigdhach/flask_app:latest --format '{{json .Config.ExposedPorts}}'" --ask-vault-pass
```

If the image does not declare an exposed port, inspect its documentation or startup configuration to identify the actual listening port.

Once the correct internal port is known:

1. Set `app_image` to `snigdhach/flask_app`.
2. Set `app_image_tag` to the correct tag.
3. Keep `app_container_name` as `web-app` so Ansible manages the same application container.
4. Set `app_container_port` to the port the Flask app actually listens on.
5. Keep `app_host_port` as `8080`.
6. Ensure the health-check URL and expected status are appropriate for that application.
7. Run the playbook and test both port `8080` and the Nginx proxy on port `80`.

The Nginx proxy can continue forwarding to host port `8080`; the Docker port mapping connects that host port to the application's actual internal port.

**Bonus status:** Not completed or verified. The image inspection command could not run because the Vault password could not decrypt the encrypted variables file.

---

## 16. GitHub safety checklist

Before committing the project:

- Do not commit `group_vars/web/vault.yml`.
- Do not commit `.vault_pass` or any file containing the Vault password.
- Do not commit SSH private keys.
- Do not paste Docker Hub passwords into documentation.
- Commit the playbooks, role tasks, templates, handlers, inventory example (without private secrets), and this Markdown documentation.

A suitable `.gitignore` entry is:

```gitignore
group_vars/web/vault.yml
.vault_pass
*.retry
*.pem
```

If the real inventory contains environment-specific IPs or private details, consider committing a sanitized example inventory instead.

---

## 17. Final project status

### Completed and verified

- [x] Created the Ansible project and role structure.
- [x] Configured the controller-to-managed-node inventory.
- [x] Prepared the managed server with common packages.
- [x] Installed Docker Engine and the Docker Compose plugin.
- [x] Configured Docker to start automatically.
- [x] Deployed the `nginx:latest` container named `web-app`.
- [x] Configured Nginx as a reverse proxy on port `80`.
- [x] Verified direct access on port `8080` with HTTP 200.
- [x] Verified reverse-proxy access on port `80` with HTTP 200.
- [x] Re-ran the playbook and observed `changed=0`.

### Pending

- [ ] Resolve the Vault password mismatch.
- [ ] Successfully verify Docker Hub login using the Vault variables.
- [ ] Inspect and deploy the custom `snigdhach/flask_app` image.
- [ ] Verify the custom application through both the direct endpoint and Nginx proxy.
- [ ] Commit and push the finished documentation and safe project files to GitHub.

---

## 18. What this project demonstrates

This project demonstrates practical use of Ansible to automate a multi-step deployment on AWS:

- Inventory and SSH connectivity to a managed EC2 server.
- Playbooks and reusable roles.
- Variables and group variables.
- APT package management and service management.
- Docker image and container management through Ansible modules.
- Jinja2 templates for Nginx configuration.
- Handlers for service restarts.
- Ansible Vault for protecting credentials.
- HTTP health checks and deployment verification.
- Idempotent configuration management.

The key takeaway is that Ansible describes the desired state of the server. Instead of manually repeating setup commands, you define the configuration in YAML and let Ansible apply and maintain it.
