# Troubleshooting

## Проверка серверов

### Bridge (РФ)

```bash
# Xray запущен?
systemctl status xray   # или: docker ps --filter name=xray-bridge

# Порт 443 слушает?
ss -tlnp sport = :443

# Логи (последние 20 строк)
journalctl -u xray -n 20  # или: docker logs xray-bridge --tail 20

# Есть ли подключения?
journalctl -u xray | grep "accepted" | tail -5
```

### Egress (зарубежный)

```bash
# Оба порта слушают?
ss -tlnp sport = :443
ss -tlnp sport = :8443

# nginx на 9443?
ss -tlnp sport = :9443

# Логи
journalctl -u xray -n 20

# Self-steal работает?
curl -sI https://vpn.example.com
```

### Связь bridge → egress

```bash
# С bridge-сервера:
nc -zv -w5 <EGRESS-IP> 8443

# В логах bridge ищем ошибки outbound:
journalctl -u xray | grep "foreign-egress" | tail -10
```

## Частые проблемы

### "Connecting..." в клиенте — не подключается

**Причина 1**: Неправильные ключи в ссылке

```bash
# Проверьте что publicKey в vless:// совпадает с тем что на сервере
# На bridge-сервере:
cat /usr/local/etc/xray/config.json | python3 -c "
import json,sys
c=json.load(sys.stdin)
print('Public key нужен от этого private:')
print(c['inbounds'][0]['streamSettings']['realitySettings']['privateKey'])
"
# Пересгенерируйте URL с правильным publicKey
```

**Причина 2**: SNI домен недоступен с сервера

```bash
# С bridge-сервера:
curl -sI --max-time 5 https://<SNI-DOMAIN>
# Должен ответить (любой код)
```

**Причина 3**: Порт закрыт firewall

```bash
ufw status
# Должен быть: 443/tcp ALLOW
```

### Подключается, но сайты не открываются

**Причина 1**: Bridge не может достучаться до egress

```bash
# С bridge-сервера:
nc -zv -w5 <EGRESS-IP> 8443
# Если timeout — проверьте UFW на egress (порт 8443 должен быть открыт)
```

**Причина 2**: Неправильные ключи bridge→egress

```bash
# Проверьте что в bridge outbound:
# - publicKey = egress public key
# - shortId = egress shortId
# - path = egress path
# - id (UUID) = bridge UUID из egress inbound clients
```

**Причина 3**: Geodata не скачана

```bash
ls -la /usr/local/share/xray/geoip.dat
ls -la /usr/local/share/xray/geosite.dat
# Если нет — скачать (см. bridge-setup.md)
```

### Telegram не работает, остальное работает

Обычно DNS-проблема. Проверьте что routing на bridge отправляет трафик Telegram через egress (не direct).

### Медленно работает

- Нормально: double-hop добавляет 20-50ms
- Если > 200ms: проверьте RTT между bridge и egress: `ping <EGRESS-IP>` с bridge
- Если egress в далёкой стране (США) — latency будет выше. Европа оптимальна для РФ.

## Полезные команды

```bash
# Сгенерировать новую x25519 пару
xray x25519

# Проверить Reality target (SNI домен)
xray tls ping <domain>

# Проверить что Xray видит конфиг
xray run -test -config /usr/local/etc/xray/config.json

# Посмотреть трафик пользователей (если включена статистика)
xray api statsquery -s 127.0.0.1:8080 -pattern "user>>>"
```
