# Troubleshooting

Structured as: symptom → diagnosis → fix. Assumes familiarity with systemd, ss, nc, and basic Xray config structure.

---

## Symptom: Client stuck at "Connecting..." — never establishes

### Diagnosis 1: Port unreachable

```bash
# From any external host (not the server itself):
nc -zv -w5 <bridge-ip> 443
# Expected: Connection to <bridge-ip> 443 port [tcp/*] succeeded!
# Failure: nc: connect to <bridge-ip> port 443 (tcp) failed: Connection refused
#          nc: connect to <bridge-ip> port 443 (tcp) failed: Operation timed out
```

**Fix — Connection refused**: Xray is not running or not listening on 443.

```bash
systemctl status xray
# If inactive: systemctl start xray
# Check what's on port 443:
ss -tlnp 'sport = :443'
# If another process owns it: kill or reconfigure that process first
```

**Fix — Operation timed out**: Firewall blocking the port.

```bash
ufw status | grep 443
# If not listed: ufw allow 443/tcp
# Verify iptables directly:
iptables -nL INPUT | grep 443
```

### Diagnosis 2: Xray running but Reality handshake rejected

Log pattern to grep for on the bridge:

```bash
journalctl -u xray -f | grep -E "rejected|shortId|handshake|reality"
# Rejection log line (Xray-core): "connection rejected" or silent forward to dest
```

Reality rejects silently — a shortId mismatch or unknown serverName causes Xray to forward the connection to `dest` (nginx) instead of accepting it as VLESS. The client receives an HTTP 200 response from nginx instead of a VLESS handshake, which manifests as a connect timeout from the client's perspective (VLESS handshake never completes).

**Check shortId match**:

```bash
# Extract shortIds from server config:
python3 -c "
import json
c = json.load(open('/usr/local/etc/xray/config.json'))
for ib in c['inbounds']:
    rs = ib.get('streamSettings', {}).get('realitySettings', {})
    if rs:
        print(f\"tag={ib.get('tag')} shortIds={rs.get('shortIds')}\")"
# Compare against the sid= parameter in your vless:// URL
```

**Check publicKey derivation**:

```bash
# Derive public key from the server's private key:
xray x25519 -i <private-key-from-config>
# Output: Public key: <base64>
# This must match pbk= in the vless:// URL exactly
```

**Check serverName match**:

```bash
python3 -c "
import json
c = json.load(open('/usr/local/etc/xray/config.json'))
for ib in c['inbounds']:
    rs = ib.get('streamSettings', {}).get('realitySettings', {})
    if rs:
        print(f\"tag={ib.get('tag')} serverNames={rs.get('serverNames')}\")"
# sni= in vless:// URL must be in this list
```

### Diagnosis 3: SNI domain unreachable from server

Reality requires the `dest` domain to be reachable from the server for the TLS fallback to work. If the domain is down or unreachable, Reality may fail to complete handshakes.

```bash
# From the bridge server:
curl -sI --max-time 5 https://<sni-domain>
# Any HTTP response code is acceptable; a timeout is not
openssl s_client -connect <sni-domain>:443 -tls1_3 2>&1 | grep -E "Protocol|Verify"
# Expected: Protocol: TLSv1.3, Verify return code: 0 (ok)
```

**Fix**: Choose a different SNI domain (see transport.md for selection criteria). Update `realitySettings.dest`, `realitySettings.serverNames`, and the `sni=` parameter in all client URLs.

---

## Symptom: Connects, but no traffic flows (sites don't load)

### Diagnosis 1: Bridge cannot reach egress

```bash
# From the bridge server:
nc -zv -w5 <egress-ip> 8443
# Expected: succeeded
```

If this fails: egress firewall is blocking port 8443, or the egress server is down.

```bash
# On egress server:
ss -tlnp 'sport = :8443'
ufw status | grep 8443
journalctl -u xray -n 20 --no-pager
```

Log pattern on the bridge indicating outbound failure:

