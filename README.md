# FLint 2 — Tomato64 Extended (GL.iNet GL-MT6000 / Flint 2)

Публичная сборка Tomato64 с веб-панелью **FLint 2** для роутера **GL.iNet GL-MT6000 (Flint 2)**.
Интерфейс на русском, адаптирован под телефон и десктоп; классический интерфейс Tomato доступен по `?classic=1`.

В образах нет персональных данных, паролей, ключей и чужих настроек: всё создаётся пользователем на своём устройстве и хранится в nvram.

## Возможности

- **Обзор и мониторинг:** WAN, туннели, трафик, CPU/RAM/флеш, conntrack, uptime, kill switch, IPv6.
- **VPN-клиенты:** WireGuard, AmneziaWG 3.1, L2TP/IPsec; импорт `.conf` в мастере подключения, несколько серверов L2TP с автопереключением.
- **VPN-сервер:** WireGuard, пиры, конфиги/QR, доступ клиентов к LAN и DNS, сплит для WG.
- **Сплит-туннелинг:** режимы «выключено / весь LAN / устройства / домены», CIDR и MAC, kill switch, блокировка IPv6, списки и резолвер.
- **BGP RawAccess:** BIRD 2.15.1, две сессии AS 64888, полный фид РКН (~28 441 IPv4-префикс), отдельная table 101, выбор цели: L2TP / WG / WAN / block / Zapret.
- **Запрет (Zapret):** nfqws2 + nftables, стратегии HTTP/HTTPS/QUIC, списки доменов, сканер и диагностика; в BGP-режиме обрабатывает только BGP-префиксы.
- **Клиенты и диагностика:** имена/трафик клиентов, LAN/Wi-Fi, фиксация IP, проверка связи и DNS, железо, температуры, журналы.
- **Сеть и безопасность:** LAN/DHCP, статические маршруты, VLAN, Multi-WAN, firewall, проброс портов, UPnP, DMZ, ACL, Adblock, QoS, USB/NAS, Samba только для USB-шары, HTTPS, вход `/flint/login.html`, SSH только по ключу.

Подробное описание: [FLINT2-OVERVIEW.md](FLINT2-OVERVIEW.md) · краткая версия: [FLINT2-BRIEF.md](FLINT2-BRIEF.md).

## Скринкаст

[flint2-screencast.mp4](screencast/flint2-screencast.mp4) — 1920×1080, 60 fps, 73 секунды.
Главы и заметки: [screencast/README.md](screencast/README.md).

## Образы прошивки

Образы выложены в разделе **[Releases](../../releases/tag/v2026.12.15)**:

| Файл | Назначение |
|---|---|
| `tomato64-gl-mt6000-sysupgrade-slim.bin` | основной ext4-образ |
| `gl-mt6000-update-slim.tzst` | обновление из панели Tomato64 |
| `tomato64-gl-mt6000-sysupgrade-squashfs.bin` | squashfs-вариант |
| `rootfs-squashfs.bin` | squashfs rootfs |

Контрольные суммы — `SHA256SUMS.txt` в том же релизе.

## Установка

- Через **стоковую веб-панель GL.iNet**: Upgrade firmware → `tomato64-gl-mt6000-sysupgrade-slim.bin`.
- Или через **U-Boot Web UI**: кабель в LAN2/LAN3/LAN4, IP компьютера `192.168.1.2`, `http://192.168.1.1`, Reset + питание (синий LED мигает 6 раз и становится белым).
- После установки панель: `http://192.168.1.1/`, вход через `/flint/login.html`.

## Возврат на стоковую GL.iNet

Скачать официальный образ GL-MT6000 с `https://dl.gl-inet.com/` и залить его через **U-Boot Web UI**.
После перезагрузки стоковая панель GL.iNet доступна по `http://192.168.8.1`.

## Примечания

- Эффективность «Запрета» зависит от провайдера и стратегии; IP-блокировки и гео-ограничения требуют VPN (L2TP/WireGuard).
- BGP RawAccess работает по IPv4; полный список содержит широкие диапазоны CDN.
- В скриншотах и видео чувствительные значения заменены демонстрационными.
