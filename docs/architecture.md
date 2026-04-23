# Architecture

## Data Plane Topology

```
┌─────────────┐                    ┌─────────────┐                    ┌─────────────┐
│   Client    │  VLESS+XHTTP+Reality │Domestic Bridge│ VLESS+XHTTP+Reality │   Egress    │
│             │ ──────────────────► │               │ ──────────────────► │             │ ──► Internet
│  v2rayNG    │   :443              │ domestic VPS  │   :8443             │  Europe/US  │
│  Happ/INCY  │   SNI: local-domain │               │   SNI: your.domain  │             │
└─────────────┘                    └──────┬──────┘                    └─────────────┘
                                          │
                                          │ geoip:ru / geosite:category-ru
                                          │ ──► direct (bypass egress)
                                          │
                                       Freedom
```

Each hop is an independent Xray instance with its own:

- x25519 Reality keypair
- UUID namespace (client UUIDs ≠ bridge-to-egress UUID)
- shortId
- XHTTP path
- SNI target

## Why Double-Hop

### Evidence from Xray-core

**[Issue #4846](https://github.com/XTLS/Xray-core/issues/4846)** (open, 37 comments, 2025-06-27):
The national DPI system applies a heuristic: any TCP/TLS connection to a "suspicious" foreign IP where downstream exceeds ~15-20KB is silently frozen. The reporter notes: _"It doesn't matter whether it's 'legitimate' HTTPS traffic or whether someone is mimicking it. They don't pay attention to that now."_

This is NOT a protocol-specific fingerprint — it targets ALL long-lived connections to foreign hosting IPs.

**[Issue #5332](https://github.com/XTLS/Xray-core/issues/5332)** (closed, 147 comments, 2025-11-23):
Confirms Reality stopped working on one ISP to foreign servers while domestic servers work. User `tytapory` confirms the chain through a domestic server works: _"a domestic server masquerading as my site → a server in Kazakhstan → the US. The chained setup works for my friends in locations where my other direct configs fail."_

### ISP Perspective

| What ISP sees                           | Risk level                                                |
| --------------------------------------- | --------------------------------------------------------- |
| Client → domestic VPS (domestic HTTPS)  | **Zero** — routine datacenter traffic                     |
| Client → Hetzner/OVH/DO (foreign HTTPS) | **High** — known VPN hosting, flagged for deep inspection |

## Design Principles

### 1. Thin Client, Fat Bridge

From iOS constraints ([#4422](https://github.com/XTLS/Xray-core/issues/4422): packet tunnel memory limit, [#5344](https://github.com/XTLS/Xray-core/issues/5344): high RAM with XHTTP):

- Client config: single outbound to bridge. No DNS resolution, no routing rules, no geodata.
- Bridge config: split routing with geodata (geoip.dat + geosite.dat). Domestic traffic direct, foreign through egress.
- Egress config: minimal — `freedom` outbound only.

### 2. One Role Per Listener

From [#4832](https://github.com/XTLS/Xray-core/issues/4832) (fallback-by-path issues with XHTTP), [#2108](https://github.com/XTLS/Xray-core/issues/2108) (fallback for Reality: not planned), [#2374](https://github.com/XTLS/Xray-core/issues/2374) (multi-destination on one port):

Do not multiplex services on a single port with fallback rules. Each IP:port serves one purpose:

- Bridge :443 → client inbound
- Egress :443 → direct client inbound (users outside the censored region)
- Egress :8443 → bridge inbound

### 3. No Observatory Failover

From [#5295](https://github.com/XTLS/Xray-core/issues/5295) (observatory shows alive but traffic goes to dead), [#5238](https://github.com/XTLS/Xray-core/issues/5238) (burstObservatory ergonomics):

Do not rely on built-in observatory/balancer for critical failover. Instead:

- Give users multiple bridge profiles (manual failover)
- Static bridge→egress pairing (changed via config update, not runtime)

### 4. Self-Steal Reality on Egress

Egress runs nginx with a real Let's Encrypt certificate for `your.domain`. Reality `dest` points to `127.0.0.1:<nginx-port>`. When DPI probes the egress IP with SNI `your.domain`:

1. Reality proxies the TLS handshake to nginx
2. nginx serves the real certificate
3. DPI sees: SNI matches domain, domain resolves to this IP, valid cert → legitimate

This is the strongest Reality configuration because there is zero mismatch between SNI, IP, and certificate.

## Routing Strategy

### Bridge (where routing lives)

```json
{
  "domainStrategy": "IPIfNonMatch",
  "rules": [
    { "ip": ["geoip:private"], "outboundTag": "direct" },
    { "domain": ["geosite:category-ru"], "outboundTag": "direct" },
    { "ip": ["geoip:ru"], "outboundTag": "direct" },
    { "network": "tcp,udp", "outboundTag": "foreign-egress" }
  ]
}
```

`domainStrategy: IPIfNonMatch` — try domain rules first, resolve to IP only if no domain match. This ensures domestic CDN domains go direct even if their IPs are outside `geoip:ru`.

### Egress (minimal)

No routing rules beyond API. The egress is intentionally "dumb" — it accepts authenticated VLESS and forwards via `freedom`. This simplifies debugging and reduces attack surface.

## Scaling

Minimum viable: 1 bridge + 1 egress. Production recommended: 3+3 with provider diversity.

| Tier             | Count | Purpose                                                                                    |
| ---------------- | ----- | ------------------------------------------------------------------------------------------ |
| Domestic Bridges | 1-3   | Different ASNs (domestic cloud providers). User gets multiple profiles for manual failover |
| Foreign Egress   | 1-3   | Different providers (Hetzner, OVH, Stark). Each bridge paired to a primary egress          |
| Control Plane    | 0-1   | Optional config management (Remnawave, custom). Out of data path                           |
