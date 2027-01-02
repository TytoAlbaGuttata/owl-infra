# Owl-infra: Personal self-hosted tools

Welcome to the infrastructure repository for my personal self-hosted cloud environment. This repository contains the Infrastructure as Code required to deploy, update, and back up a containerized set of services using [Ansible](https://docs.ansible.com/) and Docker Compose.

## Software stack

This infrastructure relies on an open-source stack designed for security, privacy, and performance:

* **Network and ingress:**
  * [Cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) (secure outbound tunnel, no open inbound ports)
  * [Traefik v3](https://traefik.io/traefik/) (dynamic reverse proxy)
  * [AdGuard Home](https://adguard.com/en/adguard-home/overview.html) (network-wide DNS ad and tracker blocker)

* **Identity and access management:**
  * [Authentik](https://goauthentik.io/) (centralized SSO, OIDC, OAuth2, and SAML provider)

* **Services:**
  * [Nextcloud AIO](https://github.com/nextcloud/all-in-one) (personal cloud, file sync, and collaboration).
  * [Homepage](https://gethomepage.dev/) (application dashboard)
  * [Wiki.js](https://js.wiki/) (wiki and documentation platform)
  * [Vaultwarden](https://github.com/dani-garcia/vaultwarden) (self-hosted password manager)
  * [Vikunja](https://vikunja.io/) (task management and to-do application)
  * [Actual Budget](https://actualbudget.org/) (local-first personal finance system)
  * [Navidrome](https://www.navidrome.org/) (music server and streamer)
  * [Audiobookshelf](https://www.audiobookshelf.org/) (audiobook and podcast server)
  * [SonarQube](https://www.sonarsource.com/products/sonarqube/) (continuous code quality and security analysis)
  * [GitHub Stats](https://github.com/stats-organization/github-stats-extended) (gitHub statistics dashboard)

* **Monitoring and observability:**
  * [Prometheus](https://prometheus.io/) (time-series database for metrics)
  * [Grafana](https://grafana.com/) (visualization and dashboards)
  * [Node-Exporter](https://github.com/prometheus/node_exporter) (hardware and OS metrics)
  * [cAdvisor](https://github.com/google/cadvisor) (container resource usage)
  * [Grafana Loki](https://grafana.com/oss/loki/) (log aggregation system)
  * [Grafana Alloy](https://grafana.com/oss/alloy/) (log collector and pipeline)

* **Automation and maintenance:**
  * [Ansible](https://docs.ansible.com/) (provisioning, configuration sync, updates, and backup setup)
  * [BorgBackup](https://www.borgbackup.org/) (encrypted, compressed, deduplicated remote backups)
  * [Renovate](https://docs.renovatebot.com/) (automated dependency update pull requests)

## Hardware

This infrastructure runs across two distinct physical nodes to balance lightweight services and heavier storage/compute workloads:

* **Node 1 (core infra and services):**
  * **Host:** Raspberry Pi 5
  * **Storage:** NVMe SSD (for database performance and Elasticsearch stability required by SonarQube)
  * **OS:** Linux (Raspberry Pi OS Lite) with adjusted kernel parameters for Elasticsearch.

* **Node 2 (heavy workloads and backups):**
  * **Host:** Intel Mac (Late 2019)
  * **OS:** Ubuntu Server 26.04 LTS
  * **Role:** dedicated host for Nextcloud AIO (dynamically routed via the primary node's reverse proxy) and target for encrypted BorgBackup archives.

## Repository structure and secrets management

To help prevent secret leakage, sensitive values are stored in an encrypted Ansible Vault (`group_vars/all/vault.yml`) and injected into `.env` files during deployment via Jinja2 templates (`.env.j2`).

```text
owl-infra/
├── ansible.cfg
├── inventory.yml
├── renovate.json
├── group_vars/
│   ├── all/
│   │   ├── main.yml                  # global variables (currently empty)
│   │   └── vault.yml                 # encrypted secrets (Ansible Vault)
│   └── pi/
│       └── main.yml                  # paths, service list, and UID/GID directories
├── playbooks/
│   ├── site.yml                      # base setup, config sync, .env rendering, Docker network
│   ├── nextcloud.yml                 # Nextcloud AIO deployment on node 2
│   ├── update.yml                    # system packages and Docker stacks updates
│   └── backup.yml                    # BorgBackup setup, DB dumps, and nightly cron job
└── templates/
    ├── nextcloud/
    │   └── docker-compose.yml
    ├── traefik/
    └── services/
        ├── docker-compose.yml        # Cloudflared and Traefik
        ├── adguard/
        ├── audiobookshelf/
        ├── authentik/
        ├── budget/
        ├── dynamic/
        │   └── nextcloud-router.yml  # Traefik dynamic route for Nextcloud
        ├── github-stats/
        │   ├── Dockerfile
        │   └── docker-compose.yml
        ├── homepage/
        ├── monitoring/
        │   ├── alloy-config.alloy
        │   ├── docker-compose.yml
        │   ├── loki-config.yaml
        │   └── prometheus.yml
        ├── navidrome/
        ├── sonarqube/
        ├── vaultwarden/
        ├── vikunja/
        └── wiki/

```

## Prerequisites

On your control machine:

* **Ansible** and **rsync** (used by `ansible.posix.synchronize`).
* **SSH key access** to both nodes, matching the hosts defined in `inventory.yml`.
* **Required Ansible collections:**

```bash
ansible-galaxy collection install ansible.posix community.crypto community.docker
```

* **Ansible Vault password:** provide the vault password file referenced in `ansible.cfg`, or append `--ask-vault-pass` to playbook commands.

If adapting this repository to your own environment, update `inventory.yml`, `group_vars/pi/main.yml`, the playbook path/repo variables, and re-encrypt `group_vars/all/vault.yml` with your own secrets.

## Usage

Clone the repository first:

```bash
git clone git@github.com:TytoAlbaGuttata/owl-infra.git
cd owl-infra
```

### Initial deployment

1. **Prepare node 1 (directories, configs, `.env` files, and `proxy-net` network):**

```bash
ansible-playbook playbooks/site.yml
```

This creates persistent NVMe data directories with explicit non-root UID/GID ownership, synchronizes the Compose templates, renders `.env` files from the vault, and ensures the `proxy-net` Docker bridge network exists. It does not start the containers itself.

2. **Deploy Nextcloud AIO on node 2:**

```bash
ansible-playbook playbooks/nextcloud.yml
```

3. **Start all Docker stacks (and pull images):**

```bash
ansible-playbook playbooks/update.yml --tags docker
```

### Updating system and containers

* **Run both system and Docker updates across nodes:**

```bash
ansible-playbook playbooks/update.yml
```

* **Update OS packages only** (`apt` dist-upgrade, autoremove, autoclean, plus reboot-required check):

```bash
ansible-playbook playbooks/update.yml --tags system
```

* **Update Docker stacks only** (pulls images, recreates changed containers with `--remove-orphans`, prunes unused images on node 1, and refreshes the Nextcloud AIO mastercontainer on node 2):

```bash
ansible-playbook playbooks/update.yml --tags docker
```

### Configuring automated backups

```bash
ansible-playbook playbooks/backup.yml
```

This playbook:

1. Installs `borgbackup` on both nodes and creates the backup repository directory on node 2 (`0700`).
2. Generates a dedicated `ed25519` SSH key on node 1 and authorizes it on node 2 restricted to `borg serve --restrict-to-path`.
3. Initializes the encrypted Borg repository (`repokey-blake2`) if it does not already exist.
4. Deploys the backup script (`0700`), which runs `pg_dumpall` on the PostgreSQL containers (`authentik-db`, `sonarqube_db`, `vikunja_db`, `wiki_db`), creates a `zstd,3`-compressed archive of the data and stack directories, and applies retention (7 daily, 4 weekly, 6 monthly) followed by `borg compact`.
5. Schedules the nightly cron job at `03:00`.

## Automated dependency updates

Renovate (`renovate.json`) scans Compose templates under `templates/` every weekend, groups minor and patch updates into a single pull request, and ignores Nextcloud AIO's `:latest` template under `templates/nextcloud/`.

## Post-deployment configuration

Ansible handles **deployment and host configuration**, not the internal state of each application. Once containers are running, link the services via their respective admin interfaces.

**Authentik:** create providers and applications to enable SSO across services. *See docs:* [Authentik application integration](https://docs.goauthentik.io/docs/providers/)

**Nextcloud:** configure OpenID Connect (OIDC) with Authentik. *See docs:* [Nextcloud OIDC integration](https://docs.goauthentik.io/integrations/services/nextcloud/)


**Wiki.js:** configure OAuth2 synchronization with Authentik.

**SonarQube:** configure SAML with Authentik and update the base URL in settings. *See docs:* [SonarQube SAML authentication](https://docs.sonarsource.com/sonarqube-server/latest/instance-administration/authentication/saml/overview/)

**Grafana:** connect to Authentik via OAuth (Generic OAuth environment variables are configured in the Compose template).

**Vikunja and Audiobookshelf:** configure native OIDC providers matching the client ID and secret stored in the vault.

### Header-based authentication (ForwardAuth)

**Homepage and Navidrome:** placed behind Traefik's ForwardAuth middleware. Configure a **Proxy Provider** in Authentik to handle authentication and pass the expected identity headers (such as `X-authentik-username`).

### Internal logic and security

**Grafana data sources:** add **Prometheus** (`http://prometheus:9090`) and **Loki** (`http://loki:3100`) as internal data sources.

## Security posture

* **Network security:** no incoming ports are open on the local router, external traffic is routed through a Cloudflare Tunnel directly to Traefik.
* **Identity-aware access:** sensitive applications are protected behind Authentik via ForwardAuth, OIDC, OAuth2, or SAML.
* **Secrets management:** credentials are encrypted with Ansible Vault and rendered with `0600` permissions on target hosts.
* **Backup isolation:** remote backups use client-side encryption over a dedicated SSH key.
* **Container hardening:** services follow least-privilege restrictions where supported (non-root UID/GID execution, `read_only: true` filesystems with scoped `tmpfs` mounts, `no-new-privileges:true`, and dropping unnecessary kernel capabilities).

## Disclaimer

This repository is public for educational purposes, to share architectural ideas, and to serve as my personal backup. Because it is tailored to my specific home setup and domain names, **I do not accept pull requests (PRs)**. Feel free to fork this project and adapt it to build your own infrastructure.