```bash
journalctl -u xray | grep -E "foreign-egress|dial|refused|timeout" | tail -20
# Xray-core error: "failed to dial to ..."
# Or: "connection refused" in outbound dial
```

### Diagnosis 2: Bridge→Egress credential mismatch

The bridge's `outbounds[foreign-egress]` must exactly match the egress `bridge-in` inbound. Mismatches cause Reality to forward to nginx (same silent failure as client shortId mismatch — the bridge receives an HTTP 200 from nginx instead of a VLESS handshake).

```bash
# On bridge: dump the egress outbound config
python3 -c "
import json
c = json.load(open('/usr/local/etc/xray/config.json'))
for ob in c['outbounds']:
    if ob.get('tag') == 'foreign-egress':
        ss = ob.get('streamSettings', {})
        rs = ss.get('realitySettings', {})
        xs = ss.get('xhttpSettings', {})
        vnext = ob['settings']['vnext'][0]
        print(f\"address={vnext['address']} port={vnext['port']}\")
        print(f\"uuid={vnext['users'][0]['id']}\")
        print(f\"publicKey={rs.get('publicKey')}\")
        print(f\"shortId={rs.get('shortId')}\")
        print(f\"path={xs.get('path')}\")"

# On egress: dump the bridge-in inbound
python3 -c "
import json
c = json.load(open('/usr/local/etc/xray/config.json'))
for ib in c['inbounds']:
    if ib.get('tag') == 'bridge-in':
        rs = ib['streamSettings']['realitySettings']
        xs = ib['streamSettings']['xhttpSettings']
        print(f\"shortIds={rs.get('shortIds')}\")
        print(f\"path={xs.get('path')}\")
        uuids=[u['id'] for u in ib['settings']['clients']]
        print(f\"uuids={uuids}\")"
```

Cross-check: bridge `publicKey` == `xray x25519 -i <egress-bridge-in-privateKey>`. Bridge `shortId` must be in egress `shortIds` list. Bridge `path` must equal egress path. Bridge `UUID` must be in egress clients list.

### Diagnosis 3: Geodata missing or stale

If `/usr/local/share/xray/geoip.dat` or `geosite.dat` is missing, routing rules referencing `geoip:ru` or `geosite:category-ru` fail silently. Depending on rule order, this may cause all traffic to be routed `direct` (never reaching egress) or sent to `block`.

```bash
ls -lh /usr/local/share/xray/geoip.dat /usr/local/share/xray/geosite.dat
# If missing or >30 days old, refresh:
curl -sL -o /usr/local/share/xray/geoip.dat \
  https://github.com/v2fly/geoip/releases/latest/download/geoip.dat
curl -sL -o /usr/local/share/xray/geosite.dat \
  https://github.com/v2fly/domain-list-community/releases/latest/download/dlc.dat
systemctl restart xray
```

### Diagnosis 4: Egress self-steal broken

If nginx on the egress is down or misconfigured, Reality on egress cannot complete TLS handshakes (it cannot serve the `dest` certificate to probes, and internally the TLS setup may fail).

```bash
# On egress:
curl -sI https://vpn.example.com:9443
# Expected: HTTP/2 200

# If nginx is down:
systemctl status nginx
journalctl -u nginx -n 20 --no-pager

# If certificate expired:
openssl s_client -connect vpn.example.com:9443 2>&1 | grep -E "notAfter|Verify"
# notAfter date must be in the future
# If expired: certbot renew --force-renewal && systemctl reload nginx
```

---

## Symptom: Telegram blocked, other traffic works

Telegram's IP ranges are blocked at the ISP level in some censored regions. If bridge routing sends Telegram traffic `direct` (e.g., because a routing rule matches Telegram's IP as `geoip:ru` — which it isn't, but geosite misclassification is possible), Telegram connections fail.

Verify Telegram is going through egress:

