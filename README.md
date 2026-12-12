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

Publish the web UI / setup wizard on **localhost only**. Until the wizard is finished, anyone who can reach it can set the admin password and take over the resolver, and Docker-published ports bypass UFW, so a host firewall does not protect a `3300:3000` mapping.

```yaml
# docker-compose.yml (excerpt)
services:
  adguard:
    ports:
      - "127.0.0.1:3300:3000"   # setup wizard + admin UI: localhost only, reach via SSH tunnel
      - "53:53/tcp"
      - "53:53/udp"
      # ...DoT/DoQ/DNSCrypt ports as needed
```

```bash
docker compose up -d
```

### 2. Initial setup

1. From your own machine, open an SSH tunnel to the VPS and keep it running:
   ```bash
   ssh -N -L 3300:127.0.0.1:3300 user@<vps-ip>
   ```
   Then open `http://localhost:3300` locally. Do not open port 3300 in the VPS/cloud firewall.
2. Set admin username and a strong, unique password.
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

In NPM, attach an **Access List** to this proxy host (IP allow-list for your home/office ranges, plus basic auth) so the dashboard is not open to the whole internet. Keep `127.0.0.1:3300` as the only direct mapping (or remove it once NPM works) and use the SSH tunnel for break-glass access.

### 4. Don't run an open resolver

Port 53 is published to the internet. Without a client allow-list, anyone can use the VPS as a resolver, including for DNS amplification attacks. In **Settings → DNS settings → Access settings → Allowed clients** (or `AdGuardHome.yaml`), allow only your networks:

```yaml
dns:
  allowed_clients:
    - 203.0.113.0/24          # your home ISP prefix (see NPM-Firewall-Security-Guide for finding it)
    - 198.51.100.17           # office / other trusted IPs
    - my-phone                # ClientID, for DoH/DoT from roaming devices
```

- For phones on changing networks, use [ClientIDs](https://github.com/AdguardTeam/AdGuardHome/wiki/Clients#clientid) (`https://dns.<your-domain>/dns-query/my-phone` or `my-phone.dns.<your-domain>` for DoT) and allow-list the ClientID instead of opening the resolver to `0.0.0.0/0`.
- DoH requests arrive from NPM, so add NPM's Docker network to `trusted_proxies` so AdGuard sees the real client IP.
- Optionally restrict port 53 in the VPS firewall to the same ranges.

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
