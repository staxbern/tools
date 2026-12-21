# Cookie-Доктор

**Открыть: [staxbern.github.io/tools/cookie-doctor.html](https://staxbern.github.io/tools/cookie-doctor.html)**

Разбор и проверка cookie из заголовков Set-Cookie и Cookie: флаги Secure, HttpOnly, SameSite, Max-Age и Expires, Domain, Path, префиксы __Host- и __Secure-, срок жизни, размер и опасные сочетания. Всё работает в браузере. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `cookie-doctor.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **Ввод**: одна или несколько строк `Set-Cookie:` / `Cookie:` (префикс необязателен); три примера (хорошая сессия, трекер с ошибками, Cookie из запроса), очистка.
- **Парсинг**: несколько cookie в одной строке `Cookie:` (`theme=dark; lang=ru; session_id=...`), кавычки в Expires, URL-декодирование значения (если есть `%XX`), размер cookie в байтах.
- **Проверки**:
  - отсутствие Secure, HttpOnly, SameSite (предупреждения);
  - SameSite=None без Secure и неизвестное значение SameSite (важно);
  - `__Host-` (нужны Secure, Path=/, без Domain) и `__Secure-` (нужен Secure), включая отклонение браузером при нарушении;
  - срок жизни: Max-Age приоритетнее Expires, сессионная cookie, истёкший срок, срок больше 400 дней (Chrome ограничивает), долгий срок больше 180 дней;
  - Domain с точкой, слишком широкий Domain;
  - размер больше 4096 байт (важно);
  - значение похоже на JWT;
  - имя похоже на сессионную cookie (`session`, `auth`, `token`) без Secure/HttpOnly.
- **Итог**: вердикт (замечаний нет / есть что улучшить / есть критические проблемы), метрики (найдено cookie, важных и предупреждений, запрос/ответ, байт заголовка).
- **Карточка каждой cookie**: имя, значение, декодированное значение, пилюли флагов (Secure, HttpOnly, SameSite, Max-Age/сессионная, Domain, Path), факты (имя, размер, срок жизни с датой и длительностью, SameSite, Domain, Path), список замечаний.
- **Справочник атрибутов** (8 карточек), 6 шагов «Как проверить cookie в браузере», 3 совета, FAQ из 6 вопросов.
- Один статический `index.html`, всё считается в браузере.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): пустой запуск скрывает результат; хорошая сессия `session_id=...; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=604800` → `ok`, 0 замечаний, 6 фактов, срок «через 7 дн.», все пилюли зелёные; трекер `_ga ... Domain=.example.com; Max-Age=63072000` → `warn`, 4 предупреждения (нет Secure, HttpOnly, SameSite, срок больше 400 дней) и info про Domain; Cookie из запроса `theme=dark; lang=ru; session_id=abc123xyz` → 3 cookie (без дублей); свой ввод: SameSite=None без Secure → important, `__Host-` с Domain → important, cookie 4200 байт → important; Max-Age=3600 при Expires 2099 → используется Max-Age (через 1,0 ч); валидная `__Host-` → `ok`; `__Secure-` без Secure → важная ошибка; JWT → info; URL-декодирование `%D0%BF...` → «привет»; «Очистить» скрывает результат; FAQ открывается; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [Приватность-Доктор](https://staxbern.github.io/privacy-doctor/), [Отпечаток-Доктор](https://staxbern.github.io/tools/fingerprint-doctor.html), [Конфиг-Доктор](https://staxbern.github.io/config-doctor/).
- [Telegram-Доктор](https://staxbern.github.io/tools/telegram-doctor.html), [Юникод-Доктор](https://staxbern.github.io/tools/unicode-doctor.html), [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
