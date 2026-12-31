# 🛡️ REANE Ecosystem — Open-Source Utilities & Signed Scripts

[![REANE Trust Center](https://img.shields.io/badge/REANE_Trust-Releases_Center-0ea5e9?style=for-the-badge)](https://trust.reane.com.ua/releases.html)
[![Authenticode](https://img.shields.io/badge/Signed-Authenticode_%2B_TSA-10b981?style=for-the-badge)](https://trust.reane.com.ua/install/)
[![License: MIT](https://img.shields.io/badge/License-MIT-818cf8?style=for-the-badge)](./LICENSE)

Официальный индекс открытых утилит и подписанных скриптов **REANE Ecosystem** (бесплатная лицензия **MIT**). Все утилиты поставляются готовыми подписанными ZIP-комплектами с умными `.cmd`/`.sh` запускачами (работают на любом ПК Windows/Linux без ошибок ExecutionPolicy), отчётами **ClamAV Enterprise** + **VirusTotal v3** и резервными зеркалами на GitHub Releases.

## 📦 Каталог утилит

| Утилита | Версия | Платформа | REANE Trust (Паспорт & ZIP) | Репозиторий GitHub | ClamAV · VirusTotal |
|---|---|---|---|---|---|
| **REANE CleanMode (Режим очистки)** | `v1.0.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=cleanmode) | [🐙 ReaneZ/reane-cleanmode](https://github.com/ReaneZ/reane-cleanmode) | `CLEAN` · [1/70](https://www.virustotal.com/gui/file/cbb1655763a5669db7a03b3ba3290246170c28488a7dce86723535a91f55ef86) |
| **REANE Android-Doctor** | `v1.0.1` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=android-doctor) | [🐙 ReaneZ/reane-android-doctor](https://github.com/ReaneZ/reane-android-doctor) | `CLEAN` · [0/63](https://www.virustotal.com/gui/file/873b26de445ed0c7873fa26b85566bf87348eceaa31caf9f0ec755a5df1660e2) |
| **REANE Wi-Fi Fix Utility** | `v1.0.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=wifi-fix) | [🐙 ReaneZ/reane-wifi-fix](https://github.com/ReaneZ/reane-wifi-fix) | `CLEAN` · [0/62](https://www.virustotal.com/gui/file/0367173e7aee53befb060e84ef6c64d2e57884b61ed9390d6caf12c8150954a3) |
| **REANE MeshDrive Manager** | `v3.1.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=meshdrive-manager) | [🐙 ReaneZ/reane-meshdrive-manager](https://github.com/ReaneZ/reane-meshdrive-manager) | `CLEAN` · [0/62](https://www.virustotal.com/gui/file/992c04c48efe3433861dce59d631b0e490f9bb88e5e8aa3eb5fb31d044e10975) |
| **REANE MeshNet Remote Support (Windows)** | `v2.6.0` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=remote-support-windows) | [🐙 ReaneZ/reane-remote-support](https://github.com/ReaneZ/reane-remote-support) | `CLEAN` · [2/60](https://www.virustotal.com/gui/file/e063de917c658e59a736120648d31fe0e43a1b72a0319cd004627db38d6341e4) |
| **REANE MeshNet Remote Support (Linux)** | `v1.2.0` | `LINUX` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=remote-support-linux) | [🐙 ReaneZ/reane-remote-support](https://github.com/ReaneZ/reane-remote-support) | `CLEAN` · [0/62](https://www.virustotal.com/gui/file/53c3ae15212503689d1daf2da0aa61967307fbe6f042463de8ff16b282c9dcab) |
| **REANE Teleport Zero-Trust Auto Connect** | `v1.8.5` | `WINDOWS` | [⬇️ ZIP (Trust)](https://trust.reane.com.ua/releases.html?app=teleport-connect) | [🐙 ReaneZ/reane-teleport-connect](https://github.com/ReaneZ/reane-teleport-connect) | `CLEAN` · [0/72](https://www.virustotal.com/gui/file/eab6287a4cea53b92a9781075f623c83e19b72e1f6fb39cceb6f1462c7cdfcf7) |

## 🔐 Доверие и проверка подписей
- Все артефакты подписаны сертификатом **REANE Official Release Signer** (Root CA SHA-1: `11E7E4087D771BE3FF4582C8E8045680A966ABDB`).
- Установить корневой сертификат в 1 клик: [trust.reane.com.ua/install](https://trust.reane.com.ua/install/)
- Полная верификация SHA-256 и отчёты AV: [trust.reane.com.ua/releases.html](https://trust.reane.com.ua/releases.html)

## 🔒 Прозрачная Zero-PII телеметрия
Умные лаунчеры ведут анонимный учёт запусков и проверяют обновления (без персональных данных). Для полного отключения задайте `REANE_NO_TELEMETRY=1`.
