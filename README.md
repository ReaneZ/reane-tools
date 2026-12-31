# 🛡️ REANE Ecosystem — Open-Source Utilities & Signed Scripts

[![REANE Trust Center](https://img.shields.io/badge/REANE_Trust-Releases_Center-0ea5e9?style=for-the-badge)](https://trust.reane.com.ua/releases.html)
[![Authenticode](https://img.shields.io/badge/Signed-Authenticode_%2B_TSA-10b981?style=for-the-badge)](https://trust.reane.com.ua/install/)
[![License: MIT](https://img.shields.io/badge/License-MIT-818cf8?style=for-the-badge)](./LICENSE)

Официальный индекс открытых утилит и подписанных скриптов **REANE Ecosystem** (бесплатная лицензия **MIT**). Все утилиты поставляются готовыми подписанными ZIP-комплектами с умными `.cmd`/`.sh` запускачами (работают на любом ПК Windows/Linux без ошибок ExecutionPolicy), отчётами **ClamAV Enterprise** + **VirusTotal v3** и резервными зеркалами на GitHub Releases.

## 📦 Каталог утилит

| Утилита | Версия | Платформа | REANE Trust (Паспорт & ZIP) | Репозиторий GitHub | ClamAV · VirusTotal |
|---|---|---|---|---|---|
| **REANE CleanMode (Режим очистки)** | `v1.0.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=cleanmode) | [🐙 ReaneZ/reane-cleanmode](https://github.com/ReaneZ/reane-cleanmode) | `CLEAN` · [1/70](https://www.virustotal.com/gui/file/cbb1655763a5669db7a03b3ba3290246170c28488a7dce86723535a91f55ef86) |
| **REANE Android-Doctor** | `v1.0.1` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=android-doctor) | [🐙 ReaneZ/reane-android-doctor](https://github.com/ReaneZ/reane-android-doctor) | `CLEAN` · [0/63](https://www.virustotal.com/gui/file/ddb1d12861ce3119fc5cfc10162408a848630dfd4c22bf81378a7127a881e27d) |
| **REANE Wi-Fi Fix Utility** | `v1.0.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=wifi-fix) | [🐙 ReaneZ/reane-wifi-fix](https://github.com/ReaneZ/reane-wifi-fix) | `CLEAN` · [0/62](https://www.virustotal.com/gui/file/9e55d57965c0bc260bb1b5c45ebdcf835ec097706c61825a0126a9b52c4a7eb8) |
| **REANE MeshDrive Manager** | `v3.1.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=meshdrive-manager) | [🐙 ReaneZ/reane-meshdrive-manager](https://github.com/ReaneZ/reane-meshdrive-manager) | `CLEAN` · [0/61](https://www.virustotal.com/gui/file/bb0167dee3205a6a93e6a9c1b66f1cedc8932e727255d3871a19fe77f8534c7e) |
| **REANE MeshNet Remote Support (Windows)** | `v2.6.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=remote-support-windows) | [🐙 ReaneZ/reane-remote-support](https://github.com/ReaneZ/reane-remote-support) | `CLEAN` · [2/60](https://www.virustotal.com/gui/file/e063de917c658e59a736120648d31fe0e43a1b72a0319cd004627db38d6341e4) |
| **REANE MeshNet Remote Support (Linux)** | `v1.2.0` | `LINUX` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=remote-support-linux) | [🐙 ReaneZ/reane-remote-support](https://github.com/ReaneZ/reane-remote-support) | `CLEAN` · [0/62](https://www.virustotal.com/gui/file/53c3ae15212503689d1daf2da0aa61967307fbe6f042463de8ff16b282c9dcab) |
| **REANE Teleport Zero-Trust Auto Connect** | `v1.8.5` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=teleport-connect) | [🐙 ReaneZ/reane-teleport-connect](https://github.com/ReaneZ/reane-teleport-connect) | `CLEAN` · [0/62](https://www.virustotal.com/gui/file/41880feef81ded914bd40b2d635d7bfbe07788d9b3bf84b1634e21de4425acf8) |

## 🔐 Доверие и проверка подписей
- Все артефакты подписаны сертификатом **REANE Official Release Signer** (Root CA SHA-1: `11E7E4087D771BE3FF4582C8E8045680A966ABDB`).
- Установить корневой сертификат в 1 клик: [trust.reane.com.ua/install](https://trust.reane.com.ua/install/)
- Полная верификация SHA-256 и отчёты AV: [trust.reane.com.ua/releases.html](https://trust.reane.com.ua/releases.html)

## 🔒 Прозрачная Zero-PII телеметрия
Умные лаунчеры ведут анонимный учёт запусков и проверяют обновления (без персональных данных). Для полного отключения задайте `REANE_NO_TELEMETRY=1`.
