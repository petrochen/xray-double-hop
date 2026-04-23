# Клиентские приложения

## Рекомендуемые

| Платформа | Приложение  | FOSS     | Импорт        | Ссылка                                                                                                                    |
| --------- | ----------- | -------- | ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Android   | **v2rayNG** | Да       | vless:// + QR | [GitHub](https://github.com/2dust/v2rayNG) / [Play Store](https://play.google.com/store/apps/details?id=com.v2ray.client) |
| Android   | Happ        | Частично | vless:// + QR | [GitHub](https://github.com/Happ-proxy/happ-android)                                                                      |
| iOS       | **Happ**    | Частично | vless:// + QR | [App Store](https://apps.apple.com/app/happ-proxy-utility/id6504287215)                                                   |
| iOS       | INCY        | Частично | vless:// + QR | [App Store](https://apps.apple.com/app/id6756943388)                                                                      |
| iOS       | Streisand   | Нет      | vless:// + QR | App Store (~$3)                                                                                                           |

## Как подключиться

### v2rayNG (Android)

1. Установить из Play Store или APK
2. Нажать `+` → "Import config from clipboard" → вставить vless:// ссылку
3. Или: `+` → "Scan QR code" → навести на QR
4. Нажать кнопку подключения (▶)

### Happ (iOS / Android)

1. Установить из App Store / APK
2. Нажать `+` → вставить vless:// ссылку или сканировать QR
3. Подключиться

### INCY (iOS)

1. Установить из App Store
2. Импортировать vless:// ссылку или QR
3. Подключиться

## Формат ссылки

```
vless://<UUID>@<BRIDGE-IP>:443?encryption=none&type=xhttp&path=<PATH>&security=reality&sni=<SNI>&fp=chrome&pbk=<PUBLIC-KEY>&sid=<SHORT-ID>#LT-Xray
```

Пример:

```
vless://7dd93a3e-27dc-440b-9a4c-1fc84809b54f@51.250.73.78:443?encryption=none&type=xhttp&path=%2Fabc123&security=reality&sni=www.sberbank.ru&fp=chrome&pbk=NHhWqoS6...&sid=1844c8b2c38418c9#LT-Xray
```

## Диагностика

### VPN подключается, но сайты не открываются

1. Проверьте что ссылка указывает на **bridge** (РФ IP), не на egress
2. Проверьте что bridge-сервер работает: попросите администратора проверить `ss -tlnp sport = :443`
3. Попробуйте другой клиент (v2rayNG vs Happ)

### VPN не подключается (крутит "connecting")

1. Проверьте что IP bridge-сервера доступен: `ping <bridge-ip>` (если ICMP не заблокирован)
2. Возможно ISP блокирует IP bridge-сервера — нужен другой bridge
3. Проверьте правильность SNI, publicKey, shortId в ссылке

### Медленная скорость

Double-hop добавляет ~20-50ms latency. Это нормально. Для видео и мессенджеров не критично.
