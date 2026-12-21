# Конфиг-Доктор

**Открыть: [staxbern.github.io/tools/config-doctor.html](https://staxbern.github.io/tools/config-doctor.html)**

Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `config-doctor.html`): GitHub временно ограничил создание новых репозиториев. Когда лимит снимется, проект переедет в отдельный репозиторий `config-doctor` с тем же адресом страницы.

Разбор и проверка VPN-ссылок до подключения: VLESS (Reality, TLS), Hysteria2, Trojan, Shadowsocks и MTProto-прокси. Показывает параметры, маскирует секреты по умолчанию и предупреждает об опасных настройках.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **Поддерживаемые ссылки**:
  - `vless://` (Reality, TLS, none): сервер, порт, UUID, transport, SNI, flow, fp, pbk, sid; проверки Reality (SNI, pbk, длина pbk, sid), TLS без SNI, security=none, WebSocket без TLS, allowInsecure/insecure, порт не 443, flow и gRPC/WS.
  - `hysteria2://` и `hy2://`: сервер, порт, пароль, SNI, obfs, mport; предупреждения про UDP/QUIC, insecure=1, отсутствие SNI, порт не 443.
  - `trojan://`: пароль, security, SNI, transport; проверки TLS, SNI, allowInsecure, порт.
  - `ss://` (SIP002 и legacy base64): метод, пароль, сервер, порт, плагин; устаревшие методы (rc4-md5, cfb и т.п.) помечаются как опасные, AEAD/2022-blake3 как современные.
  - `t.me/proxy` и `tg://proxy`: сервер, порт, секрет; FakeTLS (`ee` + 16 байт + hex домена) декодирует домен маскировки, простой секрет (`dd` или 32 hex) получает замечание, неhex секрет — ошибку.
- **Вердикт**: «Выглядит нормально», «Есть замечания», «Есть опасные настройки», «Не удалось разобрать».
- **Секреты скрыты по умолчанию** (UUID, пароль, секрет прокси маскируются); переключатель «Показать секреты» раскрывает полностью. Копирование сводки всегда без секретов.
- **Примеры** для каждого протокола, очистка, предупреждение об устаревшем результате при изменении текста, Ctrl+Enter для разбора.
- Разбор полностью локальный: ссылка не отправляется на сервер и не сохраняется в localStorage.
- Один статический `index.html`, без бэкенда и сборки.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), `sitemap.xml`, `robots.txt`, `llms.txt`.

## Проверка

- Playwright (1280×1000 и 390×844): все 5 примеров разбираются и получают «Выглядит нормально»; VLESS Reality с `allowInsecure=1` → «Есть опасные настройки»; VLESS без TLS с WS → «Есть замечания»; Hysteria2 с `insecure=1` → «Есть опасные настройки»; Trojan без TLS → «Есть замечания»; Shadowsocks rc4-md5 → «Есть опасные настройки»; MTProto простой dd-секрет → «Есть замечания»; `tg://proxy` с FakeTLS определяет домен `google.com`; неhex секрет, неподдерживаемая ссылка, пустой ввод → понятные ошибки; секреты скрыты, переключатель показывает UUID, копирование сводки не содержит секретов; предупреждение об изменении текста и очистка работают; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [Reality-Мастер](https://staxbern.github.io/reality-master/), [Hysteria2-Мастер](https://staxbern.github.io/hysteria2-master/), [MTProto-Мастер](https://staxbern.github.io/mtproto-master/).
- [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [DPI-Тест](https://staxbern.github.io/dpi-test/), [Trust VPN · Помощник](https://staxbern.github.io/trust-vpn-help/).
- [VPN-Словарь](https://staxbern.github.io/vpn-dictionary/): 46 терминов простыми словами.
- [Все проекты](https://staxbern.github.io/tools/): хаб всех инструментов.

## Лицензия

MIT.
