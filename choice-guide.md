# Выбор-Гид: VPN, прокси, MTProto или Tor

**Открыть: [staxbern.github.io/tools/choice-guide.html](https://staxbern.github.io/tools/choice-guide.html)**

Интерактивный подбор: что выбрать для обхода блокировок и защиты трафика. 6 типовых задач, рекомендация с причинами и ограничениями, сравнительная таблица и разбор мифов. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `choice-guide.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **6 задач**:
  - открыть заблокированные сайты и приложения на телефоне или компьютере → VPN;
  - нужен только Telegram → MTProto-прокси (с оговоркой, что остальные приложения он не защищает);
  - защитить трафик в открытом Wi-Fi → VPN;
  - скрыть IP от сайтов и сервисов → VPN (с оговоркой про анонимность);
  - обойти белые списки → VPN с VLESS Reality на TCP 443;
  - нужна анонимность → Tor Browser с честными ограничениями.
- **Карточка рекомендации**: бейдж, заголовок, свойства, описание, 3 причины, блок «Что не подойдёт», кнопки действий (Trust VPN, Протокол-Квиз, UDP-Доктор, mt-proxy.world, MTProto-Мастер, IP-Доктор, IPv6-Доктор, Приватность-Доктор, Симулятор белых списков, Tor Project).
- **Сравнительная таблица**: 4 технологии × 8 критериев (что защищает, шифрование, скрытие IP, скорость, обход белых списков, простота, когда выбирать, главное ограничение). Столбец выбранной рекомендации подсвечивается.
- **Мифы**: «VPN делает полностью анонимным», «Tor быстрый», «любой прокси шифрует трафик».
- Один статический `index.html`, всё считается в браузере.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): 6 задач переключаются; all/wifi/ip → VPN, whitelist → VPN с VLESS Reality, telegram → MTProto-прокси, anon → Tor Browser; подсветка столбца таблицы меняется (VPN / MTPROTO-ПРОКСИ / TOR); ссылки в рекомендациях соответствуют задаче; все ссылки на бота ведут только на `start=seo`; таблица из 8 строк; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [Протокол-Квиз](https://staxbern.github.io/tools/protocol-quiz.html), [Симулятор белых списков](https://staxbern.github.io/tools/whitelist-simulator.html), [UDP-Доктор](https://staxbern.github.io/udp-doctor/).
- [MTProto-Мастер](https://staxbern.github.io/mtproto-master/), [mt-proxy.world](https://mt-proxy.world/), [Trust VPN · Помощник](https://staxbern.github.io/trust-vpn-help/).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
