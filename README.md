# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.0.1** (`563461` bytes, SHA-256 `C5466690ABF0`)

---

## Download / Скачать

- **Direct Download (Latest):** [`earth_spirit_pro.lua`](https://github.com/Paradox-IQ/better-earth-spirit/releases/latest/download/earth_spirit_pro.lua)
- **Changelog / История обновлений:** [`CHANGELOG.md` (RU + EN)](CHANGELOG.md)
- **Feature Guide / Описание функций:** [English (`FEATURES_EN.md`)](FEATURES_EN.md) | [Русский (`FEATURES.md`)](FEATURES.md)
- **Raw Mirror Fallback:** [`earth_spirit_pro.lua` (raw)](https://raw.githubusercontent.com/Paradox-IQ/better-earth-spirit/main/earth_spirit_pro.lua)

---

## Quick Start / Быстрый старт

- **Menu / Меню:** `Heroes -> Hero List -> Earth Spirit Pro` (3 вкладки: **Основные настройки**, **Настройки комбо**, **Настройки панели** / **Main Settings**, **Combo Settings**, **Panel Settings**).
- **RU:** Обязательно **отключите встроенный скрипт Earth Spirit** в Umbrella, чтобы не было конфликтов приказов.
- **EN:** Make sure to **disable Umbrella's built-in Earth Spirit script** to avoid order conflicts.
- **RU:** Встроенный `General -> Kill Stealer` может перебивать касты или тратить тот же предмет на снятие Linken's Sphere. При конфликтах выключайте главный `Enable` в `General -> Kill Stealer` на время матча.
- **EN:** Built-in `General -> Kill Stealer` may interrupt casts or spend the same Linken's breaker. If conflicts occur, disable the main `Enable` toggle in `General -> Kill Stealer` during matches.

---

## What's New in v1.0.1 / Что нового в v1.0.1

### Русский
- В Авто Комбо оставляет врага рядом с командой и предпочитает доступный перекат входу через Blink
- Пинок к союзнику учитывает дальность Q и Аганима. Авто больше не тратит F ради башни
- Переработано меню Настройки предметов в стиле оригинальной Umbrella: 4 аккуратных раздела (Использование предметов, Командные предметы, Условия предметов, Сбитие Линки)
- Боевые и нейтральные предметы 7.42 разложены по 5 раскрытым категориям (Важные, Полу-важные, Другие, Дополнительные, Нейтральные) с синхронизацией меток инвентаря
- Добавлены настройки командных предметов (Pipe, Crimson Guard, Mekansm / Guardian Greaves, Boots of Bearing, Shiva's Guard) и порог HP для Blade Mail
- Добавлена поддержка Mekansm, Guardian Greaves (включая снятие корней при побеге) и Boots of Bearing

### English
- Auto keeps targets near teammates and favors a clear Roll over Blink when allies are close
- Combo compares regular and Scepter kicks to allies. Auto saves F when only a tower is available
- Redesigned Items Settings menu in native Umbrella style: 4 clean sections (Items Usage, Team Items, Items Conditions, Linken Breaker)
- Grouped Patch 7.42 combat and neutral items into 5 expanded categories (Important, Semi-important, Other, Additional, Neutral) synced with inventory badges
- Added Team Items thresholds (Pipe, Crimson Guard, Mekansm / Guardian Greaves, Boots of Bearing, Shiva's Guard) and Blade Mail HP slider
- Added support for Mekansm, Guardian Greaves (including root dispel during Escape) and Boots of Bearing
