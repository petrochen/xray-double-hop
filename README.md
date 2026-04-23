# Xray Double-Hop: VLESS+XHTTP+Reality Chain Proxy

Production-tested architecture for bypassing state DPI in censored regions using a domestic entry node chained to a foreign egress. Verified working as of April 2026.

## Problem

The national DPI system blocks foreign VPS IPs at the ASN level. Direct `client → foreign_server` connections fail regardless of protocol or transport obfuscation. Additionally:

- **TCP+Vision padding** is fingerprinted via static parameters ([Xray-core#5332](https://github.com/XTLS/Xray-core/issues/5332))
- **Downstream freeze** occurs on TCP/TLS connections to suspicious foreign IPs after ~15-20KB ([Xray-core#4846](https://github.com/XTLS/Xray-core/issues/4846))
- WireGuard, OpenVPN, and WARP are protocol-detected and blocked

## Solution

```
Client ──XHTTP+Reality──► Domestic Bridge ──XHTTP+Reality──► Foreign Egress ──► Internet
                :443                                           :8443
          SNI: popular-domestic-site.example             SNI: your.domain
     ISP sees: domestic HTTPS                      Bridge→Egress: separate Reality session
```

Two independent Xray instances. Each hop has its own x25519 keypair, UUID, shortId, and XHTTP path. The bridge performs split routing: `geoip:ru` + `geosite:category-ru` → direct, everything else → egress.

## Why XHTTP, not TCP/WS/gRPC

XHTTP is the current baseline transport in the Xray ecosystem. From [Discussion #4113](https://github.com/XTLS/Xray-core/discussions/4113) (RPRX, lead developer): _"XHTTP 全场景通吃的时代正式到来"_ — XHTTP dominates all scenarios.

| Transport  | Issue                                                                                                                                                                           |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TCP+Vision | Static padding fingerprinted by state DPI. `flow: xtls-rprx-vision` breaks in bridge scenarios ([#2664](https://github.com/XTLS/Xray-core/issues/2664): `tls: bad record MAC`)  |
| WebSocket  | WS upgrade handshake is trivially detectable                                                                                                                                    |
| gRPC       | Connection cancellation issues under load; less mature than XHTTP                                                                                                               |
| **XHTTP**  | HTTP POST/GET request-response pattern. Indistinguishable from normal H2 traffic. No `flow` needed. Default mode for Reality is `stream-one` (bidirectional, single connection) |

Key: XHTTP with Reality defaults to `stream-one` mode. `packet-up` is for CDN/middlebox traversal only. See [v25.4.30 release notes](https://github.com/XTLS/Xray-core/releases/tag/v25.4.30).

## Architecture Decisions

| Decision                     | Rationale                                                                                                                                                                         | Source                                                                                            |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Domestic entry node          | The national DPI system does not inspect domestic-to-domestic traffic at the same level                                                                                           | [#5332](https://github.com/XTLS/Xray-core/issues/5332): _"chain through a domestic server works"_ |
| No Vision flow               | Architecturally incompatible with XHTTP (HTTP-layer vs TLS-layer). Breaks in bridge outbound.                                                                                     | [#2664](https://github.com/XTLS/Xray-core/issues/2664), official examples use `"flow": ""`        |
| Thin client, fat bridge      | Routing logic on bridge, not client. Reduces iOS memory pressure ([#4422](https://github.com/XTLS/Xray-core/issues/4422), [#5344](https://github.com/XTLS/Xray-core/issues/5344)) | [Xray-examples](https://github.com/XTLS/Xray-examples) patterns                                   |
| Self-steal Reality on egress | Egress serves a real TLS cert (Let's Encrypt) via nginx. Reality proxies handshake to localhost. DPI sees SNI matching the IP's actual domain.                                    | [Discussion #4849](https://github.com/XTLS/Xray-core/discussions/4849)                            |
| Separate keys per hop        | Compromise of one hop's keys doesn't affect the other. Bridge UUID ≠ client UUIDs.                                                                                                | Security baseline                                                                                 |

## Quick Reference

### Key Generation

```bash
xray x25519                    # Reality keypair (private + public)
cat /proc/sys/kernel/random/uuid  # VLESS UUID
openssl rand -hex 8            # Reality shortId
openssl rand -hex 6            # XHTTP path
```

### vless:// URL Format (XHTTP)

```
vless://<UUID>@<BRIDGE_IP>:443?encryption=none&type=xhttp&path=<PATH>&security=reality&sni=<SNI>&fp=chrome&pbk=<PUBKEY>&sid=<SHORTID>#<LABEL>
```

Note: `type=xhttp` (not `splithttp` — renamed in v24.11.30). No `flow` parameter.

### SNI Selection Criteria

From [Discussion #4849](https://github.com/XTLS/Xray-core/discussions/4849) and [Issue #5223](https://github.com/XTLS/Xray-core/issues/5223):

- TLS 1.3 + H2 mandatory
- OCSP stapling preferred (non-OCSP targets cause camouflage issues)
- Must not be redirect-only
- Must be geographically plausible for the server's IP/ASN
- Bridge: a popular domestic HTTPS site (high-traffic, TLS 1.3 + H2)
- Egress: your own domain with DNS A record pointing to egress IP

Test: `xray tls ping <domain>` or `curl -sI --http2 https://<domain>` — verify H2 and 200/301.

## Documentation

- [configs/](configs/) — Example Xray server configs (bridge + egress) and nginx config
- [docs/architecture.md](docs/architecture.md) — Topology, threat model, design principles
- [docs/transport.md](docs/transport.md) — XHTTP+Reality protocol details, modes, key generation
- [docs/bridge-setup.md](docs/bridge-setup.md) — Bridge server setup (with routing and geodata)
- [docs/egress-setup.md](docs/egress-setup.md) — Egress server setup (self-steal, dual inbound)
- [docs/anti-censorship.md](docs/anti-censorship.md) — DPI threat model, countermeasures, escalation
- [docs/clients.md](docs/clients.md) — Client apps (v2rayNG, Happ, INCY) and config format
- [docs/troubleshooting.md](docs/troubleshooting.md) — Diagnostics and common issues

## Upstream References

| Resource                                                               | Relevance                                                           |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------- |
| [XTLS/Xray-core](https://github.com/XTLS/Xray-core)                    | Core engine                                                         |
| [XTLS/Xray-examples](https://github.com/XTLS/Xray-examples)            | Official config examples (VLESS-XHTTP-Reality/)                     |
| [Discussion #4113](https://github.com/XTLS/Xray-core/discussions/4113) | XHTTP spec and design rationale                                     |
| [Issue #4846](https://github.com/XTLS/Xray-core/issues/4846)           | Downstream freeze on foreign IPs (open, 37 comments)                |
| [Issue #5332](https://github.com/XTLS/Xray-core/issues/5332)           | TCP+Reality blocked, chain confirmed working (closed, 147 comments) |
| [Issue #2664](https://github.com/XTLS/Xray-core/issues/2664)           | Vision fails in bridge/relay (closed)                               |
| [Discussion #4849](https://github.com/XTLS/Xray-core/discussions/4849) | Reality target selection guidelines                                 |

## License

MIT
