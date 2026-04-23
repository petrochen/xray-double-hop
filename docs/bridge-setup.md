# Domestic Bridge Server Setup

## Role in the Architecture

The bridge is a VPS inside the censored region. Clients connect to it on port 443 using VLESS+XHTTP+Reality. The bridge terminates the client-facing VLESS session and forwards all traffic to the foreign egress server via a second VLESS+XHTTP+Reality tunnel. From the local ISP's perspective, the client is making HTTPS requests to a domestic IP — the actual destination is never visible.

## Requirements

- VPS in the censored region (use a domestic cloud provider: e.g., domestic cloud, local VDS providers)
- Ubuntu 20.04+ or Debian 11+ (systemd required for the service unit)
- Port 443 available (not occupied by nginx or any other listener)
- At least 1 vCPU, 512 MB RAM — Xray is lightweight
- Outbound connectivity to the egress server on port 8443

## Step 1: Install Xray

The official installer script from XTLS deploys the binary, systemd service unit, and default config structure:

```bash
bash <(curl -Ls https://raw.githubusercontent.com/XTLS/Xray-install/main/install-release.sh)
```

This installs to `/usr/local/bin/xray`, config at `/usr/local/etc/xray/config.json`, service as `xray.service`.

Verify:

```bash
xray version
# Expected: Xray 24.x.x (go1.2x ...)
```

## Step 2: Download Geodata

Xray's routing engine uses geoip and geosite databases for classifying traffic by origin country and domain category. These are **not bundled** with the binary — download separately:

```bash
curl -sL -o /usr/local/share/xray/geoip.dat \
  https://github.com/v2fly/geoip/releases/latest/download/geoip.dat

curl -sL -o /usr/local/share/xray/geosite.dat \
  https://github.com/v2fly/domain-list-community/releases/latest/download/dlc.dat
```

Why v2fly databases instead of the official Xray ones: the v2fly community databases have more granular `geosite:category-ru` entries covering domestic CDNs, payment systems, and government domains — important for correct split routing on the bridge.

Without these files, any routing rule referencing `geoip:ru` or `geosite:category-ru` will silently fail and all traffic will hit the default (last) outbound rule.

## Step 3: Select the SNI Domain

The Reality `dest` must point to a live TLS 1.3 server that would plausibly receive connections from a domestic IP. Run this from the bridge server — not from your local machine:

```bash
for d in popular-domestic-site.example another-domestic-site.example; do
  h2=$(curl -sI --max-time 5 --http2 -o /dev/null -w "%{http_version}" "https://$d" 2>/dev/null)
  code=$(curl -sI --max-time 5 -o /dev/null -w "%{http_code}" "https://$d" 2>/dev/null)
  echo "$d  HTTP/$h2  CODE=$code"
done
```

Pick a domain with `HTTP/2` and `CODE=200` or `CODE=301`. The domain must be reachable from your specific VPS — some providers block certain networks.

## Step 4: Generate Credentials

```bash
# Reality x25519 keypair for the bridge inbound
xray x25519
# Save: Private key → BRIDGE-PRIVATE-KEY
#       Public key  → BRIDGE-PUBLIC-KEY (goes in client vless:// URLs)

# ShortId: random 8-byte hex string
openssl rand -hex 8
# Save: e.g. a1b2c3d4e5f67890 → BRIDGE-SHORT-ID

# XHTTP path: unpredictable path component
openssl rand -hex 8 | sed 's/^/\//'
# Save: e.g. /c0ffee1234567890 → BRIDGE-PATH

# User UUIDs (one per user)
cat /proc/sys/kernel/random/uuid   # user1
cat /proc/sys/kernel/random/uuid   # user2
```

The bridge inbound credentials (PUBLIC-KEY, SHORT-ID, PATH, user UUIDs) go into client `vless://` URLs. Keep PRIVATE-KEY on the server only.

## Step 5: Write the Config

`/usr/local/etc/xray/config.json`:

