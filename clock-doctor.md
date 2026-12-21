# Часы-Доктор

**Открыть: [staxbern.github.io/tools/clock-doctor.html](https://staxbern.github.io/tools/clock-doctor.html)**

Проверка точности времени на устройстве: сравнение локального UTC с серверами Cloudflare (www, speed, dns) и timeapi.io. Показывает расхождение, вердикт и как включить автосинхронизацию на Windows, Android, iPhone, macOS и Linux. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `clock-doctor.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **4 источника времени**: `www.cloudflare.com/cdn-cgi/trace`, `speed.cloudflare.com/cdn-cgi/trace`, `cloudflare-dns.com/cdn-cgi/trace` (поле `ts`), `timeapi.io` (UTC с миллисекундами). По каждому источнику два замера, выбирается лучший по RTT.
- **Расчёт**: `skew = t1 - (serverTs + rtt/2)`, агрегат — медиана по всем успешным замерам; показываются UTC-время клиента, эталонное UTC, расхождение в секундах/минутах, RTT и значение по каждому источнику.
- **Вердикты**:
  - до 3 секунд: «Часы синхронизированы» (точные);
  - 3–30 секунд: «Небольшое расхождение времени» (спешат/отстают);
  - больше 30 секунд: «Время сбито» (сильно спешат/отстают) с объяснением про TLS и VPN.
- **Карточки «Что делать»** подсвечиваются по результату: точные часы, небольшое расхождение, время сбито.
- **Инструкции по автосинхронизации** для Windows 10/11, Android, iPhone/iPad, macOS, Linux (`timedatectl set-ntp true`), а также про роутер и BIOS.
- **Копирование отчёта** в буфер обмена; показ часового пояса, локального времени и числа ответивших источников.
- Один статический `index.html`, без бэкенда и сборки. Запросы идут напрямую к серверам времени, результаты не сохраняются.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): при нормальных часах расхождение `+0,1 с`, вердикт «точные», подсвечена карточка «Часы точные», все 4 источника ответили, отчёт копируется; с искусственным сдвигом `+120 с` вердикт «Время сбито», «сильно спешат», бейдж `+2 мин 00 с`, карточка `c-bad`; со сдвигом `-10 с` вердикт «Небольшое расхождение», «отстают» (`-9,6 с`), карточка `c-warn`; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [Trust VPN · Помощник](https://staxbern.github.io/trust-vpn-help/), [Заявка-Мастер](https://staxbern.github.io/tools/support-master.html).
- [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [DPI-Тест](https://staxbern.github.io/dpi-test/), [Конфиг-Доктор](https://staxbern.github.io/tools/config-doctor.html).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
