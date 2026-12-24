# Водоеми БГ – данни за язовирите

`dams.json` – запълненост на 52-та комплексни и значими язовира в България,
взета автоматично от **Ежедневния бюлетин за състоянието на водите** на
[МОСВ](https://www.moew.government.bg/bg/prescentur/byuletini-na-nkc-kum-mosv/vodi/) (данните са към 8 ч. на деня).

Ползва се от Android приложението „Водоеми БГ“:
`https://raw.githubusercontent.com/icaka0710-creator/vodoemibg-data/main/dams.json`

Обновява се от GitHub Actions всеки час през деня (`.github/workflows/update.yml`),
записва се само при нов бюлетин. История – последните 60 бюлетина за всеки язовир.

Полета: `pct` – % от общия обем, `usefulPct` – % от полезния обем, `availableMm3` /
`totalMm3` – млн. м³, `inflow` / `outflow` – м³/сек, `trend` – up / down / steady / overflow.

## Нова версия на приложението

`app-version.json` – последната пусната версия на „Водоеми БГ“ (`version`, `code`, `url` към APK файла
в [Releases](https://github.com/icaka0710-creator/vodoemibg-data/releases)). Приложението, инсталирано
от APK файл, го проверява на няколко часа и показва „🆕 Има нова версия“. Обновява се с
`node tools/publish-public.mjs X.Y.Z` от хранилището на приложението.

**Последната версия за изтегляне:** https://github.com/icaka0710-creator/vodoemibg-data/releases/latest
