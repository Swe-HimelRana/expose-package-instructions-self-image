# Running Expose Tunnel with Docker
Package : [https://github.com/users/Swe-HimelRana/packages/container/package/expose-tunnel](https://github.com/users/Swe-HimelRana/packages/container/package/expose-tunnel)
This guide covers launching the Expose tunnel server with Docker Compose, attaching it to an Nginx Proxy Manager network, and connecting from your local machine with a custom subdomain.

**Example domain used below:** `tunnel.example.com` (replace with your real domain).

---

## 1. Prerequisites

- Docker and Docker Compose on the server
- Nginx Proxy Manager (NPM) running in Docker, with a network named `nginx-proxy-admin-default`
- Your domain (e.g. `tunnel.example.com`) pointing to the server (or use NPM’s DNS challenge for wildcard)

---

## 2. Environment (`.env`)

Copy the example env file and set your values:

```bash
cp .env-example .env
```

Edit `.env`:

```env
# Port the Expose server listens on (inside container and on host if published)
PORT=8080

# Public domain for tunnels (e.g. app1.tunnel.example.com)
DOMAIN=tunnel.example.com

# Admin dashboard HTTP basic auth (for https://expose.tunnel.example.com)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=your-secure-password
```

| Variable           | Example                | Description                                           |
| ------------------ | ---------------------- | ----------------------------------------------------- |
| `PORT`           | `8080`               | Port Expose listens on                                |
| `DOMAIN`         | `tunnel.example.com` | Your public domain (tunnels:`*.tunnel.example.com`) |
| `ADMIN_USERNAME` | `admin`              | Username for the admin dashboard                      |
| `ADMIN_PASSWORD` | (strong password)      | Password for the admin dashboard                      |

---

## 3. Docker Compose

The stack uses the **`nginx-proxy-admin-default`** network so Nginx Proxy Manager can reach the Expose container by name.

**Full `docker-compose.yml`:**

```yaml
# Expose tunnel server
# - Domain: tunnel.example.com (tunnels: <subdomain>.tunnel.example.com)
# - Subdomains: enabled (each client gets a subdomain)
# - Auth: clients must use a secret token to create tunnels (validateAuthTokens)
# - Admin dashboard: https://expose.tunnel.example.com (basic auth)

services:
  expose:
    image: ghcr.io/swe-himelrana/expose-tunnel:latest
    container_name: expose-tunnel
    extra_hosts:
      - "host.docker.internal:host-gateway"
    ports:
      - "${PORT:-8080}:${PORT:-8080}"
    environment:
      port: ${PORT:-8080}
      domain: ${DOMAIN}
      username: ${ADMIN_USERNAME}
      password: ${ADMIN_PASSWORD}
      exposeConfigPath: /src/config/expose.php
    restart: unless-stopped
    volumes:
      - expose-data:/root/.expose

volumes:
  expose-data:

networks:
  default:
    external: true
    name: nginx-proxy-admin-default
```

**Change the network if your nginx proxy manager using a diffrent network **(NPM usually creates it):

```bash
docker network create nginx-proxy-admin-default
```

**Start Expose:**

```bash
docker compose up -d
```

**Verify:**

```bash
docker compose ps
docker compose logs -f expose
```

The Expose container will be named `expose-tunnel` and will be reachable on the `nginx-proxy-admin-default` network at **`expose-tunnel:8080`**.

---

## 4. Nginx Proxy Manager configuration

In NPM, add a **Proxy Host** that sends traffic to the Expose container.

### 4.1 Details tab

| Field                           | Value                                                     |
| ------------------------------- | --------------------------------------------------------- |
| **Domain Names**          | `tunnel.example.com` and `*.tunnel.example.com`       |
| **Scheme**                | `http`                                                  |
| **Forward Hostname / IP** | `expose-tunnel` (Docker service name on shared network) |
| **Forward Port**          | `8080`                                                  |
| **Cache Assets**          | Off (optional)                                            |
| **Block Common Exploits** | On (optional)                                             |

So NPM forwards to: **`http://expose-tunnel:8080`**.

### 4.2 Custom Nginx configuration (Advanced tab)

In Nginx Proxy Manager, open your Expose proxy host → **Advanced** tab → **Custom Nginx Configuration**, and add the following so proxying and WebSockets work correctly:

```nginx
# Required for Expose tunnels (correct host and client info)
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;

# WebSocket upgrade support (Expose uses WebSockets for tunnel control)
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";

# Avoid buffering WebSocket and long-lived tunnel traffic
proxy_buffering off;

# Timeouts for long-running tunnels (defaults are too short)
proxy_connect_timeout 3600s;
proxy_send_timeout 3600s;
proxy_read_timeout 3600s;
```

| Directive | Purpose |
| --------- | ------- |
| `Host`, `X-Real-IP`, `X-Forwarded-For` | Pass original host and client IP to Expose. |
| `X-Forwarded-Proto` | Tells Expose the request was HTTPS (needed if NPM terminates SSL). |
| `Upgrade`, `Connection "upgrade"` | Required for WebSocket connections used by the tunnel. |
| `proxy_buffering off` | Stops Nginx buffering WebSocket/tunnel stream. |
| `proxy_*_timeout 3600s` | Keeps tunnel connections open (1 hour; increase if needed). |

Do **not** add `proxy_set_header Connection ""` or anything that strips the `Connection` header, or WebSockets will fail.

### 4.3 SSL tab (recommended)

- **SSL Certificate:** Request a new Let’s Encrypt certificate.
- Use a **wildcard** certificate for `*.tunnel.example.com` and `tunnel.example.com` if your DNS supports a wildcard record (e.g. `*.tunnel.example.com` → server IP).
- Or add separate certificates for `tunnel.example.com` and each subdomain you use.

### 4.4 Summary

- **Admin dashboard:** `https://expose.tunnel.example.com` (HTTP basic auth with `ADMIN_USERNAME` / `ADMIN_PASSWORD`).
- **Tunnels:** `https://<subdomain>.tunnel.example.com` (e.g. `https://app1.tunnel.example.com`).

---

## 5. Connect from your local machine (with subdomain)

### 5.1 Install Expose client

```bash
# macOS (Homebrew)
brew install expose

# Or via PHP/Composer
composer global require beyondcode/expose
expose
```

### 5.2 Get an auth token

1. Open **https://expose.tunnel.example.com** in a browser.
2. Log in with `ADMIN_USERNAME` and `ADMIN_PASSWORD`.
3. Create a user (e.g. “myuser”) and copy the **auth token** (e.g. `a1b2c3d4-e5f6-...`).

### 5.3 Share a local site (random subdomain)

```bash
expose share http://localhost:8000 \
  --auth=YOUR_AUTH_TOKEN \
  --server-host=tunnel.example.com \
  --server-port=443
```

Use `--server-port=443` if NPM serves HTTPS on 443; use `80` for HTTP.

Your app will be available at `https://<random-subdomain>.tunnel.example.com`.

### 5.4 Share with a fixed subdomain (e.g. `app1.tunnel.example.com`)

```bash
expose share http://localhost:8000 \
  --subdomain=app1 \
  --auth=YOUR_AUTH_TOKEN \
  --server-host=tunnel.example.com \
  --server-port=443
```

Your app will be at **https://app1.tunnel.example.com**.

### 5.5 Optional: set token and server once

```bash
# Set default auth token (saved in config)
expose token YOUR_AUTH_TOKEN

# Then share (use your server host/port if not default)
expose share http://localhost:8000 \
  --subdomain=app1 \
  --server-host=tunnel.example.com \
  --server-port=443
```

---

## 6. Quick reference

| What                 | URL or command                                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Admin dashboard      | `https://expose.tunnel.example.com`                                                                                   |
| Example tunnel URL   | `https://app1.tunnel.example.com`                                                                                     |
| NPM → Expose        | `http://expose-tunnel:8080`                                                                                           |
| Docker network       | `nginx-proxy-admin-default`                                                                                           |
| Share with subdomain | `expose share http://localhost:8000 --subdomain=app1 --auth=TOKEN --server-host=tunnel.example.com --server-port=443` |

Replace `tunnel.example.com` and `YOUR_AUTH_TOKEN` with your domain and token.


For more info check this repo: [Main Expose Repo on GitHub](https://github.com/exposedev/expose)
