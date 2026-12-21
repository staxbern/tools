# SEO-Доктор

**Открыть: [staxbern.github.io/tools/seo-doctor.html](https://staxbern.github.io/tools/seo-doctor.html)**

Проверка метатегов и SEO по исходному HTML страницы: 16 проверок, оценка готовности, предпросмотр сниппета в поиске и Telegram, список рекомендаций. Всё работает в браузере, данные никуда не отправляются. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `seo-doctor.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **Вставка HTML** целиком или блока `head`, кнопки «Проверить», «Пример хорошей страницы», «Пример с ошибками», «Очистить».
- **16 проверок** с пояснениями и рекомендациями:
  - Title (есть, длина 30–60), Description (есть, 70–160), ровно один H1, `lang`, `charset utf-8`, `viewport`, `canonical`, favicon;
  - отсутствие `noindex`, Open Graph (`og:title` + `og:description`, `og:image`, `og:url`), `twitter:card`, JSON-LD;
  - `alt` у картинок, ссылки `http://`.
- **Оценка**: процент готовности (ok = 1, warn = 0,5, fail = 0), уровень (Нужно доработать / Есть что улучшить / Хорошо / Отлично), полоса, число пройденных проверок и замечаний.
- **Предпросмотр**: условный сниппет поиска (URL, title, description) и карточка Telegram (og:title, og:description), с подстановкой title/description при отсутствии OG.
- **Рекомендации**: отсортированы по важности (сначала fail, потом warn), с конкретными тегами и длинами.
- **Информация о вводе**: размер HTML в КБ, наличие title и description, число H1 и картинок.
- Пошаговая памятка «Что именно проверяет SEO-Доктор» и FAQ из 6 вопросов.
- Один статический `index.html`, всё работает в браузере.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): пустой запуск скрывает результат и показывает подсказку; хороший пример → 100%, «Отлично», 16 из 16, 0 замечаний, все проверки зелёные, сниппет и Telegram-превью заполнены; плохой пример → 41%, «Нужно доработать», 0 из 16, 16 замечаний (3 важных), 16 рекомендаций, среди провалов Title, Description, H1, viewport, noindex; свой HTML без title/description → 50%, Title в fail, alt: «Картинок без alt: 1 из 2», превью с заглушками; «Очистить» скрывает результат и очищает поле; FAQ открывается; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [Trust VPN Гид](https://staxbern.github.io/trust-vpn-guide/), [Конфиг-Доктор](https://staxbern.github.io/config-doctor/), [Фишинг-Доктор](https://staxbern.github.io/phishing-doctor/).
- [Порт-Гид](https://staxbern.github.io/tools/port-guide.html), [Telegram-Доктор](https://staxbern.github.io/tools/telegram-doctor.html), [Подсеть-Мастер](https://staxbern.github.io/tools/subnet-master.html).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