```json
{
  "log": {
    "loglevel": "warning"
  },
  "inbounds": [
    {
      "listen": "0.0.0.0",
      "port": 443,
      "tag": "client-in",
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "<UUID-USER-1>", "email": "user1@vpn" },
          { "id": "<UUID-USER-2>", "email": "user2@vpn" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "reality",
        "xhttpSettings": {
          "path": "<BRIDGE-PATH>",
          "mode": "auto"
        },
        "realitySettings": {
          "show": false,
          "dest": "<SNI-DOMAIN>:443",
          "serverNames": ["<SNI-DOMAIN>"],
          "privateKey": "<BRIDGE-PRIVATE-KEY>",
          "shortIds": ["<BRIDGE-SHORT-ID>"]
        }
      }
    }
  ],
  "outbounds": [
    {
      "tag": "foreign-egress",
      "protocol": "vless",
      "settings": {
        "vnext": [
          {
            "address": "<EGRESS-IP>",
            "port": 8443,
            "users": [{ "id": "<BRIDGE-UUID>", "encryption": "none" }]
          }
        ]
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "reality",
        "xhttpSettings": {
          "path": "<EGRESS-PATH>",
          "mode": "auto"
        },
        "realitySettings": {
          "fingerprint": "chrome",
          "serverName": "<EGRESS-SNI-DOMAIN>",
          "publicKey": "<EGRESS-PUBLIC-KEY>",
          "shortId": "<EGRESS-SHORT-ID>"
        }
      }
    },
    { "protocol": "freedom", "tag": "direct" },
    { "protocol": "blackhole", "tag": "block" }
  ],
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      {
        "type": "field",
        "ip": ["geoip:private"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "domain": ["geosite:category-ru"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "ip": ["geoip:ru"],
        "outboundTag": "direct"
      },
      {
        "type": "field",
        "network": "tcp,udp",
        "outboundTag": "foreign-egress"
      }
    ]
  }
}
```

### Config Field Rationale

**`domainStrategy: "IPIfNonMatch"`**
When a routing rule references IP-based matchers (`geoip:ru`) but the traffic carries only a domain name (from a DNS query or SOCKS5 connect-with-hostname), Xray resolves the domain to an IP before evaluating IP rules. Without this, domain-based traffic bypasses all `geoip:` rules and everything goes to egress unnecessarily. The alternative `AsIs` skips resolution and only matches domain rules; `IPOnDemand` resolves every domain unconditionally.

**Routing rule order (evaluated top-to-bottom, first match wins)**

1. `geoip:private` → `direct`: RFC 1918 addresses (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) and loopback go direct. Prevents routing bridge's own internal traffic through egress.
2. `geosite:category-ru` → `direct`: Domestic domains (based on v2fly community list) go direct. This is the primary split-routing mechanism. Covers domestic CDNs, payment systems, and government domains.
3. `geoip:ru` → `direct`: Domestic IP ranges go direct. Catches IPs not covered by domain rules — e.g., a service with a non-domestic-TLD domain hosted on domestic infrastructure.
4. `network: tcp,udp` → `foreign-egress`: Catch-all. All remaining traffic goes through the double-hop to egress.

**Why direct routing for domestic resources matters**: Without it, traffic to domestic sites would traverse bridge→egress→back to the censored region, adding unnecessary latency and making the traffic pattern suspicious (domestic IP connecting to foreign VPS which then connects back to domestic servers).

## Step 6: Start and Enable

```bash
systemctl restart xray
systemctl enable xray
systemctl status xray
```

Verify the inbound is listening:

```bash
ss -tlnp 'sport = :443'
# Expected: LISTEN 0.0.0.0:443 ... xray
```

## Step 7: Firewall

```bash
ufw allow 22/tcp comment 'SSH'
ufw allow 443/tcp comment 'Xray-VLESS-Reality'
ufw enable
ufw status verbose
```

Do **not** expose port 8080 (Xray API) unless you explicitly need remote runtime stats queries.

## Docker Variant

If you prefer container isolation:

```bash
docker run -d \
  --name xray-bridge \
  --restart always \
  --network host \
  -v /etc/xray:/etc/xray:ro \
  teddysun/xray:latest
```

**Why `--network host` is required**: Xray binds to `0.0.0.0:443` inside the container. With bridge networking (`-p 443:443`), Docker adds a NAT layer via `iptables` MASQUERADE rules. This rewrites the source IP of outbound connections from the bridge to egress — the egress server sees the Docker bridge IP (172.17.0.x) instead of the VPS public IP, which can break IP-based allow-listing on egress and complicates logging. With `--network host`, the container shares the host network namespace directly: no NAT, no source IP rewriting, and no iptables overhead on the forwarded path.

Place config at `/etc/xray/config.json` (host path, mounted read-only into container).

## Verification Checklist

```bash
# Xray process running
systemctl status xray | grep 'Active:'

# Port 443 listening
ss -tlnp 'sport = :443'

# Recent logs (no fatal errors)
journalctl -u xray -n 30 --no-pager

# Outbound connectivity to egress
nc -zv -w5 <EGRESS-IP> 8443
# Expected: Connection to <EGRESS-IP> 8443 port [tcp/*] succeeded!

# Geodata files present
ls -lh /usr/local/share/xray/geoip.dat /usr/local/share/xray/geosite.dat

# Config syntax valid
xray run -test -config /usr/local/etc/xray/config.json
# Expected: Configuration OK.
```
