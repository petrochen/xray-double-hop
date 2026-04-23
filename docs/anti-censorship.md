# Модель угроз и контрмеры

## Как работает ТСПУ

Российские ТСПУ (Технические Средства Противодействия Угрозам) анализируют трафик на нескольких уровнях:

| Уровень         | Метод                                             | Наша защита                                                  |
| --------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| IP/ASN          | Блокировка целых хостинг-провайдеров              | Double-hop: клиент подключается к РФ серверу                 |
| TCP fingerprint | Анализ длинных TCP/TLS соединений к зарубежным IP | XHTTP: HTTP request/response, не persistent stream           |
| Vision padding  | Детектирование статичных padding-параметров       | Нет Vision: XHTTP не использует его                          |
| SNI             | Мониторинг подозрительных SNI                     | Reality + SNI популярного российского сайта                  |
| DNS             | Отравление DNS-ответов                            | Routing на bridge, клиент не резолвит заблокированные домены |

## Что блокируется (апрель 2026)

- Зарубежные VPS по ASN (Hetzner, OVH, Stark Industries, DigitalOcean...)
- VPN-протоколы (WireGuard, OpenVPN, IPSec)
- Известные proxy-паттерны на TCP (Vision padding)
- Cloudflare WARP

## Что НЕ блокируется

- Трафик между российскими серверами
- HTTPS к популярным сайтам (sberbank.ru, gosuslugi.ru)
- HTTP/2 с нормальными паттернами

## Эскалация: что делать если заблокируют

| Ситуация                                            | Действие                                                         |
| --------------------------------------------------- | ---------------------------------------------------------------- |
| Bridge IP заблокирован                              | Новый VPS у другого РФ-провайдера                                |
| Весь провайдер (например Yandex Cloud) заблокирован | Перейти на Selectel, VDS.ru, TimeWeb                             |
| SNI-домен заблокирован                              | Сменить SNI на другой популярный сайт                            |
| XHTTP обнаружен                                     | Следить за обновлениями Xray-core, переходить на новый транспорт |
| Всё заблокировано                                   | CDN fronting через Cloudflare (WebSocket) как fallback           |

## Источники

- [XTLS/Xray-core#4846](https://github.com/XTLS/Xray-core/issues/4846) — downstream freeze
- [XTLS/Xray-core#5332](https://github.com/XTLS/Xray-core/issues/5332) — TCP+Reality блокировка
- [XTLS/Xray-core#4113](https://github.com/XTLS/Xray-core/discussions/4113) — XHTTP документация
- [XTLS/Xray-core#2664](https://github.com/XTLS/Xray-core/issues/2664) — Vision в bridge ломается
