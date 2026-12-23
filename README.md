# Tapegram — releases

Public downloads and update metadata for **Tapegram**, a desktop music player for your Telegram channels.
The source code is private; this repository holds only what is distributed.

- **Download:** the newest version is on the [Releases](../../releases/latest) page (`Tapegram_<version>_aarch64.dmg`, macOS 15 or later, Apple silicon).
- **Intel Macs:** `Tapegram_1.0.3_x86_64.dmg` on the [1.0.3 release](../../releases/tag/v1.0.3) page, macOS 14 or later. Not yet tested on macOS 14 or on a physical Intel Mac.
- **Updates:** Tapegram checks `releases/latest/download/latest.json` here by itself, about every three hours, and installs
  signed updates. No GitHub account, token or sign-in is needed, and the app sends nothing but the request for that file.
- **What changed:** [CHANGELOG.md](CHANGELOG.md), and *Settings → About → Update history* in the app.

## Загрузка (русский)

Новая версия — на странице [Releases](../../releases/latest). Tapegram сам проверяет обновления здесь примерно раз в три часа
и устанавливает только подписанные пакеты. Аккаунт GitHub, токен или вход не нужны.

## Integrity

Every update package is signed with the Tapegram update key (minisign, see [SECURITY.md](SECURITY.md)). The app refuses a
package whose signature, or the version bound into it, does not match. macOS builds are additionally signed with an Apple
Developer ID and notarized.
