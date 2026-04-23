# Transport Layer: XHTTP + Reality

## Transport Selection Rationale

| Transport    | Status              | Notes                                                                                                                                             |
| ------------ | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| TCP + Vision | Deprecated          | Static Vision padding fingerprinted by state DPI at the packet-length distribution level ([#5332](https://github.com/XTLS/Xray-core/issues/5332)) |
| WebSocket    | Functional, fragile | WS handshake (101 Upgrade + `Sec-WebSocket-Key`) is trivially detectable; many middleboxes terminate WS for inspection                            |
| gRPC         | Functional          | Less stable under DPI; HTTP/2 GOAWAY frames and connection cancellation expose long-lived multiplexed streams                                     |
| **XHTTP**    | **Recommended**     | Short-lived HTTP/1.1 or HTTP/2 request/response cycles; statistically indistinguishable from CDN or API traffic                                   |

XHTTP is the current active development direction for Xray-core. Full design rationale and implementation notes: [Discussion #4113](https://github.com/XTLS/Xray-core/discussions/4113).

---

## XHTTP Operating Modes — Internals

XHTTP runs over HTTPS. The payload (VLESS frames) is carried inside HTTP request/response bodies. The transport behavior differs significantly between modes:

### `stream-one` (default with Reality direct connection)

- Client opens a **single long-lived HTTP/1.1 POST** request to the configured `path`.
- Upload (client→server): chunked transfer encoding, body sent incrementally.
- Download (server→client): response body streamed back without `Content-Length`.
- From DPI perspective: looks like a slow HTTP upload to a static endpoint (e.g., a file upload API).
- Optimal for direct connections where RTT is low and the path is trusted.

### `packet-up`

- Client sends **one HTTP POST per upstream chunk** of data. Each request is short, self-contained, and terminated with a proper response.
- Server accumulates chunks and streams the response independently via a separate GET or SSE-style response.
- Designed for CDN or middlebox environments where long-running request bodies are killed or buffered.
- Higher request overhead but survives aggressive HTTP normalization (e.g., AWS CloudFront, Cloudflare Workers).
- Reference: [XTLS/Xray-core#4113 comment on packet-up semantics](https://github.com/XTLS/Xray-core/discussions/4113).

### `stream-up`

- Compromise: upload is still a single streaming POST (like `stream-one`), but download multiplexing is closer to `packet-up`.
- Useful when the upstream path is reliable but the downstream path goes through a proxy that buffers large responses.

### `auto` (recommended for double-hop deployments)

- Selects `stream-one` when `security=reality` (direct TLS termination, no CDN intermediary).
- Selects `packet-up` when `security=tls` (TLS terminated by a CDN or nginx in front of Xray).
- For both hops in this architecture (bridge→Reality, egress→Reality), `auto` resolves to `stream-one`.

---

## Reality Protocol: TLS 1.3 Handshake Interception

Reality is an alternative to TLS-in-TLS (which was the Vision approach). Instead of wrapping encrypted data in another TLS layer, Reality **intercepts the TLS 1.3 handshake itself**.

### Handshake Flow

```
Client                          Xray Server (Reality)              Real SNI Target
  |                                    |                                  |
  |-- ClientHello (SNI=target.example) -> |                                |
  |                                    |-- ClientHello (forwarded) ------> |
  |                                    |<-- ServerHello + Cert ----------- |
  |                                    |                                  |
  | [Xray checks shortId in TLS session ticket / extension field]        |
  |                                    |                                  |
  | [If shortId matches: serve VLESS over this TLS session]              |
  | [If shortId absent: proxy transparently to real target]              |
  |                                    |                                  |
  |<-- ServerHello (Real cert) ------- |                                  |
  |<-- Certificate (target.example) --- |                                  |
  |=== TLS 1.3 session established ===|                                  |
  |--- VLESS frames (XHTTP bodies) -->|                                  |
```

Key properties:

- The **certificate presented to the client is the real certificate** from the SNI target (e.g., a popular domestic HTTPS site). This certificate is valid, signed by a trusted CA, and passes standard verification.
- The x25519 keypair (`privateKey`/`publicKey`) is used for **out-of-band recognition**: the client encodes the `shortId` in a TLS extension field (session ticket or similar), which Xray uses to distinguish its own clients from real TLS clients without breaking the handshake.
- A DPI system that performs TLS inspection (certificate pinning, JA3/JA4 fingerprinting) will see a valid TLS 1.3 connection to a legitimate domestic domain. It cannot distinguish this from a real browser visit.

### x25519 Key Exchange Role

The x25519 keypair serves a different purpose than standard ECDH in TLS:

- The **server's public key** is embedded in the client config and in the `vless://` URL as `pbk=`.
- The **short ID** (`sid=`) acts as a session discriminator — Xray uses it to confirm the connection is from a legitimate Xray client, not a scanner or DPI probe.
- Changing the keypair requires updating all client configurations. Rotate keys if you suspect the private key is compromised or if the national DPI system begins targeting your specific fingerprint.

---

## Why ALPN Matters

ALPN (Application-Layer Protocol Negotiation, RFC 7301) is negotiated inside the TLS ClientHello:

- If the SNI target serves HTTP/2 (`h2` ALPN), your Xray client must also advertise `h2` — otherwise the TLS fingerprint diverges from a real browser.
- Reality's `fingerprint` field (e.g., `"chrome"`) controls the entire ClientHello fingerprint including ALPN, cipher suites, TLS extensions, and their ordering.
- `"chrome"` simulates a current Chrome browser TLS fingerprint (maintained by uTLS: [refraction-networking/utls](https://github.com/refraction-networking/utls)).
- **Do not use `"none"` or `"random"` in production** — these produce JA3 hashes that don't correspond to any real browser and are trivially fingerprinted.

Verify your SNI target actually supports TLS 1.3 + H2:

```bash
openssl s_client -connect popular-domestic-site.example:443 -alpn h2 -tls1_3 2>&1 | grep -E "Protocol|ALPN"
# Expected:
#   Protocol  : TLSv1.3
#   ALPN protocol: h2
```

---

## Server-Side Configuration

### Inbound (bridge or egress)

```json
{
  "listen": "0.0.0.0",
  "port": 443,
  "protocol": "vless",
  "settings": {
    "clients": [{ "id": "<UUID>", "email": "user@vpn" }],
    "decryption": "none"
  },
  "streamSettings": {
    "network": "xhttp",
    "security": "reality",
    "xhttpSettings": {
      "path": "/your-random-path",
      "mode": "auto"
    },
    "realitySettings": {
      "show": false,
      "dest": "<sni-domain>:443",
      "serverNames": ["<sni-domain>"],
      "privateKey": "<x25519-private-key>",
      "shortIds": ["<16-hex-chars>", "<another-short-id>"]
    }
  }
}
```

Field notes:

- `show: false` — disables Reality debug output in production logs.
- `dest` — where Xray forwards TLS connections from non-Xray clients (scanners, probes). Must be a live TLS server. Using a responsive public site ensures probes get a valid response and the server doesn't appear suspicious.
- `serverNames` — list of SNI values this inbound accepts. Reject mismatches silently.
- `shortIds` — multiple shortIds can coexist; useful for key rotation without downtime.

### Client-Side Outbound

```json
{
  "protocol": "vless",
  "settings": {
    "vnext": [
      {
        "address": "<server-ip-or-domain>",
        "port": 443,
        "users": [{ "id": "<UUID>", "encryption": "none" }]
      }
    ]
  },
  "streamSettings": {
    "network": "xhttp",
    "security": "reality",
    "xhttpSettings": {
      "path": "/your-random-path",
      "mode": "auto"
    },
    "realitySettings": {
      "fingerprint": "chrome",
      "serverName": "<sni-domain>",
      "publicKey": "<x25519-public-key>",
      "shortId": "<16-hex-chars>"
    }
  }
}
```

---

## vless:// URL Format

```
vless://<UUID>@<HOST>:<PORT>?encryption=none&type=xhttp&path=<PATH>&security=reality&sni=<SNI>&fp=chrome&pbk=<PUBKEY>&sid=<SHORTID>#Label
```

Parameter semantics:
| Parameter | Maps to config field | Notes |
| ------------ | ------------------------------------------------- | --------------------------------------- |
| `encryption` | `users[].encryption` | Always `none` for VLESS |
| `type` | `streamSettings.network` | `xhttp` for this transport |
| `path` | `xhttpSettings.path` | URL-encode if contains special chars |
| `security` | `streamSettings.security` | `reality` or `tls` |
| `sni` | `realitySettings.serverName` | Must match `serverNames` on server |
| `fp` | `realitySettings.fingerprint` | `chrome`, `firefox`, `safari`, `ios` |
| `pbk` | `realitySettings.publicKey` | Base64url-encoded x25519 public key |
| `sid` | `realitySettings.shortId` | Hex string, must be in server `shortIds`|

---

## Why Vision (flow) Is Omitted

1. **Architectural incompatibility**: Vision (`xtls-rprx-vision`) operates by manipulating raw TLS record boundaries. XHTTP wraps VLESS frames inside HTTP bodies — there are no TLS records for Vision to manipulate.
2. **Chain breakage**: In a proxied outbound chain (bridge using a VLESS outbound to egress), Vision on the outbound triggers `tls: bad record MAC` errors. Tracked in [#2664](https://github.com/XTLS/Xray-core/issues/2664).
3. **Not needed**: XHTTP's short HTTP request/response cycles already break the traffic pattern that Vision was designed to obscure. Vision was a padding mechanism for TCP+TLS streams; XHTTP eliminates the persistent stream entirely.

---

## Key Generation

Each hop requires an independent set of credentials. Never reuse keys across servers.

```bash
# x25519 keypair for Reality
xray x25519
# Output:
#   Private key: <base64>
#   Public key:  <base64>

# UUID for VLESS user authentication
cat /proc/sys/kernel/random/uuid
# or: uuidgen (macOS/Linux)
# or: xray uuid

# ShortId (8 bytes = 16 hex chars)
openssl rand -hex 8
# Can also use shorter values (4, 6 bytes) — must match exactly client/server

# XHTTP path (unpredictable, not guessable)
openssl rand -hex 8 | sed 's/^/\//'
# Result: /a1b2c3d4e5f67890
```

### SNI Domain Selection: Bridge (Domestic IP)

The SNI domain must be hosted on infrastructure that local ISPs would expect to see traffic to from a domestic IP. Criteria:

- TLS 1.3 support (required — Reality requires TLS 1.3)
- HTTP/2 support (strongly preferred — matches `chrome` fingerprint ALPN)
- Genuine domestic domain on domestic CDN or hosting
- No redirect-only (must serve actual TLS content, not just redirect to www)
- High traffic volume (reduces conspicuousness of your traffic pattern)

Test from the bridge server (replace with actual popular domestic sites in your region):

```bash
for d in popular-domestic-site.example another-domestic-site.example; do
  proto=$(curl -sI --max-time 5 --http2 -o /dev/null -w "%{http_version}" "https://$d" 2>/dev/null)
  code=$(curl -sI --max-time 5 -o /dev/null -w "%{http_code}" "https://$d" 2>/dev/null)
  tls13=$(openssl s_client -connect "$d:443" -tls1_3 2>&1 | grep -c "TLSv1.3")
  echo "$d  HTTP/$proto  HTTP_CODE=$code  TLS1.3=$tls13"
done
```

Select a domain with `HTTP/2` and `CODE=200` or `CODE=301` that is plausible for traffic from your bridge server's IP/ASN.

### SNI Domain Selection: Egress (Self-Steal)

For the egress server, you control the SNI domain. The self-steal pattern:

1. DNS A record: `vpn.example.com → <egress-IP>` (direct, no CDN proxy)
2. nginx on `127.0.0.1:9443` serving a valid Let's Encrypt certificate for `vpn.example.com`
3. Reality `dest: "127.0.0.1:9443"` — non-Xray connections are forwarded to nginx, which serves a real HTTPS response

From a DPI perspective: SNI `vpn.example.com` resolves to the server's own IP, TLS handshake completes with a valid certificate, and the server responds with real HTTP content. This is indistinguishable from a legitimate web server.
