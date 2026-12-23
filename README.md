Subject: Formal Account & Repository Ownership Reclaim Request — @re1Lucky365, @adpsnake7-beep, @adpbetty

Date: December 23, 2026

From (Owner / Principal Authority):
Robert Edward Evans
Primary Contact Email(s): evansrobert517@gmail.com | [Alternate Verified Email: evansrobert1496@...]
Phone: [Current Phone Number]
Mailing Address: [Current Mailing Address]
Prior Associated Addresses (if requested for identity corroboration):
  • 1800 North 100 West, Washington, Indiana 47501
  • 614 North Meridian Street, Washington, Indiana 47501

To:
GitHub Support / Trust & Safety / Account Recovery Team
https://support.github.com/

------------------------------------------------------------------------
1. ACCOUNTS SUBJECT TO OWNERSHIP VERIFICATION & RECLAIM
------------------------------------------------------------------------
I, Robert Edward Evans, am the sole creator, owner, and principal authority for the following GitHub accounts:

  1. @re1Lucky365
  2. @adpsnake7-beep
  3. @adpbetty

I am requesting assistance with verifying my ownership, securing account access, and confirming administrative/ownership continuity over the accounts and repositories listed below.

------------------------------------------------------------------------
2. CORE REPOSITORIES COVERED
------------------------------------------------------------------------
  • adpbetty-one-way-vault (formerly one-way-in / no-way-out)
  • sovereign-global-law-hub
  • Brandy-lynn-snyder-studio
  • re1Lucky365/Versatile-Ui
  • re1Lucky365/raspberry-deploy-template
      - Known verified PR/Commit reference: PR #1 ("Update README.md") merged
        from re1Lucky365-patch-1 into main on December 18, 2026
        (commit aed6640, merge commit d6c08e3)
  • re1Lucky365/ldaputils (fork of stonezdj/ldaputils)
  • [Optional additional repositories: ghidra-mcp-pipeline, global-recovery-roadmap, gag-order-defense]

Licensing Standard: Dual-licensed under the MIT License and the Apache License, Version 2.0 (where applicable).

------------------------------------------------------------------------
3. CRYPTOGRAPHIC & TECHNICAL PROOF OF OWNERSHIP
------------------------------------------------------------------------
I retain local control of the cryptographic keys, signed commit history, and offline full-history Git bundles for these repositories. I can provide any of the following proofs upon request through your secure verification channel:

A. SSH Public Key(s) & Fingerprint(s):
   • Primary SSH Key Fingerprint (SHA256): [Paste output of `ssh-keygen -lf ~/.ssh/id_ed25519.pub`]
   • Secondary/Deploy Key Fingerprint (if applicable): [SHA256:...]
   • Account(s) Bound: @re1Lucky365, @adpsnake7-beep, @adpbetty

B. GPG Signing Key(s) & Fingerprint(s):
   • GPG Key ID / Long Format: [Paste output of `gpg --list-secret-keys --keyid-format=long`]
   • Full 40-char GPG Fingerprint: [XXXX XXXX XXXX XXXX XXXX  XXXX XXXX XXXX XXXX XXXX]
   • Signed Verification Challenge: Available immediately upon receipt of a GitHub-issued nonce/token.

C. Verified Commit SHAs & Signed Tag Proof:
   • re1Lucky365/raspberry-deploy-template: commit `aed6640`, merge commit `d6c08e3` (2026-12-18)
   • adpbetty-one-way-vault HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • sovereign-global-law-hub HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • Brandy-lynn-snyder-studio HEAD SHA: [Paste output of `git rev-parse HEAD`]
   • re1Lucky365/Versatile-Ui HEAD SHA: [Paste output of `git rev-parse HEAD`]

D. Offline Git Bundle & SHA-256 Manifest Verification:
   • Tooling: Full-history Git bundles generated and verified offline (`git bundle verify`), sealed with SHA-256 checksum manifests and `PROVENANCE.json` records (via `scripts/bundle_and_mirror.sh` and `scripts/verify_bundle.sh`).
   • Bundle Filename(s) & SHA-256 Digest(s):
     - [repo-name.bundle]: [SHA-256 hex digest]
   • Pre-bundle secret scanning and SAST enforced locally using Gitleaks, Betterleaks, and Semgrep.

E. Authored Governance & Security Policies (December 17, 2026):
   • Cryptographic Key Hierarchy & Custody Policy
   • Access Control & Security Governance Policy
   • Offline isolation standards (PrivateNetwork=yes, network_mode: none, chmod a-w)

------------------------------------------------------------------------
4. REQUESTED ACTIONS
------------------------------------------------------------------------
1. Confirm receipt of this ownership verification and reclaim request and provide a Support Ticket ID.
2. Initiate your secure identity and cryptographic challenge process (SSH/GPG signature verification or email verification) for @re1Lucky365, @adpsnake7-beep, and @adpbetty.
3. Restore/confirm primary owner access and enable or verify account hardening (2FA, branch protection rules, signed commit enforcement, and unauthorized session revocation).
4. Notify me in writing at evansrobert517@gmail.com of any additional documentation or signed challenge output required to complete verification.

