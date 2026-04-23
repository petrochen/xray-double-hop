# Foreign Egress Server Setup

## Role in the Architecture

The egress server is the exit node: it receives traffic forwarded from the bridge, decapsulates the VLESS tunnel, and sends it to the open internet as `freedom` (direct). It also accepts direct VLESS connections from clients outside the censored region (or clients who choose to bypass the bridge for lower latency).

The egress runs two independent VLESS inbounds on separate ports:

- **Port 443** — direct client connections (same UUIDs as bridge clients, or separate)
- **Port 8443** — bridge connections only (dedicated UUID for bridge authentication)

Both inbounds use Reality with `dest: "127.0.0.1:9443"` pointing to a local nginx instance — this is the **self-steal** pattern described below.

## Requirements

- VPS outside the censored region (Europe preferred for latency: Hetzner, Scaleway, OVH, Vultr Frankfurt/Amsterdam)
- Ubuntu 22.04+ or Debian 12+
- Ports 443, 8443 available
- A domain with an A record pointing directly to this server's IP (no CDN proxy)
- Valid TLS certificate for that domain (Let's Encrypt)

## Step 1: Install Dependencies

```bash
apt update && apt upgrade -y
apt install -y nginx certbot python3-certbot-nginx ufw fail2ban curl

bash <(curl -Ls https://raw.githubusercontent.com/XTLS/Xray-install/main/install-release.sh)
```

## Step 2: DNS and TLS Certificate

### DNS Setup

Add an A record: `vpn.example.com → <THIS-SERVER-IP>`

The record must be **DNS-only** (no CDN proxy). If using Cloudflare, the cloud icon must be grey (DNS only), not orange. A CDN proxy would terminate TLS at the CDN edge, making the self-steal pattern impossible and exposing the origin IP to Cloudflare.

Verify propagation:

```bash
dig +short vpn.example.com A
# Must return this server's IP
```

### Obtain Let's Encrypt Certificate

```bash
# Temporary nginx config for ACME HTTP-01 challenge
cat > /etc/nginx/sites-available/vpn << 'EOF'
server {
    listen 80;
    server_name vpn.example.com;
    root /var/www/html;
    location /.well-known/acme-challenge/ { }
}
EOF
ln -sf /etc/nginx/sites-available/vpn /etc/nginx/sites-enabled/vpn
nginx -t && systemctl reload nginx

certbot certonly --nginx -d vpn.example.com \
  --non-interactive --agree-tos --email your@email.com
```

Certbot will write:

- Certificate chain: `/etc/letsencrypt/live/vpn.example.com/fullchain.pem`
- Private key: `/etc/letsencrypt/live/vpn.example.com/privkey.pem`

### Configure nginx for Self-Steal (port 9443)

```bash
cat > /etc/nginx/sites-available/vpn << 'EOF'
server {
    listen 9443 ssl http2;
    server_name vpn.example.com;

    ssl_certificate /etc/letsencrypt/live/vpn.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/vpn.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;

    # Serve plausible content
    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

server {
    listen 80;
    server_name vpn.example.com;
    return 301 https://$host$request_uri;
}
EOF

# Serve something that looks like a real site
echo '<html><head><title>Welcome</title></head><body><h1>OK</h1></body></html>' \
  > /var/www/html/index.html

nginx -t && systemctl restart nginx

# Verify self-steal target is live
curl -sI https://vpn.example.com:9443
# Expected: HTTP/2 200
```

### Certbot Renewal Considerations

Let's Encrypt certificates expire after 90 days. Certbot installs a systemd timer (`certbot.timer`) that runs renewal twice daily. The renewal uses HTTP-01 challenge on port 80.

Critical: **Certbot renewal requires port 80 to be reachable**. Ensure UFW allows port 80/tcp. After renewal, nginx automatically picks up the new certificate on the next reload — but nginx does not reload automatically post-renewal unless you add a deploy hook:

```bash
cat > /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh << 'EOF'
#!/bin/bash
systemctl reload nginx
EOF
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

Without this hook, nginx continues serving the old (expired) certificate until the next manual or automatic reload. Xray's Reality `dest` points to nginx on 9443 — an expired certificate there causes Reality handshakes to fail because Xray forwards the actual TLS certificate from nginx to the client.

## Step 3: Generate Credentials

Two independent keypairs are required — one per inbound. Sharing keys between inbounds would allow an attacker who compromises one client's configuration to probe the other inbound.

### Keypair Set 1: Direct clients (port 443)

```bash
xray x25519         # → DIRECT-PRIVATE-KEY, DIRECT-PUBLIC-KEY
openssl rand -hex 8 # → DIRECT-SHORT-ID
openssl rand -hex 8 | sed 's/^/\//' # → DIRECT-PATH

# User UUIDs (same as bridge users, or separate set)
cat /proc/sys/kernel/random/uuid   # user1-UUID
cat /proc/sys/kernel/random/uuid   # user2-UUID
```

### Keypair Set 2: Bridge connection (port 8443)

```bash
xray x25519         # → EGRESS-PRIVATE-KEY, EGRESS-PUBLIC-KEY
openssl rand -hex 8 # → EGRESS-SHORT-ID
openssl rand -hex 8 | sed 's/^/\//' # → EGRESS-PATH
cat /proc/sys/kernel/random/uuid    # → BRIDGE-UUID
```

**Handoff to bridge admin**: `EGRESS-PUBLIC-KEY`, `EGRESS-SHORT-ID`, `EGRESS-PATH`, `BRIDGE-UUID`, egress IP, port `8443`, SNI domain `vpn.example.com`. These go into the bridge's `outbounds[foreign-egress]` config.

## Step 4: Xray Configuration

`/usr/local/etc/xray/config.json`:

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "listen": "0.0.0.0",
      "port": 443,
      "tag": "direct-in",
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "<USER1-UUID>", "email": "user1@vpn" },
          { "id": "<USER2-UUID>", "email": "user2@vpn" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "reality",
        "xhttpSettings": {
          "path": "<DIRECT-PATH>",
          "mode": "auto"
        },
        "realitySettings": {
          "show": false,
          "dest": "127.0.0.1:9443",
          "serverNames": ["vpn.example.com"],
          "privateKey": "<DIRECT-PRIVATE-KEY>",
          "shortIds": ["<DIRECT-SHORT-ID>"]
        }
      }
    },
    {
      "listen": "0.0.0.0",
      "port": 8443,
      "tag": "bridge-in",
      "protocol": "vless",
      "settings": {
        "clients": [{ "id": "<BRIDGE-UUID>", "email": "bridge@vpn" }],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "reality",
        "xhttpSettings": {
          "path": "<EGRESS-PATH>",
          "mode": "auto"
        },
        "realitySettings": {
          "show": false,
          "dest": "127.0.0.1:9443",
          "serverNames": ["vpn.example.com"],
          "privateKey": "<EGRESS-PRIVATE-KEY>",
          "shortIds": ["<EGRESS-SHORT-ID>"]
        }
      }
    }
  ],
  "outbounds": [{ "protocol": "freedom", "tag": "direct" }]
}
```

### Dual-Inbound Architecture

The two inbounds share the same `dest` (nginx on 9443) and the same `serverNames` (your domain), but have completely independent x25519 keypairs and shortIds.

Why separate inbounds instead of a single inbound with all clients:

- **Isolation**: Bridge traffic and direct client traffic are logged separately (by tag). You can rate-limit or disable bridge access without touching direct client configs.
- **Key scope**: If a bridge key is compromised, rotating it does not invalidate direct client configs. The attacker cannot use the bridge keypair to connect on port 443 because the shortIds differ.
- **Port separation**: Port 8443 can be firewalled to only accept connections from the bridge's IP. Port 443 is world-accessible.

### Self-Steal Mechanism

Reality requires a `dest` that serves a real TLS handshake — when a non-Xray client (scanner, DPI probe, browser) connects to port 443 or 8443, Xray detects the absence of a valid shortId and falls back to forwarding the connection to `dest`.

By pointing `dest: "127.0.0.1:9443"` to a local nginx serving a real certificate for `vpn.example.com`:

1. The connecting scanner gets a valid TLS 1.3 handshake with a legitimate Let's Encrypt certificate.
2. It receives a real HTTP 200 response with plausible HTML content.
3. From the scanner's perspective: this is a normal HTTPS web server. Nothing suspicious.

This is called "self-steal" because Xray steals the TLS fingerprint from its own server's legitimate certificate. The certificate is identical whether the client is Xray or a browser — there's no second certificate or forged handshake.

**Critical constraint**: `dest` must be `127.0.0.1` (loopback), not `0.0.0.0` or the public IP. Xray connects to `dest` after accepting the incoming TCP connection — if `dest` pointed to the public IP on the same port, you'd get a connection loop.

## Step 5: Firewall and Service

```bash
ufw allow 22/tcp comment 'SSH'
ufw allow 80/tcp comment 'HTTP-ACME'
ufw allow 443/tcp comment 'Xray-direct'
ufw allow 8443/tcp comment 'Xray-bridge'
ufw enable

systemctl restart xray
systemctl enable xray
```

Optionally restrict port 8443 to the bridge server's IP:

```bash
ufw delete allow 8443/tcp
ufw allow from <BRIDGE-IP> to any port 8443 proto tcp comment 'Xray-bridge-restricted'
```

## Step 6: Verification

```bash
# Both Xray inbounds listening
ss -tlnp 'sport = :443' && ss -tlnp 'sport = :8443'

# nginx self-steal target responsive
curl -sI https://vpn.example.com:9443
# Expected: HTTP/2 200

# Self-steal via Xray port (should also return nginx content for non-Xray clients)
curl -sI --resolve vpn.example.com:443:<SERVER-IP> https://vpn.example.com
# Expected: HTTP/2 200 (same response from nginx, proxied by Reality fallback)

# Config syntax check
xray run -test -config /usr/local/etc/xray/config.json

# Xray logs
journalctl -u xray -n 30 --no-pager
```

## Handoff Summary

Values to provide to the bridge admin:

| Field               | Value                            |
| ------------------- | -------------------------------- |
| Egress server IP    | `<THIS-SERVER-IP>`               |
| Bridge inbound port | `8443`                           |
| EGRESS-PUBLIC-KEY   | x25519 public key for port 8443  |
| EGRESS-SHORT-ID     | shortId for port 8443            |
| EGRESS-PATH         | XHTTP path for port 8443         |
| BRIDGE-UUID         | UUID used to authenticate bridge |
| SNI domain          | `vpn.example.com`                |
