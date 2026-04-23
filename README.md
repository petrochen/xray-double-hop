# Xray Double-Hop VPN

Обход блокировок в России через двойной прокси: RU bridge → Foreign egress.

## Почему double-hop

Российский ТСПУ блокирует зарубежные VPS по IP/ASN. Прямое подключение `клиент → зарубежный сервер` не работает. Решение: трафик идёт через промежуточный сервер в России.

```
Клиент (Россия)
    │
    │ VLESS + XHTTP + Reality
    │ SNI: российский домен
    ▼
RU Bridge (Yandex Cloud / Selectel / VDS.ru)
    │ ISP видит: домашний HTTPS трафик
    │ Routing: ru → direct, остальное → egress
    │
    │ VLESS + XHTTP + Reality
    │ SNI: домен на IP egress-сервера
    ▼
Foreign Egress (Европа / США)
    │
    │ freedom
    ▼
Интернет
```

## Что нужно

- **2 сервера**: один в России (Yandex Cloud ~300₽/мес), один за рубежом (€3-5/мес)
- **1 домен**: для self-steal Reality на egress-сервере (можно бесплатный на Cloudflare)
- **30 минут** на настройку

## Быстрый старт

### 1. Подготовить egress-сервер (зарубежный)

```bash
ssh root@<EGRESS-IP>
# Установить Xray
bash <(curl -Ls https://raw.githubusercontent.com/XTLS/Xray-install/main/install-release.sh)
```

### 2. Подготовить bridge-сервер (РФ)

```bash
ssh root@<BRIDGE-IP>
bash <(curl -Ls https://raw.githubusercontent.com/XTLS/Xray-install/main/install-release.sh)
```

### 3. Запустить скрипт настройки

```bash
git clone https://github.com/petrochen/xray-double-hop.git
cd xray-double-hop
./setup.sh
```

Скрипт спросит IP серверов, сгенерирует ключи, настроит оба сервера и выдаст vless:// ссылку.

## Подробная документация

- [Архитектура](docs/architecture.md) — топология, принципы, почему именно так
- [Транспорт](docs/transport.md) — XHTTP+Reality, почему не TCP/WS/gRPC
- [Bridge сервер](docs/bridge-setup.md) — пошаговая настройка RU-сервера
- [Egress сервер](docs/egress-setup.md) — пошаговая настройка зарубежного сервера
- [Клиенты](docs/clients.md) — рекомендуемые приложения (v2rayNG, Happ, INCY)
- [Anti-censorship](docs/anti-censorship.md) — модель угроз ТСПУ и контрмеры
- [Troubleshooting](docs/troubleshooting.md) — диагностика проблем

## Ключевые принципы

1. **XHTTP + Reality** — текущий baseline транспорта Xray ([Discussion #4113](https://github.com/XTLS/Xray-core/discussions/4113))
2. **Тонкий клиент, толстый bridge** — routing на bridge, клиент минимальный
3. **Нет Vision flow** — не нужен с XHTTP, ломается в bridge-сценариях ([Issue #2664](https://github.com/XTLS/Xray-core/issues/2664))
4. **Self-steal SNI** — домен резолвится в IP egress-сервера, Reality ворует свой же сертификат
5. **Раздельные ключи** — каждый hop имеет свою пару x25519

## Источники

- [XTLS/Xray-core](https://github.com/XTLS/Xray-core) — ядро
- [XTLS/Xray-examples](https://github.com/XTLS/Xray-examples) — официальные примеры
- [Discussion #4113](https://github.com/XTLS/Xray-core/discussions/4113) — XHTTP документация
- [Issue #4846](https://github.com/XTLS/Xray-core/issues/4846) — downstream freeze на зарубежных IP
- [Issue #5332](https://github.com/XTLS/Xray-core/issues/5332) — TCP+Reality блокируется, chain работает

## Лицензия

MIT
