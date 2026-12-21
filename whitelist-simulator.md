# Симулятор белых списков

**Открыть: [staxbern.github.io/tools/whitelist-simulator.html](https://staxbern.github.io/tools/whitelist-simulator.html)**

Учебная интерактивная модель: как белые списки, блокировка UDP, блокировка по SNI и активное сканирование влияют на VPN-протоколы. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `whitelist-simulator.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **5 сценариев сети**: белые списки, блокировка UDP, блокировка по SNI, активное сканирование, обычный интернет.
- **9 конфигураций**: VLESS Reality, VLESS gRPC + TLS, Hysteria2, MTProto FakeTLS, WireGuard, AmneziaWG, OpenVPN (TCP), Shadowsocks, VLESS WebSocket без TLS.
- **Пошаговый разбор**: «Порт и транспорт» → «Домен и SNI» → «DPI и сигнатура» или «Активное сканирование». У каждого шага статус (пройдёт, риск, заблокировано, пропущено) и пояснение. После первой блокировки следующие шаги помечаются как пропущенные.
- **Что видит оператор**: отдельный блок с описанием трафика для выбранной конфигурации.
- **Вердикты**: «Пройдёт», «Пройдёт с оговорками», «Не пройдёт».
- **Сводная таблица** всех 9 протоколов для выбранного сценария; клик по строке выбирает протокол.
- **Допущения модели** явно описаны: белый список разрешает только TCP 443 к cloudflare.com, google.com, microsoft.com, youtube.com; блокировка по SNI запрещает youtube.com, discord.com, instagram.com и узнаваемые протоколы без маскировки. Симулятор показывает логику, а не предсказывает реальную сеть.
- Один статический `index.html`, без бэкенда и сборки.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): 5 сценариев × 9 конфигураций = 45 комбинаций; проверены ключевые: в белых списках проходят Reality, gRPC с youtube.com и MTProto FakeTLS, не проходят Hysteria2, WireGuard, AmneziaWG, OpenVPN, Shadowsocks, VLESS WS без TLS; при блокировке UDP проходят TCP-протоколы; при блокировке по SNI gRPC с youtube.com блокируется на шаге SNI, Reality и FakeTLS проходят, AmneziaWG получает «Пройдёт с оговорками»; при активном сканировании Reality и FakeTLS проходят, gRPC и Hysteria2 с оговорками, простые протоколы блокируются; в обычном интернете узнаваемые протоколы получают «Пройдёт с оговорками»; клик по строке таблицы выбирает протокол; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [DPI-Тест](https://staxbern.github.io/dpi-test/).
- [Reality-Мастер](https://staxbern.github.io/reality-master/), [Hysteria2-Мастер](https://staxbern.github.io/hysteria2-master/), [MTProto-Мастер](https://staxbern.github.io/mtproto-master/).
- [Конфиг-Доктор](https://staxbern.github.io/tools/config-doctor.html), [VPN-Словарь](https://staxbern.github.io/vpn-dictionary/), [Trust VPN Гид](https://staxbern.github.io/trust-vpn-guide/).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
