# Client Applications

## Recommended Clients by Platform

| Platform | Application  | Core Engine | XHTTP Support | Source                                                                                                                    |
| -------- | ------------ | ----------- | ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Android  | **v2rayNG**  | Xray-core   | Full          | [GitHub](https://github.com/2dust/v2rayNG) / [Play Store](https://play.google.com/store/apps/details?id=com.v2ray.client) |
| Android  | Happ         | sing-box    | Full          | [GitHub](https://github.com/Happ-proxy/happ-android)                                                                      |
| iOS      | **Happ**     | sing-box    | Full          | [App Store](https://apps.apple.com/app/happ-proxy-utility/id6504287215)                                                   |
| iOS      | INCY         | sing-box    | Full          | [App Store](https://apps.apple.com/app/id6756943388)                                                                      |
| iOS      | Streisand    | sing-box    | Full          | App Store (~$3)                                                                                                           |
| macOS    | sing-box CLI | sing-box    | Full          | [GitHub](https://github.com/SagerNet/sing-box) / `brew install sing-box`                                                  |
| Linux    | xray CLI     | Xray-core   | Full          | [GitHub](https://github.com/XTLS/Xray-core)                                                                               |

---

## vless:// URL Parameter Semantics

The `vless://` URI scheme encodes all connection parameters in a single string suitable for QR codes and clipboard import. Every parameter maps directly to a field in the client's JSON config.

```
vless://<UUID>@<HOST>:<PORT>?<params>#<label>
```

Full example:

```
vless://7dd93a3e-27dc-440b-9a4c-1fc84809b54f@<BRIDGE-IP>:443?encryption=none&type=xhttp&path=%2Fabc123def456&security=reality&sni=popular-domestic-site.example&fp=chrome&pbk=NHhWqoS6jFn2rBp1cXeKmA4tTzYuVwOsIdJgPqRbCE0&sid=1844c8b2c38418c9&mode=auto#Bridge
```

### Parameter Reference

| Parameter    | JSON config field                                     | Valid values / notes                                                                                                                 |
| ------------ | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `encryption` | `outbound.settings.vnext[].users[].encryption`        | Always `none` for VLESS. VLESS authentication is via UUID, not stream encryption.                                                    |
| `type`       | `outbound.streamSettings.network`                     | `xhttp` — selects XHTTP transport. Other values: `tcp`, `ws`, `grpc`, `httpupgrade`.                                                 |
| `path`       | `outbound.streamSettings.xhttpSettings.path`          | URL-encoded path. `%2F` = `/`. Must match server `xhttpSettings.path` exactly.                                                       |
| `security`   | `outbound.streamSettings.security`                    | `reality` for this setup. Alternatives: `tls` (standard TLS), `none` (plaintext, never use in prod).                                 |
| `sni`        | `outbound.streamSettings.realitySettings.serverName`  | The domain sent in TLS ClientHello. Must be in server's `realitySettings.serverNames` list.                                          |
| `fp`         | `outbound.streamSettings.realitySettings.fingerprint` | TLS client fingerprint via uTLS. `chrome` mimics current Chrome. Options: `chrome`, `firefox`, `safari`, `ios`, `edge`, `360`, `qq`. |
| `pbk`        | `outbound.streamSettings.realitySettings.publicKey`   | Base64url-encoded x25519 public key from server. Derived from server's `privateKey` via `xray x25519 -i <privkey>`.                  |
| `sid`        | `outbound.streamSettings.realitySettings.shortId`     | Hex string (4–16 chars). Must exactly match one entry in server's `realitySettings.shortIds`.                                        |
| `mode`       | `outbound.streamSettings.xhttpSettings.mode`          | `auto`, `stream-one`, `packet-up`, `stream-up`. See transport.md for internals.                                                      |

### Encoding Notes

- The `path` parameter must be percent-encoded: `/abc123` → `%2Fabc123`. Most clients handle this automatically on import, but manually constructed URLs must encode the leading `/`.
- The `#label` fragment is display-only and not transmitted to the server.
- `pbk` uses standard base64url (no padding) — not standard base64. Xray-core and sing-box both accept either variant on import.

---

## Xray-core vs sing-box: XHTTP Handling Differences

Both engines implement XHTTP, but with differences that matter for debugging:

### Xray-core (v2rayNG on Android, xray CLI)

- XHTTP is the **native** transport — designed and first implemented in Xray-core.
- `mode: "auto"` resolution: checks `security` field. If `reality` → `stream-one`. If `tls` → `packet-up`.
- `stream-one` uses a single long HTTP/1.1 POST with chunked transfer encoding for upload; response body is streamed back without Content-Length.
- Supports all XHTTP modes as of Xray-core 1.8.x+.
- `vless://` import maps parameters 1:1 to JSON config fields — no translation layer.

### sing-box (Happ, INCY, Streisand, macOS CLI)

- XHTTP support added in sing-box 1.9.0 ([sing-box#1579](https://github.com/SagerNet/sing-box/issues/1579)). Verify client version before deploying.
- sing-box calls the transport `"xhttp"` in outbound config under `transport`, not inside `stream_settings` like Xray-core.
- `vless://` import: sing-box clients translate the URL into sing-box JSON format internally. The `type=xhttp` parameter maps to `transport.type = "xhttp"`. The `fp=` parameter maps to `tls.utls.fingerprint`.
- sing-box `mode` field is in `transport` block: `"transport": { "type": "xhttp", "path": "...", "method": "POST" }`. The `mode` parameter from `vless://` URL may be silently ignored by older sing-box builds — verify behavior against the specific client version.
- Reality in sing-box is under `tls.reality` rather than `stream_settings.reality_settings`. Structure differs but semantics are identical.

### Equivalent configs side by side

**Xray-core JSON (outbound fragment)**:

```json
{
  "streamSettings": {
    "network": "xhttp",
    "security": "reality",
    "xhttpSettings": { "path": "/abc123", "mode": "auto" },
    "realitySettings": {
      "fingerprint": "chrome",
      "serverName": "popular-domestic-site.example",
      "publicKey": "<pbk>",
      "shortId": "<sid>"
    }
  }
}
```

**sing-box JSON (outbound fragment)**:

```json
{
  "tls": {
    "enabled": true,
    "server_name": "popular-domestic-site.example",
    "utls": { "enabled": true, "fingerprint": "chrome" },
    "reality": {
      "enabled": true,
      "public_key": "<pbk>",
      "short_id": "<sid>"
    }
  },
  "transport": {
    "type": "xhttp",
    "path": "/abc123"
  }
}
```

---

## Config Import Internals

### v2rayNG (Xray-core, Android)

Import flow: `vless://` URL → `V2RayConfig.kt` parser → constructs `OutboundObject` JSON → written to app's internal config store → Xray-core binary loaded with assembled config.

The parser splits on `?`, URL-decodes each parameter, and maps to Xray JSON fields by name. The `#label` is stored as the profile name. If a parameter is unrecognized, it is silently ignored (no error on import).

Debugging a bad import: long-press the profile → Share → copies the `vless://` URL back. Compare original vs re-exported URL to confirm all parameters survived the import round-trip.

### sing-box clients (Happ, INCY, Streisand)

Import flow: `vless://` URL → sing-box SDK `ParseURI()` → `Options` struct → JSON serialized to config file → sing-box process launched.

sing-box's `ParseURI` is in [`common/link/vless.go`](https://github.com/SagerNet/sing-box/blob/main/common/link/vless.go). It maps `type=xhttp` to `transport.type = "xhttp"`, `security=reality` to `tls.reality.enabled = true`, `pbk=` to `tls.reality.public_key`, `sid=` to `tls.reality.short_id`, `fp=` to `tls.utls.fingerprint`, `sni=` to `tls.server_name`.

If the client is using an older sing-box version that predates XHTTP support, the `type=xhttp` will parse but the transport block may be constructed incorrectly. The connection will either fail immediately or fall back to a raw TCP connection (which will fail Reality handshake). Check sing-box version: Settings → About in most clients.

---

## Diagnostics

### Connection stuck at "Connecting..."

1. Confirm the bridge IP and port 443 are reachable: `nc -zv -w5 <bridge-ip> 443` from any external host.
2. Verify `pbk` matches the server's actual public key: `xray x25519 -i <server-private-key>` should output the public key you have in the URL.
3. Verify `sid` is listed in server's `realitySettings.shortIds` — a shortId mismatch causes Reality to silently forward the connection to `dest` instead of accepting it as a VLESS client, resulting in an HTTP 200 (nginx page) instead of a VLESS handshake.
4. Check `sni` matches `serverNames` on the server config — mismatch causes silent rejection.

### Connected but no traffic flows

1. Bridge cannot reach egress: from the bridge server, `nc -zv -w5 <egress-ip> 8443`.
2. Mismatched bridge→egress credentials: verify `publicKey`, `shortId`, `path`, and `UUID` in bridge outbound exactly match egress `bridge-in` inbound.
3. Geodata routing misconfiguration: if bridge routes all traffic `direct` due to missing geoip.dat, traffic never reaches egress.

### Slow throughput (sustained, not just initial)

Double-hop adds one additional TLS handshake and one additional RTT per new connection. For persistent connections (HTTP/2, XHTTP `stream-one`), the steady-state overhead is just the RTT penalty of the second hop. If sustained throughput is poor:

- Measure RTT between bridge and egress: `ping <egress-ip>` from bridge. Europe pairs should be 30–80ms. Cross-continental (RU→US) adds 100–150ms.
- XHTTP `stream-one` uses a single TCP stream per VLESS session — throughput is bounded by the congestion window of the slowest segment.
