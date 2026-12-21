# IPv6-Доктор

**Открыть: [staxbern.github.io/tools/ipv6-doctor.html](https://staxbern.github.io/tools/ipv6-doctor.html)**

Проверка IPv6 в сети: IPv4 и IPv6-адреса, гео и провайдер, WebRTC-кандидаты и вердикт о возможной утечке IPv6 при включённом VPN. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `ipv6-doctor.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **5 проверок**: IPv4 (`api.ipify.org`), три IPv6-эндпоинта (`api6.ipify.org`, `v6.ident.me`, `ipv6.icanhazip.com`), гео и провайдер (`get.geojs.io`).
- **WebRTC**: собирает ICE-кандидаты через STUN Cloudflare и Google, отделяет глобальные IPv6 и IPv4 от локальных/приватных.
- **Метрики**: IPv4-адрес, IPv6-адрес (HTTP), WebRTC IPv6, статус.
- **Вердикты**:
  - IPv6 не работает и WebRTC не раскрывает IPv6: «IPv6 не используется», утечки по IPv6 нет.
  - IPv6 работает, WebRTC не показывает другой IPv6: «IPv6 работает, явной утечки нет» + напоминание проверить, туннелирует ли VPN IPv6.
  - WebRTC показывает глобальный IPv6, которого нет в HTTP или который отличается от HTTP IPv6: «Возможна утечка IPv6» + рекомендации.
  - Нет ни IPv4, ни IPv6: «Нет сети».
  - Дополнительно: расхождение WebRTC IPv4 с HTTP IPv4 добавляет предупреждение.
- **Карточки «Что делать»**: «IPv6 не работает», «IPv6 работает», «WebRTC раскрывает IPv6»; подходящая подсвечивается после проверки.
- **Копирование отчёта** в буфер обмена (IPv4, IPv6, гео, WebRTC, вердикт, статусы эндпоинтов).
- Один статический `index.html`, без бэкенда и сборки. Запросы идут из браузера напрямую к публичным сервисам, результаты не сохраняются.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): тест в сети без IPv6 отработал: IPv4 `109.196.195.46`, три IPv6-эндпоинта недоступны, WebRTC IPv6 не раскрыт, WebRTC IPv4 совпадает с HTTP IPv4, гео `Russia · Krasnodar · MTS PJSC`, вердикт «IPv6 не используется», подсвечена карточка «IPv6 не работает», отчёт копируется в буфер, статус «Готово»; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Логика вердиктов для IPv6-сети и утечки WebRTC проверена по коду (сравнение глобальных IPv6-кандидатов с HTTP IPv6).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [IP-Доктор](https://staxbern.github.io/ip-doctor/), [DNS-Доктор](https://staxbern.github.io/dns-doctor/), [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [DPI-Тест](https://staxbern.github.io/dpi-test/).
- [Trust VPN · Мини-приложение](https://staxbern.github.io/trust-vpn-miniapp/), [Trust VPN · Помощник](https://staxbern.github.io/trust-vpn-help/).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
