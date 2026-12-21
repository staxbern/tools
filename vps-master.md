# VPS-Мастер

**Открыть: [staxbern.github.io/tools/vps-master.html](https://staxbern.github.io/tools/vps-master.html)**

Генератор базового bash-скрипта для свежего VPS под VPN и прокси: обновления, синхронизация времени, ufw, BBR, fail2ban, Docker и опциональное отключение пароля SSH. Страница временно размещена в репозитории [staxbern/tools](https://github.com/staxbern/tools) (файл `vps-master.html`), пока GitHub ограничивает создание новых репозиториев.

> **Реклама.** [Trust VPN](https://t.me/trust_vpn_robot?start=seo): 40+ серверов в 9 странах, протоколы VLESS Reality, gRPC и Hysteria2, **3 дня бесплатно**. Все кнопки ведут на `https://t.me/trust_vpn_robot?start=seo`.

## Что умеет

- **Параметры**: порт SSH (валидация 1-65535), чекбоксы TCP 443, UDP 443, BBR, fail2ban, Docker, отключение входа по паролю SSH.
- **Пресеты**: «Только база» (2 шага), «Для VPN» (5 шагов), «Для MTProto» (5 шагов, без UDP 443).
- **Генерация bash-скрипта**: `set -euo pipefail`, проверка root/sudo, `DEBIAN_FRONTEND=noninteractive`; шаги нумеруются автоматически, нумерация подстраивается под выбранные пункты.
  - Обновления: `apt-get update`, `apt-get -y upgrade`, установка `curl ca-certificates ufw`, `timedatectl set-ntp true`.
  - Фаервол: `ufw allow <ssh>/tcp`, опционально `443/tcp` и `443/udp`, затем `ufw --force enable` и `ufw status verbose`.
  - BBR: `/etc/sysctl.d/99-bbr.conf` + `sysctl --system`.
  - fail2ban: jail `sshd` с выбранным портом SSH, `maxretry = 5`, `bantime = 1h`.
  - Docker: установка через `get.docker.com`, если docker ещё нет.
  - SSH hardening: `/etc/ssh/sshd_config.d/99-vps-master.conf` (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PubkeyAuthentication yes`, `PermitRootLogin prohibit-password`), `sshd -t`, `systemctl reload ssh`; только по явному выбору пользователя с предупреждением.
- **Копирование и скачивание** `vps-setup-<port>.sh`; при неверном порте кнопки блокируются.
- Скрипт не выполняется на сайте: только собирается в браузере.
- SEO: title, description, keywords, canonical, Open Graph, JSON-LD (WebApplication, FAQPage), добавлен в `sitemap.xml` хаба.

## Проверка

- Playwright (1280×1000 и 390×844): пресет по умолчанию даёт 5 шагов (обновления, ufw, BBR, fail2ban, Docker) и не содержит SSH hardening; «Только база» даёт 2 шага без 443, BBR и Docker; «Для MTProto» включает TCP 443 и Docker, но не UDP 443; порт 70000 даёт ошибку и блокирует кнопки; порт 2222 попадает в `ufw allow 2222/tcp` и `port = 2222` для fail2ban; чекбокс SSH показывает предупреждение и добавляет 6-й шаг с `PasswordAuthentication no` и `sshd -t`; копирование совпадает с предпросмотром; скачивание `vps-setup-22.sh` совпадает со скриптом; ошибок JS нет; переполнения нет (1280/1280 и 390/390).
- Синтаксис сгенерированных скриптов проверен `bash -n` для трёх вариантов: OK.
- Все ссылки на бота ведут только на `https://t.me/trust_vpn_robot?start=seo`.

## Связанные проекты

- [Reality-Мастер](https://staxbern.github.io/reality-master/), [Hysteria2-Мастер](https://staxbern.github.io/hysteria2-master/), [MTProto-Мастер](https://staxbern.github.io/mtproto-master/), [WG-Мастер](https://staxbern.github.io/wg-master/).
- [Конфиг-Доктор](https://staxbern.github.io/tools/config-doctor.html), [UDP-Доктор](https://staxbern.github.io/udp-doctor/), [Сейф-Мастер](https://staxbern.github.io/tools/vault-master.html).
- [Все проекты](https://staxbern.github.io/tools/).

## Лицензия

MIT.
