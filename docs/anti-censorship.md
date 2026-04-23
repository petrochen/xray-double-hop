# Threat Model and Anti-Censorship Analysis

## TSPU: Technical Overview

TSPU (Технические Средства Противодействия Угрозам — Technical Means of Countering Threats) is Russia's deep packet inspection infrastructure mandated by the Sovereign Internet Law (FZ-90, 2019). Hardware is deployed at ISP uplinks by vendors including Echelon and EcoFilter. The system operates as an inline traffic analyzer capable of both passive fingerprinting and active blocking.

TSPU capabilities are documented through empirical testing by OONI, RIPE Atlas probes, and community reverse engineering. Key references:

- [OONI Russia blocking measurements](https://ooni.org/country/ru)
- [XTLS/Xray-core#5332](https://github.com/XTLS/Xray-core/issues/5332) — TCP+Reality blocking via Vision padding fingerprint
- [XTLS/Xray-core#4846](https://github.com/XTLS/Xray-core/issues/4846) — downstream connection freezing under TSPU
- [XTLS/Xray-core#4113](https://github.com/XTLS/Xray-core/discussions/4113) — XHTTP design rationale and TSPU evasion approach
- [XTLS/Xray-core#2664](https://github.com/XTLS/Xray-core/issues/2664) — Vision breakage in chained proxy scenarios

---

## Threat Model Table

| Attack Vector                            | TSPU Mechanism                                                                                                                                                         | Severity   | Countermeasure in This Architecture                                                                                                            | Residual Risk                                                                |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **IP/ASN blocklist**                     | Block all IPs belonging to known foreign hosting providers (Hetzner, OVH, DigitalOcean, Vultr, Linode, Stark Industries)                                               | Critical   | Double-hop: client connects to a Russian VPS. Russian IP is not on foreign blocklists.                                                         | Low — Russian VPS IP could be blocked if reported/detected                   |
| **TCP+Vision padding fingerprint**       | Analyze TLS record lengths; Vision produces a static padding pattern that is distinguishable from browser TLS ([#5332](https://github.com/XTLS/Xray-core/issues/5332)) | High       | No Vision/flow in this architecture. XHTTP does not use Vision at any hop.                                                                     | None — attack vector eliminated                                              |
| **Persistent TLS stream analysis**       | Long-lived TLS sessions to foreign IPs with non-browser traffic patterns (no HTTP semantics, no Host headers)                                                          | High       | XHTTP carries valid HTTP request/response frames inside TLS. Each VLESS session looks like an HTTP API call or upload.                         | Low — HTTP pattern must be maintained correctly                              |
| **WebSocket detection**                  | HTTP 101 Upgrade + `Sec-WebSocket-Key` header fingerprint                                                                                                              | High       | XHTTP does not use WebSocket. No Upgrade header.                                                                                               | None                                                                         |
| **SNI inspection**                       | Block or flag connections with SNI pointing to known proxy/VPN domains, or foreign SNI from Russian IPs                                                                | Medium     | Reality presents SNI of a legitimate Russian domain (e.g., `www.sberbank.ru`). Valid TLS certificate from the real domain is served to probes. | Medium — if the SNI domain itself gets blocked                               |
| **JA3/JA4 TLS fingerprint**              | Client Hello fingerprint: cipher suite order, extensions, ALPN, TLS version                                                                                            | Medium     | `fingerprint=chrome` via uTLS produces a valid Chrome ClientHello. Indistinguishable from a real browser at the TLS layer.                     | Low — uTLS fingerprints are maintained but can lag Chrome releases           |
| **DNS poisoning**                        | Inject forged DNS responses for blocked domains                                                                                                                        | Medium     | Clients connect to the bridge IP directly — no DNS resolution for the blocked destination occurs on the client.                                | None for client; bridge resolves Russian domains directly                    |
| **Traffic volume / timing analysis**     | Statistical correlation of traffic patterns across ingress/egress points                                                                                               | Low-Medium | XHTTP's short HTTP cycles break long-lived stream correlation. Double-hop adds an additional correlation barrier.                              | Medium — sophisticated nation-state adversary with visibility into both hops |
| **gRPC/H2 connection cancellation**      | Active RST injection into H2 streams to break VPN connections ([#4846](https://github.com/XTLS/Xray-core/issues/4846))                                                 | Medium     | XHTTP over HTTP/1.1 is the default for `stream-one`; not affected by H2 GOAWAY/RST injection.                                                  | Low                                                                          |
| **Port 443 non-TLS traffic detection**   | Expect TLS ClientHello on port 443; block if first bytes don't match                                                                                                   | Low        | Xray on port 443 processes real TLS (Reality). Every connection begins with a valid TLS handshake.                                             | None                                                                         |
| **Active probing of server IP**          | TSPU sends its own TLS connections to the server IP to fingerprint behavior                                                                                            | Medium     | Reality `dest` fallback serves real nginx content with a valid Let's Encrypt cert (self-steal). Probes receive a legitimate HTTP 200 response. | Low                                                                          |
| **Cloudflare WARP blocking**             | Protocol and ASN-based blocking of WARP endpoints                                                                                                                      | Ref only   | Not used in this architecture.                                                                                                                 | N/A                                                                          |
| **WireGuard/OpenVPN protocol detection** | Fixed protocol headers, UDP port patterns                                                                                                                              | Ref only   | Not used in this architecture.                                                                                                                 | N/A                                                                          |

---

## Current Blocking Landscape (April 2026)

### Confirmed Blocked

- Foreign VPS ASNs: Hetzner (AS24940), OVH (AS16276), DigitalOcean (AS14061), Vultr (AS20473), Stark Industries (AS44477), Linode/Akamai (AS63949). Block is at IP level — any IP within these ASNs is unreachable from most Russian ISPs.
- VPN protocols: WireGuard (UDP with fixed handshake header), OpenVPN (TLS+custom framing), IPsec (IKE on UDP 500/4500).
- Cloudflare WARP (protocol fingerprint + Cloudflare IP ranges).
- Xray TCP+Reality with Vision flow: static padding pattern identified and blocked as of late 2024 ([#5332](https://github.com/XTLS/Xray-core/issues/5332)).

### Not Currently Blocked

- HTTPS traffic to Russian IPs (expected to remain unblocked — blocking it would break domestic commerce).
- HTTP/2 with normal browser traffic patterns.
- XHTTP transport (as of April 2026 — monitor [Xray-core issues](https://github.com/XTLS/Xray-core/issues) for changes).
- Russian VPS providers: Yandex Cloud, Selectel, VDS.ru, TimeWeb, REG.ru, Beget — all accessible from Russian ISPs.

---

## Escalation Matrix

| Scenario                                                                            | Detection Signal                                                                                                                                                   | Response                                                                                                                                                                                                                                                                                                                        | Timeline   |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **Bridge IP blocked**                                                               | Clients report "Connection refused" or timeout on port 443 to bridge IP. Confirmed by `nc -zv -w5 <bridge-ip> 443` from a Russian mobile network.                  | Provision new VPS at a different Russian provider. Update all client `vless://` URLs with new IP. Old clients need URL update — no server-side config change on egress.                                                                                                                                                         | <1 hour    |
| **Bridge provider ASN blocked** (e.g., all Yandex Cloud IPs)                        | Same symptom as above but affects all IPs from that provider.                                                                                                      | Migrate bridge to a different Russian provider (Selectel, VDS.ru, TimeWeb). Providers with smaller AS footprints are harder to bulk-block.                                                                                                                                                                                      | 2–4 hours  |
| **SNI domain blocked**                                                              | Bridge connects to egress successfully, but clients cannot complete Reality handshake (TLS errors in Xray log). `curl -sI https://<sni-domain>` from bridge fails. | Switch `realitySettings.dest` and `serverNames` to a different Russian domain (see transport.md for selection criteria). Regenerate x25519 keypair, update all client URLs.                                                                                                                                                     | 1–2 hours  |
| **XHTTP pattern detected**                                                          | Connections establish but data transfer is throttled or RST-injected mid-stream. OONI data or community reports confirm XHTTP blocking.                            | Monitor [XTLS/Xray-core](https://github.com/XTLS/Xray-core/issues) for a new transport recommendation. Short-term fallback: switch XHTTP `mode` from `auto` to `packet-up` (shorter request bodies, harder to distinguish from REST API traffic). Longer-term: evaluate `httpupgrade` or next-generation transport if released. | 4–24 hours |
| **Reality fingerprint compromised** (shortId/keypair exposure)                      | No service disruption, but client anonymity may be reduced if an adversary has client config.                                                                      | Rotate x25519 keypair: `xray x25519` → update server config → update all client URLs. Old shortId can remain in `shortIds` array during transition, then removed.                                                                                                                                                               | 30 min     |
| **Egress IP blocked** (unlikely — foreign IP only contacted by bridge, not clients) | Bridge logs show outbound connection failures to egress IP. `nc -zv -w5 <egress-ip> 8443` from bridge fails.                                                       | Move egress to a different provider. Foreign provider blocklists are bridge-side, not client-side — only bridge needs updating.                                                                                                                                                                                                 | 2–4 hours  |
| **Complete XHTTP+Reality blocking**                                                 | Multiple escalation levels exhausted, no transport works.                                                                                                          | CDN fronting fallback: VLESS+WebSocket+TLS with Cloudflare as CDN intermediary (Cloudflare IPs are not blocked). Requires separate setup. Higher latency, Cloudflare sees SNI.                                                                                                                                                  | 8–24 hours |

---

## Monitoring and Early Warning

Subscribe to these channels to get early warning before your setup breaks:

- [XTLS/Xray-core GitHub Issues](https://github.com/XTLS/Xray-core/issues) — filter by label `Russia` or keyword `TSPU`
- [XTLS/Xray-core Discussions #4113](https://github.com/XTLS/Xray-core/discussions/4113) — XHTTP ongoing development
- Telegram: @ntc_party — Russian censorship circumvention technical community
- [OONI Explorer Russia](https://explorer.ooni.org/country/RU) — measurement data on blocked protocols

Set up a basic connectivity monitor on the bridge:

```bash
# Cron on bridge: test egress connectivity every 5 minutes
*/5 * * * * nc -zv -w5 <egress-ip> 8443 2>&1 | grep -q succeeded || \
  curl -s -X POST "https://api.telegram.org/bot<TOKEN>/sendMessage" \
    -d "chat_id=<CHAT_ID>&text=Bridge→Egress+connectivity+lost"
```