```bash
# Enable access log temporarily (set loglevel to "info"):
# In config: "log": { "loglevel": "info" }
systemctl restart xray
journalctl -u xray -f | grep -i telegram
# Look for: outbound=foreign-egress for Telegram IPs (91.108.x.x, 149.154.x.x)
# If outbound=direct: add explicit rule for Telegram IPs
```

Add explicit Telegram routing rule to bridge config (insert before the catch-all):

```json
{
  "type": "field",
  "ip": [
    "91.108.4.0/22",
    "91.108.8.0/22",
    "91.108.56.0/22",
    "149.154.160.0/20"
  ],
  "outboundTag": "foreign-egress"
}
```

---

## Symptom: High latency (>300ms sustained)

Expected overhead from double-hop: 20–80ms additional RTT depending on bridge→egress geography. Values above 200ms sustained indicate a problem beyond normal hop overhead.

```bash
# Measure each segment:
# Client → Bridge RTT (from client device):
ping <bridge-ip>   # or: hping3 -S -p 443 <bridge-ip>

# Bridge → Egress RTT (from bridge server):
ping <egress-ip>

# Egress → Internet RTT (from egress server):
ping 1.1.1.1
```

If bridge→egress RTT is high (>150ms): the egress is geographically far. Choose an egress geographically close to your bridge. Cross-continental pairings add 100–150ms.

If bridge→egress RTT is normal but throughput is poor: check TCP congestion window. XHTTP `stream-one` uses a single TCP stream — throughput is bounded by `min(cwnd_bridge_client, cwnd_bridge_egress)`. A path with packet loss causes exponential cwnd backoff.

```bash
# Check for packet loss on bridge→egress path:
mtr --report --report-cycles 20 <egress-ip>
```

---

## Runtime Inspection with Xray API

Enable the API endpoint in config (add to root level):

```json
"api": {
  "tag": "api",
  "services": ["HandlerService", "StatsService", "LoggerService"]
},
"stats": {},
"policy": {
  "levels": { "0": { "statsUserUplink": true, "statsUserDownlink": true } },
  "system": { "statsInboundUplink": true, "statsInboundDownlink": true }
}
```

Add inbound for API:

```json
{
  "listen": "127.0.0.1",
  "port": 8080,
  "protocol": "dokodemo-door",
  "settings": { "address": "127.0.0.1" },
  "tag": "api"
}
```

Add routing rule (insert first):

```json
{ "type": "field", "inboundTag": ["api"], "outboundTag": "api" }
```

Then query at runtime without restarting:

```bash
# Per-user traffic stats
xray api statsquery --server=127.0.0.1:8080 -pattern "user>>>"

# Inbound stats
xray api statsquery --server=127.0.0.1:8080 -pattern "inbound>>>"

# Live log level change (no restart)
xray api log --server=127.0.0.1:8080 -level debug

# Verify a Reality x25519 target
xray tls ping <sni-domain>

# Config syntax check (offline, no service restart)
xray run -test -config /usr/local/etc/xray/config.json
```

---

## Log Patterns Reference

| Log line fragment                       | Meaning                                                    | Action                                             |
| --------------------------------------- | ---------------------------------------------------------- | -------------------------------------------------- |
| `accepted tcp:... [client-in]`          | Client connected to bridge inbound                         | Normal                                             |
| `failed to dial ... connection refused` | Egress port closed or Xray down on egress                  | Check egress Xray service                          |
| `failed to dial ... i/o timeout`        | Egress unreachable (firewall or routing)                   | Check egress UFW, nc test                          |
| `tls: bad record MAC`                   | Vision flow enabled on outbound — not supported with XHTTP | Remove `flow` field from outbound                  |
| `reality: failed to verify`             | shortId or publicKey mismatch                              | Re-check credentials                               |
| `xhttp: ... EOF`                        | Remote end closed connection prematurely                   | Check egress Xray logs for the corresponding error |
| `[Warning] ... geodata`                 | Geodata file missing or unreadable                         | Re-download geoip.dat/geosite.dat                  |
| `Configuration OK`                      | Config syntax valid                                        | —                                                  |
