# Транспорт: XHTTP + Reality

## Почему XHTTP

| Транспорт    | Статус             | Проблема                                                      |
| ------------ | ------------------ | ------------------------------------------------------------- |
| TCP + Vision | Устарел для РФ     | Статичный padding fingerprint'ится ТСПУ (#5332)               |
| WebSocket    | Рабочий, но слабый | Легко детектируется по WS handshake                           |
| gRPC         | Рабочий            | Менее стабилен, connection cancellation                       |
| **XHTTP**    | **Рекомендуемый**  | HTTP request/response паттерны, не отличить от обычного HTTPS |

XHTTP — текущее направление развития Xray ([Discussion #4113](https://github.com/XTLS/Xray-core/discussions/4113)).

## Конфигурация

### Серверный inbound

```json
{
  "streamSettings": {
    "network": "xhttp",
    "security": "reality",
    "xhttpSettings": {
      "path": "/random-path-here"
    },
    "realitySettings": {
      "dest": "<sni-domain>:443",
      "serverNames": ["<sni-domain>"],
      "privateKey": "<x25519-private>",
      "shortIds": ["<16-hex-chars>"]
    }
  }
}
```

### Клиентский outbound

```json
{
  "streamSettings": {
    "network": "xhttp",
    "security": "reality",
    "xhttpSettings": {
      "path": "/random-path-here"
    },
    "realitySettings": {
      "fingerprint": "chrome",
      "serverName": "<sni-domain>",
      "publicKey": "<x25519-public>",
      "shortId": "<16-hex-chars>"
    }
  }
}
```

### vless:// URL формат

```
vless://<UUID>@<HOST>:<PORT>?encryption=none&type=xhttp&path=<PATH>&security=reality&sni=<SNI>&fp=chrome&pbk=<PUBKEY>&sid=<SHORTID>#Name
```

## Режимы XHTTP

| Режим      | Когда использовать                                            |
| ---------- | ------------------------------------------------------------- |
| stream-one | По умолчанию для Reality. Прямое подключение. Лучшая скорость |
| packet-up  | Для CDN/middlebox. Максимальная совместимость                 |
| stream-up  | Компромисс скорость/совместимость                             |
| auto       | Автовыбор (Reality → stream-one, TLS → packet-up)             |

Для double-hop (прямое Reality-подключение на обоих хопах): используем **auto** (= stream-one).

## Почему нет Vision (flow)

1. **Архитектурно несовместим**: Vision манипулирует TLS-записями, XHTTP работает поверх HTTP — разные уровни
2. **Ломается в bridge**: Issue [#2664](https://github.com/XTLS/Xray-core/issues/2664) — `tls: bad record MAC` при Vision на outbound в chain-сценарии
3. **Не нужен**: XHTTP сам по себе устойчив к анализу трафика

## Reality: выбор SNI домена

### Для RU bridge (SNI = российский домен)

Критерии:

- TLS 1.3 + H2
- Популярный российский сайт (естественно для Yandex Cloud IP)
- Не redirect-only
- Желательно с OCSP stapling

Проверенные кандидаты: `www.sberbank.ru`, `www.gosuslugi.ru`, `www.wildberries.ru`, `www.ozon.ru`

Тест:

```bash
for d in www.sberbank.ru www.gosuslugi.ru www.wildberries.ru; do
  h2=$(curl -sI --max-time 5 --http2 -o /dev/null -w "%{http_version}" "https://$d")
  echo "$d H2=$h2"
done
```

### Для Foreign egress (SNI = свой домен, self-steal)

1. Купить домен (или использовать существующий)
2. DNS A-запись: `vpn.example.com → <egress-IP>` (без Cloudflare proxy)
3. nginx на egress-сервере с Let's Encrypt сертификатом
4. Reality dest → `127.0.0.1:<nginx-port>`

DPI проверяет: SNI = vpn.example.com → резолвит в тот же IP → легитимно.

## Генерация ключей

```bash
# x25519 пара (для Reality)
xray x25519
# Вывод: Private key: ... Public key: ...

# UUID (для VLESS)
cat /proc/sys/kernel/random/uuid
# или: uuidgen

# ShortId (для Reality)
openssl rand -hex 8

# Path (для XHTTP)
openssl rand -hex 6
```

Каждый hop — отдельный набор ключей. Никогда не используйте одни ключи на двух серверах.