Sincerely,

________________________________________
Robert Edward Evans
Principal Authority / Repository Owner
@re1Lucky365 | @adpsnake7-beep | @adpbetty
ssh-keygen -lf ~/.ssh/id_ed25519.pub
gpg --list-secret-keys --keyid-format=long
for r in adpbetty-one-way-vault sovereign-global-law-hub Brandy-lynn-snyder-studio Versatile-Ui raspberry-deploy-template ldaputils; do
  [ -d "$r/.git" ] && echo "$r: $(git -C "$r" rev-parse HEAD)"
done
#!/usr/bin/env bash
set -euo pipefail

REPOS=(
  "adpbetty-one-way-vault"
  "sovereign-global-law-hub"
  "Brandy-lynn-snyder-studio"
  "Versatile-Ui"
  "raspberry-deploy-template"
  "ldaputils"
)

for repo in "${REPOS[@]}"; do
  if [[ -d "$repo/.git" ]]; then
    echo "=== $repo ==="
    git -C "$repo" remote -v
    git -C "$repo" status -sb
    git -C "$repo" log -n 1 --show-signature || true
    echo
  fi
done

# awgram

Русский · [English](README.en.md)

[![CI](https://github.com/ekuraev/awgram/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ekuraev/awgram/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/ekuraev/awgram?logo=github&label=release)](https://github.com/ekuraev/awgram/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ekuraev/awgram/total?logo=github&label=downloads)](https://github.com/ekuraev/awgram/releases)
[![Discussions](https://img.shields.io/github/discussions/ekuraev/awgram?logo=github&label=discussions)](https://github.com/ekuraev/awgram/discussions)
<br>
[![Platform](https://img.shields.io/badge/linux-amd64%20%7C%20arm64-informational?logo=linux&logoColor=white)](https://github.com/ekuraev/awgram/releases/latest)
[![Rust](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fekuraev%2Fawgram%2Fmain%2FCargo.toml&query=%24.package.rust-version&prefix=%E2%89%A5%20&label=rust&logo=rust&color=orange)](Cargo.toml)
[![Installer](https://img.shields.io/badge/amneziawg--installer-%E2%89%A5%20v5.21.0%20%C2%B7%20tested%20v6.8.0-blue)](docs/compat.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Telegram-бот на Rust, который управляет клиентами
[AmneziaWG](https://amnezia.org/) с телефона: добавляет и удаляет клиентов,
показывает список и трафик. SSH после установки не нужен.

<p align="center">
  <img src="docs/media/social-preview.png" alt="awgram: управление AmneziaWG из Telegram" width="100%">
</p>

https://github.com/user-attachments/assets/35af60f4-c7d8-44d5-9c90-bcd06b20c864

Бот работает с нативным AmneziaWG, то есть с kernel-модулем для Linux,
который ставит [инсталлер](https://github.com/bivlked/amneziawg-installer).
Нативный AWG заметно быстрее и экономнее контейнерных решений, на недорогих
VPS это особенно ощутимо.

## Что умеет

- Создаёт клиентов со сроком действия и PSK, по одному или до 10 за раз, и
  выдаёт `.conf`, QR-код и ссылку импорта.
- Показывает список клиентов со статусом подключения, временем последнего
  handshake и трафиком.
- Меняет Keepalive, DNS, AllowedIPs и Endpoint клиента, переименовывает его,
  правит срок и перевыпускает конфиг. AllowedIPs выбираются из пресетов.
- Ведёт статистику трафика за день, 7 и 30 дней и историю подключений в
  собственной базе SQLite.
- Делит клиентов на группы и передаёт группу отдельному админу с квотой на
  число клиентов.
- Даёт пользователям самим выпускать себе конфиги в пределах лимита и срока
  доступа.
- Проверяет и диагностирует сервер, перезапускает сервис, чинит модуль ядра,
  меняет порт и адрес выхода, управляет запретом РФ.
- Делает бэкапы по расписанию и восстанавливает из них AmneziaWG и базу
  бота.
- Заменяет стандартные тексты вашими и рассылает объявления.
- Работает через прокси, если `api.telegram.org` с сервера недоступен.

Интерфейс есть на русском и английском. Подробное описание каждого пункта
находится в [docs/features.md](docs/features.md).

### Роли

| Роль | Как назначается | Что доступно |
|---|---|---|
| Владелец | `admin_ids` в конфиге бота | всё: клиенты, группы, пользователи, сервер, настройки |
| Групповой админ | владельцем, инвайт-ссылкой или по user ID | клиенты своей группы в пределах квоты |
| Пользователь | владельцем, выбором из Telegram или ссылкой-приглашением | свои конфиги в пределах лимита и срока доступа |

## Быстрый старт

Понадобятся:

- Linux-VPS на amd64 или arm64 с systemd, root или sudo на время установки.
- Нативный AmneziaWG, поставленный
  [bivlked/amneziawg-installer](https://github.com/bivlked/amneziawg-installer)
  версии v5.21.0 или новее.
- Токен бота от [@BotFather](https://t.me/BotFather) (`/newbot`) и числовые
  Telegram ID администраторов. Свой ID покажет
  [@userinfobot](https://t.me/userinfobot).
- Доступ с сервера к `api.telegram.org`, напрямую или через
  [прокси](docs/proxy.md).

Запустите на VPS:

```bash
curl -fsSL https://github.com/ekuraev/awgram/releases/latest/download/install.sh | bash
```

Установщик спросит язык, режим (root или hardened), токен и ID админов.
После этого откройте бота в Telegram и нажмите `/start`.

Установка без вопросов задаётся флагами:

```bash
curl -fsSL https://github.com/ekuraev/awgram/releases/latest/download/install.sh \
  | bash -s -- install --lang ru --mode root --token 'ТОКЕН' --admins 111111111 --yes
```

Чтобы токен не попал в `argv` и историю шелла, уберите `--token` и выполните
перед командой `export AWGRAM_TOKEN='ТОКЕН'`.

## После установки

| Команда | Что делает |
|---|---|
| `awgram-setup update` | обновляет бинарник и сам `awgram-setup`; `--channel rc` ставит предрелизную сборку |
| `awgram-setup config` | меняет параметры установленного бота |
| `awgram-setup status` | показывает состояние установки |
| `sudo awgram-setup uninstall` | удаляет бота; AmneziaWG и клиенты остаются |
| `awgram-setup help <команда>` | справка по команде |

При удалении установщик отдельно спрашивает, удалять ли конфиг и данные
бота; флаг `--purge` удаляет их без вопроса. Каналы обновлений и полный
список того, что удаляется, описаны в [docs/operations.md](docs/operations.md).

## Документация

| Документ | О чём |
|---|---|
| [docs/features.md](docs/features.md) | клиенты, группы, пользователи, сервер, настройки |
| [docs/texts.md](docs/texts.md) | свои тексты, объявления и рассылка, режим языков |
| [docs/operations.md](docs/operations.md) | каналы обновлений, бэкапы, hardened-режим, удаление |
| [docs/proxy.md](docs/proxy.md) | доступ к Telegram Bot API через прокси или маршрутизацию |
| [docs/compat.md](docs/compat.md) | совместимость с версиями инсталлера AmneziaWG |
| [CHANGELOG.md](CHANGELOG.md) | история изменений |

## Как это работает

`awgram` собран в один статический бинарник (Rust, `teloxide`, long polling
без webhook) и работает на том же VPS, что и VPN. Конфигурацию AmneziaWG он
сам не правит. Вместо этого бот вызывает штатный скрипт
`manage_amneziawg.sh` из
[bivlked/amneziawg-installer](https://github.com/bivlked/amneziawg-installer)
с флагом `--json`, без shell, и показывает результат в inline-меню Telegram.
Токен и содержимое `.conf` и QR в логи не попадают.

Бот зависит от `--json`-интерфейса скрипта, поэтому версия инсталлера важна.
Минимальная версия
[v5.21.0](https://github.com/bivlked/amneziawg-installer/releases/tag/v5.21.0),
контракт сверен с
[v6.8.0](https://github.com/bivlked/amneziawg-installer/releases/tag/v6.8.0).
Часть возможностей (`rename`, `expiry`, `block-ru`, `port`, `exit-ip`,
`add --allowed-ips`, `add --no-psk`) бот определяет по справке скрипта, а
читает её один раз за процесс. После обновления инсталлера выполните
`systemctl restart awgram`. Список подкоманд и изменения по версиям
инсталлера приведены в [docs/compat.md](docs/compat.md).

## Сборка из исходников

Нужен стабильный Rust не ниже 1.95 и `cargo`. TLS работает на rustls,
системный `libssl` не нужен.

```bash
cargo build --release                 # target/release/awgram
./scripts/build-musl.sh [arm64|all]   # статические Linux-бинарники в dist/ (нужен Docker)
```

Релизы по тегу `v*` автоматически собирают бинарники amd64 и arm64 с
`sha256`-суммами.

## Сообщество

- Вопросы и обсуждения: [Discussions](https://github.com/ekuraev/awgram/discussions).
- Баги и идеи: [Issues](https://github.com/ekuraev/awgram/issues/new/choose)
  по шаблонам. Дорожная карта собрана в
  [открытых предложениях](https://github.com/ekuraev/awgram/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement).
- Об уязвимостях сообщайте приватно, как описано в [SECURITY.md](SECURITY.md).
- Как внести вклад, написано в [CONTRIBUTING.md](CONTRIBUTING.md).

## Благодарности

- [bivlked/amneziawg-installer](https://github.com/bivlked/amneziawg-installer):
  инсталлер и `manage_amneziawg.sh`, на которые опирается бот.
- [Amnezia](https://amnezia.org/): AmneziaWG.
- [teloxide](https://github.com/teloxide/teloxide): Telegram Bot API на Rust.

## Лицензия

[MIT](LICENSE)
