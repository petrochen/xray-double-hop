# Настройка Foreign Egress

## Требования

- VPS за рубежом (Европа, США — любой провайдер)
- Ubuntu 22.04+ / Debian 12+
- Порты 443, 8443 свободны
- Домен с DNS A-записью → IP сервера (без CDN proxy)
- SSH root-доступ

## Шаг 1: Установка

```bash
# Обновление системы
apt update && apt upgrade -y
apt install -y nginx certbot python3-certbot-nginx ufw fail2ban curl

# Xray
bash <(curl -Ls https://raw.githubusercontent.com/XTLS/Xray-install/main/install-release.sh)
```

## Шаг 2: DNS и сертификат

### DNS

Добавьте A-запись: `vpn.example.com → <IP-ЭТОГО-СЕРВЕРА>`

Без CDN proxy (Cloudflare — серое облако, DNS only).

Проверка:

```bash
dig +short vpn.example.com A
# Должен вернуть IP этого сервера
```

### Let's Encrypt сертификат

```bash
# nginx временный конфиг
cat > /etc/nginx/sites-enabled/vpn << 'EOF'
server {
    listen 80;
    server_name vpn.example.com;
    root /var/www/html;
}
EOF
systemctl restart nginx

# Получить сертификат
certbot --nginx -d vpn.example.com --non-interactive --agree-tos --email your@email.com
```

### nginx на порт 9443 (для self-steal)

```bash
cat > /etc/nginx/sites-enabled/vpn << 'EOF'
server {
    listen 9443 ssl;
    server_name vpn.example.com;
    ssl_certificate /etc/letsencrypt/live/vpn.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/vpn.example.com/privkey.pem;
    root /var/www/html;
    index index.html;
}
server {
    listen 80;
    server_name vpn.example.com;
    return 301 https://$host$request_uri;
}
EOF

# Простая страница
echo '<html><body><h1>Welcome</h1></body></html>' > /var/www/html/index.html

systemctl restart nginx
```

## Шаг 3: Сгенерировать ключи

Нужны ДВА набора:

### Набор 1: для прямых клиентов (порт 443)

```bash
xray x25519       # → DIRECT-PRIVATE-KEY, DIRECT-PUBLIC-KEY
openssl rand -hex 8  # → DIRECT-SHORT-ID
openssl rand -hex 6  # → DIRECT-PATH
```

### Набор 2: для bridge-подключения (порт 8443)

```bash
xray x25519       # → EGRESS-PRIVATE-KEY, EGRESS-PUBLIC-KEY
openssl rand -hex 8  # → EGRESS-SHORT-ID
openssl rand -hex 6  # → EGRESS-PATH
cat /proc/sys/kernel/random/uuid  # → BRIDGE-UUID
```

**EGRESS-PUBLIC-KEY, EGRESS-SHORT-ID, EGRESS-PATH, BRIDGE-UUID** — передать администратору bridge-сервера.

## Шаг 4: Конфиг Xray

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
          { "id": "<UUID-USER-1>", "email": "user1@vpn" },
          { "id": "<UUID-USER-2>", "email": "user2@vpn" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "reality",
        "xhttpSettings": { "path": "/<DIRECT-PATH>" },
        "realitySettings": {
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
        "xhttpSettings": { "path": "/<EGRESS-PATH>" },
        "realitySettings": {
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

## Шаг 5: Firewall и запуск

```bash
ufw allow 22/tcp comment 'SSH'
ufw allow 80/tcp comment 'HTTP-certbot'
ufw allow 443/tcp comment 'Xray-direct'
ufw allow 8443/tcp comment 'Xray-bridge'
ufw enable

systemctl restart xray
systemctl enable xray
```

## Шаг 6: Проверка

```bash
# Порты слушают?
ss -tlnp sport = :443
ss -tlnp sport = :8443

# Self-steal работает?
curl -sI https://vpn.example.com
# Должен вернуть HTTP 200 с вашим сертификатом

# Логи
journalctl -u xray --no-pager -n 20
```

## Что передать администратору bridge

| Переменная        | Описание                       |
| ----------------- | ------------------------------ |
| IP egress-сервера | Адрес для outbound bridge      |
| 8443              | Порт для bridge-подключения    |
| EGRESS-PUBLIC-KEY | Публичный ключ Reality         |
| EGRESS-SHORT-ID   | ShortId                        |
| EGRESS-PATH       | XHTTP path                     |
| BRIDGE-UUID       | UUID для аутентификации bridge |
| vpn.example.com   | SNI домен                      |
