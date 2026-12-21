# Протокол-Квиз

**Открыть: [staxbern.github.io/tools/protocol-quiz.html](https://staxbern.github.io/tools/protocol-quiz.html)**

Квиз из 5 вопросов о сети, целях, UDP, устройстве и готовности к своему серверу. В конце выдаёт рекомендацию: VLESS Reality, gRPC или Hysteria2, с объяснением и ссылками на инструменты. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `protocol-quiz.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **5 вопросов**: где вы в интернете (домашний Wi-Fi, мобильный, белые списки, работа/учёба с фильтрацией, не знаю), что важнее (просто работало, скорость, пинг в играх, видео, стабильность на мобильном, Reality уже не подошёл), проходит ли UDP, устройство, готовы ли настраивать свой сервер.
- **Рекомендация с оценкой**: VLESS Reality, VLESS gRPC + TLS или Hysteria2. Логика учитывает белые списки и фильтрацию (Reality и gRPC, Hysteria2 не подходит), UDP (при блокировке Hysteria2 исключается, при открытом UDP получает плюс), цель (скорость/пинг/простота/стабильность), роутер и наличие VPS.
- **Объяснение**: 5 пунктов «почему», запасной протокол, что делать дальше (готовый Trust VPN со ссылкой на бота или свой сервер через Reality-Мастер / Hysteria2-Мастер), ссылки на UDP-Доктор и Симулятор белых списков.
- **Прогресс**: «Шаг X из 5», полоса прогресса, кнопка «Назад» с сохранением выбранного варианта.
- **Копирование результата** в буфер обмена и кнопка «Пройти заново».
- Один статический `index.html`, без бэкенда и сборки; ответы не отправляются на сервер и не сохраняются.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): путь whitelist/simple/no/iphone/ready → VLESS Reality; home/speed/yes/android/vps → Hysteria2 со ссылкой на Hysteria2-Мастер; mobile/speed/no/windows/maybe → VLESS Reality; filtered/fallback/unknown/multiple/vps → VLESS gRPC + TLS; whitelist/fallback/no/macos/ready → gRPC; unknown/stability/unknown/router/maybe → Reality; копирование результата (750 символов); «Пройти заново» сбрасывает на шаг 1; «Назад» возвращает выбранный вариант; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [DPI-Тест](https://staxbern.github.io/dpi-test/), [Симулятор белых списков](https://staxbern.github.io/tools/whitelist-simulator.html).
- [Reality-Мастер](https://staxbern.github.io/reality-master/), [Hysteria2-Мастер](https://staxbern.github.io/hysteria2-master/), [Trust VPN · Помощник](https://staxbern.github.io/trust-vpn-help/).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
