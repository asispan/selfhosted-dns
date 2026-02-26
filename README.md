# AdGuard Home — VPS DNS Deployment

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)](https://www.docker.com/)
[![AdGuard Home](https://img.shields.io/badge/AdGuard%20Home-68BC71?style=flat&logo=adguard&logoColor=white)](https://adguard.com/adguard-home/overview.html)
[![Nginx Proxy Manager](https://img.shields.io/badge/NPM-009639?style=flat&logo=nginx&logoColor=white)](https://nginxproxymanager.com/)

Self-hosted, low-latency DNS resolver for a full home network (100+ devices). Runs on a VPS with Nginx Proxy Manager for HTTPS and supports DNS-over-HTTPS (DoH), DNS-over-TLS (DoT), and DNS-over-QUIC.

---

### Key metrics (24h)

| Metric | Value |
|--------|--------|
| **DNS queries** | 38,628 |
| **Blocked by filters** | 16,155 (41.82%) |
| **Avg processing time** | **52 ms** |
| **Top upstream response** | **27–35 ms** (primary DoH) |

### Low latency

- **52 ms** average end-to-end processing per query.
- Primary upstreams (Cloudflare DoH, Google DoH) respond in **27 ms** and **35 ms** on average.
- DoH upstreams handle ~95% of queries; standard DNS and encrypted DNS stay fast under load.

### Load and clients

- **38,628 queries in 24 hours** with multiple distinct clients.
- Traffic spread across several top clients (largest single client ~54% of queries; others 3–11% each), showing many devices using the resolver.
- Filtering is effective: **41.82%** of requests blocked (ads, trackers); malware/adult blocking available and configurable.

### Upstreams in use

| Upstream | Share | Avg response |
|----------|--------|----------------|
| Cloudflare DoH | ~48% | 35 ms |
| Google DoH | ~47% | 27 ms |
| Quad9 / Mullvad (fallback) | ~5% | 53 ms / 722 ms |

### How DoH is set up

**DNS-over-HTTPS (DoH)** lets phones and browsers send DNS over HTTPS on port 443, so it looks like normal web traffic and works on locked-down networks.

- **Public endpoint**: A dedicated subdomain (e.g. `dns.<your-domain>`) is added in Nginx Proxy Manager as a **Proxy Host** pointing to the AdGuard container on **port 80** (AdGuard’s built-in DoH endpoint).
- **TLS**: NPM terminates TLS and requests a Let’s Encrypt certificate for that domain. Clients use `https://dns.<your-domain>/dns-query`.
- **Backend**: NPM forwards HTTPS requests to AdGuard over **HTTP** (optional; AdGuard can use `allow_unencrypted_doh: true`). Encryption is end-to-end from the client to NPM; the hop from NPM to AdGuard is on a private network.
- **Format**: AdGuard Home speaks **RFC 8484** (DoH wire format), not the JSON API. Mobile “Private DNS” that supports DoH (e.g. iOS, some Android builds) can use this URL.

### How DoT is set up (Android Private DNS)

**DNS-over-TLS (DoT)** uses a dedicated TLS connection on **port 853**. Android’s **Private DNS** (Settings → Network → Private DNS) prefers DoT when you enter a hostname.

- **Native in AdGuard**: AdGuard Home listens on **port 853** (TCP) for DoT. No NPM proxy is required; the container exposes `853:853` and the VPS firewall allows 853.
- **Android configuration**: In **Settings → Network & internet → Private DNS**, choose “Private DNS provider hostname” and enter your DoT hostname (e.g. `dns.<your-domain>`). The device will connect to that host on port 853 and perform TLS; the host must resolve to your VPS IP and have a valid certificate for that hostname.
- **Certificate**: For DoT, the hostname must present a valid TLS certificate. If `dns.<your-domain>` is used for both DoH (via NPM) and DoT (direct to VPS), you need AdGuard to serve DoT with that certificate. Options: (1) mount the same Let’s Encrypt cert (e.g. from NPM) into the AdGuard container and enable `tls` in AdGuard, or (2) use a separate hostname that points to the VPS and is covered by a cert AdGuard uses. Then open port **853** on the VPS so Android can connect for Private DNS over TLS.

---

## Features

- **Low-latency DNS** — Single resolver close to upstreams, tuned for fast responses
- **100+ devices** — Handles queries from IoT, phones, tablets, PCs, and smart home gear
- **Encrypted DNS** — DoH, DoT, DoQUIC, and DNSCrypt for privacy
- **Web dashboard** — Served over HTTPS via Nginx Proxy Manager
- **Multi-site sync** — Optional sync of filters and settings between VPS and local instance
- **Persistent data** — Config and stats in Docker volumes

---

## Architecture

```
                    Internet
                        │
                        ▼
              ┌─────────────────────┐
              │   VPS (DNS host)    │
              ├─────────────────────┤
              │  :53   (UDP/TCP)    │──► AdGuard Home (DNS)
              │  :853  (DoT)        │
              │  :784, :853, :8853  │    (DoQUIC)
              │  :5443 (DNSCrypt)  │
              │  :80/:443 (NPM)    │──► AdGuard Web UI (:3000)
              └─────────────────────┘
                        │
              ┌─────────┴─────────┐
              │  Home network     │
              │  (100+ devices)   │
              └───────────────────┘
```

- **DNS** is served directly from the VPS on standard and encrypted ports.
- **Web UI** is reverse-proxied through Nginx Proxy Manager with TLS (no direct exposure of container ports).
- **Data** lives in `./data/work` and `./data/conf`.

---

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Nginx Proxy Manager (NPM) on the same host or reachable network
- External NPM network: `nginx-proxy-manager_proxy-network`

### 1. Run AdGuard Home

```bash
docker compose up -d
```

### 2. Initial setup

1. Open the setup URL (e.g. `http://<vps-ip>:3300`).
2. Set admin username and password.
3. Configure:
   - **Admin interface**: `0.0.0.0:3000` (internal)
   - **DNS server**: `0.0.0.0:53`
   - **Upstream DNS**: e.g. `1.1.1.1`, `8.8.8.8`
4. Finish the wizard.

### 3. Reverse proxy (NPM)

In Nginx Proxy Manager, add a **Proxy Host**:

| Setting        | Value        |
|----------------|--------------|
| Domain         | `adguard.<your-domain>` |
| Scheme         | `http`       |
| Forward host   | `adguard`    |
| Forward port   | `3000`       |
| SSL            | Let's Encrypt, Force SSL, HTTP/2 |

After that, use the dashboard at `https://adguard.<your-domain>` and restrict or remove direct access to port 3300.

---

## DNS configuration for clients

Point devices to your VPS as DNS:

- **Primary DNS**: `<vps-ip>`
- **Secondary** (optional): Another resolver or a local AdGuard instance

### Encrypted DNS (DoH)

- **Private DNS (Android/iOS)**: `https://dns.<your-domain>/dns-query`
- AdGuard Home uses RFC 8484 (DoH wire format). NPM terminates TLS; backend to AdGuard can be HTTP.

### Port reference

| Protocol        | Port(s)        |
|----------------|----------------|
| DNS (UDP/TCP)  | 53             |
| DNS-over-TLS   | 853            |
| DNS-over-QUIC  | 784, 853, 8853 (UDP) |
| DNSCrypt       | 5443           |

---

## Management

```bash
# Start / stop / restart
docker compose up -d
docker compose down
docker compose restart

# Logs
docker compose logs -f

# Update
docker compose pull && docker compose up -d
```

### Backup

```bash
# Create backup
tar -czf adguard-backup-$(date +%Y%m%d).tar.gz data/

# Restore
tar -xzf adguard-backup-YYYYMMDD.tar.gz
docker compose restart
```

---

## Optional: multi-server sync

To keep a second AdGuard Home instance (e.g. at home) in sync with this VPS:

- Use [AdGuardHome-Sync](https://github.com/bakito/adguardhome-sync) with **ORIGIN** = this VPS (HTTPS URL) and **REPLICA** = the other instance.
- Store credentials in environment variables or a secrets manager; do not commit them.
- Prefer running sync over a VPN (e.g. Twingate) if the admin API is exposed.

Synced items typically include: filter lists, custom rules, DNS rewrites, blocked services, and client settings.

---

## License

AdGuard Home is licensed under the GPL v3. This repo documents a deployment pattern only.
