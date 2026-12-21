# Порт-Гид

**Открыть: [staxbern.github.io/tools/port-guide.html](https://staxbern.github.io/tools/port-guide.html)**

Справочник портов VPN и популярных сервисов: 28 записей с поиском и категориями. Показывает, какой порт у WireGuard, OpenVPN, Hysteria2 и HTTPS, чем TCP 443 отличается от UDP 443 и что важно для белых списков. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `port-guide.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **28 портов в 5 категориях**:
  - VPN и прокси (8): UDP 443 (QUIC/Hysteria2), 500/4500 IPsec, 1080 SOCKS5, 1194 OpenVPN, 1723 PPTP, 3128 HTTP-прокси, 51820 WireGuard, 9050 Tor SOCKS.
  - Веб (4): 80 HTTP, 443 HTTPS, 8080, 8443.
  - Почта (7): 25 SMTP, 110 POP3, 143 IMAP, 465 SMTPS, 587 submission, 993 IMAPS, 995 POP3S.
  - Удалённый доступ (3): 22 SSH, 3389 RDP, 5900 VNC.
  - Инфраструктура (6): 53 DNS, 67/68 DHCP, 123 NTP, 161 SNMP, 179 BGP, 853 DoT.
- **У каждой записи**: порт, транспорт (TCP / UDP), название, описание, практическая заметка (что важно для VPN, белых списков и безопасности) и ссылки на связанные инструменты.
- **Поиск** по номеру порта, названию, описанию и категории (без учёта регистра, `ё` = `е`), **фильтр категорий**, счётчик «Показано N из 28», экран «Ничего не найдено» со сбросом, кнопка «Сбросить фильтры», выход из поиска по Escape.
- **Шпаргалка сверху**: TCP 443 (HTTPS, Reality, gRPC, FakeTLS), UDP 443 (QUIC, Hysteria2), UDP 51820/1194 (WireGuard, OpenVPN).
- **FAQ** из 4 вопросов и примечание, что порт не гарантирует доступность.
- Один статический `index.html`, сгенерирован локальным `build.py`, всё работает в браузере.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): 28 карточек, чипы «Все (28)», VPN (8), Веб (4), Почта (7), Удалённый доступ (3), Инфраструктура (6); поиск `443` → 6 записей, `wireguard` → 1 (51820); несуществующий запрос → 0, экран «Ничего не найдено» и кнопка сброса; сброс из пустого экрана возвращает 28; категория VPN → 8; VPN + `hysteria` → 1; полный сброс возвращает «Все (28)» и пустой поиск; FAQ открывается; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [DNS-Доктор](https://staxbern.github.io/dns-doctor/), [MTU-Доктор](https://staxbern.github.io/tools/mtu-doctor.html).
- [Reality-Мастер](https://staxbern.github.io/reality-master/), [Hysteria2-Мастер](https://staxbern.github.io/hysteria2-master/), [WG-Мастер](https://staxbern.github.io/wg-master/).
- [Протокол-Квиз](https://staxbern.github.io/tools/protocol-quiz.html), [Симулятор белых списков](https://staxbern.github.io/whitelist-simulator/), [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
