# Настройка RU Bridge

## Требования

- VPS в России (Yandex Cloud, Selectel, VDS.ru)
- Ubuntu 20.04+ / Debian 11+
- Порт 443 свободен
- SSH root-доступ

## Шаг 1: Установка Xray

```bash
bash <(curl -Ls https://raw.githubusercontent.com/XTLS/Xray-install/main/install-release.sh)
```

Проверка:

```bash
xray version
```

## Шаг 2: Скачать geodata

```bash
curl -sL -o /usr/local/share/xray/geoip.dat \
  https://github.com/v2fly/geoip/releases/latest/download/geoip.dat
curl -sL -o /usr/local/share/xray/geosite.dat \
  https://github.com/v2fly/domain-list-community/releases/latest/download/dlc.dat
```

## Шаг 3: Выбрать SNI домен

Тест из РФ-сервера:

```bash
for d in www.sberbank.ru www.gosuslugi.ru www.wildberries.ru www.ozon.ru; do
  h2=$(curl -sI --max-time 5 --http2 -o /dev/null -w "%{http_version}" "https://$d")
  code=$(curl -sI --max-time 5 -o /dev/null -w "%{http_code}" "https://$d")
  echo "$d H2=$h2 CODE=$code"
done
```

Выбрать домен с H2=2 и CODE=200 или 301.

## Шаг 4: Сгенерировать ключи

```bash
# Reality ключевая пара
xray x25519
# Запишите: Private key = ..., Public key = ...

# ShortId
openssl rand -hex 8
# Запишите: например a1b2c3d4e5f67890

# XHTTP path
openssl rand -hex 6
# Запишите: например /abc123def456
```

## Шаг 5: Написать конфиг

Создайте `/usr/local/etc/xray/config.json`:

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "listen": "0.0.0.0",
      "port": 443,
      "tag": "client-in",
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "<UUID-ПОЛЬЗОВАТЕЛЯ-1>", "email": "user1@vpn" },
          { "id": "<UUID-ПОЛЬЗОВАТЕЛЯ-2>", "email": "user2@vpn" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "reality",
        "xhttpSettings": { "path": "/<ВАШ-PATH>" },
        "realitySettings": {
          "dest": "<ВЫБРАННЫЙ-SNI>:443",
          "serverNames": ["<ВЫБРАННЫЙ-SNI>"],
          "privateKey": "<ВАШ-PRIVATE-KEY>",
          "shortIds": ["<ВАШ-SHORT-ID>"]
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
            "address": "<IP-EGRESS-СЕРВЕРА>",
            "port": 8443,
            "users": [{ "id": "<BRIDGE-UUID>", "encryption": "none" }]
          }
        ]
      },
      "streamSettings": {
        "network": "xhttp",
        "security": "reality",
        "xhttpSettings": { "path": "/<EGRESS-PATH>" },
        "realitySettings": {
          "fingerprint": "chrome",
          "serverName": "<EGRESS-SNI-ДОМЕН>",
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
      { "type": "field", "ip": ["geoip:private"], "outboundTag": "direct" },
      {
        "type": "field",
        "domain": ["geosite:category-ru"],
        "outboundTag": "direct"
      },
      { "type": "field", "ip": ["geoip:ru"], "outboundTag": "direct" },
      { "type": "field", "network": "tcp,udp", "outboundTag": "foreign-egress" }
    ]
  }
}
```

## Шаг 6: Запустить

```bash
systemctl restart xray
systemctl enable xray
```

## Шаг 7: Проверить

```bash
# Xray запущен?
systemctl status xray

# Порт слушает?
ss -tlnp sport = :443

# Логи?
journalctl -u xray --no-pager -n 20
```

## Шаг 8: Firewall

```bash
ufw allow 443/tcp comment 'Xray-bridge'
ufw allow 22/tcp comment 'SSH'
ufw enable
```

## Docker-вариант

Если предпочитаете Docker:

```bash
docker run -d --name xray-bridge --restart always --network host \
  -v /etc/xray:/etc/xray:rw \
  teddysun/xray:latest
```

Конфиг в `/etc/xray/config.json` (тот же формат).
