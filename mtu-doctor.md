# MTU-Доктор

**Открыть: [staxbern.github.io/tools/mtu-doctor.html](https://staxbern.github.io/tools/mtu-doctor.html)**

Калькулятор эффективного MTU и TCP MSS для обычного интернета, PPPoE, WireGuard по IPv4/IPv6 и своего туннеля. Показывает, что происходит с пакетом больше MTU, и даёт команды для подбора MTU на Windows, Linux и macOS. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `mtu-doctor.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **Пресеты соединения**: обычный интернет (0 байт), PPPoE (8 байт), WireGuard по IPv4 (60 байт), WireGuard по IPv6 (80 байт), свой туннель (накладные расходы 0–300 байт).
- **Базовый MTU** (576–9000, по умолчанию 1500) и **ползунок размера IP-пакета** 500–1600 байт.
- **Расчёт**: эффективный MTU = базовый MTU − накладные расходы; TCP MSS IPv4 = MTU − 40, IPv6 = MTU − 60; предупреждение, если эффективный MTU ниже минимума IPv6 (1280).
- **Визуализация**: полоса пакета и маркер MTU; зелёный, если пакет проходит, красный, если больше MTU.
- **Вердикты**: пакет проходит без фрагментации (с запасом), пакет больше MTU на N байт (с флагом DF отбрасывается, без DF фрагментируется), эффективный MTU ниже 1280 (IPv6 может не работать).
- **Практика**: команды ping с запретом фрагментации для Windows (`ping -f -l 1472`), Linux (`ping -M do -s 1472`), macOS (`ping -D -s 1472`); расчёт 1472 + 28 = 1500; команды установки MTU для Windows, Linux, macOS; MSS clamping через iptables; предупреждение о имени интерфейса.
- **Симптомы неверного MTU** и FAQ из 4 вопросов.
- Один статический `index.html`, всё считается в браузере.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): по умолчанию 1500 → MTU 1500, MSS 1460/1440, пакет 1500 проходит; WireGuard IPv4 → MTU 1440, MSS 1400/1380, пакет 1500 больше на 60 (bad), пакет 1400 проходит (ok); WireGuard IPv6 → MTU 1420, MSS 1380/1360; PPPoE → MTU 1492, MSS 1452/1432; свой туннель 1400 − 50 → MTU 1350, MSS 1310/1290, пакет 1400 больше на 50; базовый MTU 1200 и пакет 1000 → предупреждение «ниже 1280»; MTU 100 → ошибка и скрытие вердикта; «Сбросить» возвращает значения по умолчанию; FAQ открывается; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [Скорость-Доктор](https://staxbern.github.io/speed-doctor/), [Trust VPN · Помощник](https://staxbern.github.io/trust-vpn-help/).
- [VPS-Мастер](https://staxbern.github.io/tools/vps-master.html), [Конфиг-Доктор](https://staxbern.github.io/config-doctor/), [Заявка-Мастер](https://staxbern.github.io/support-master/).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
