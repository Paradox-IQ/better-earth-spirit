# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.1.0** (`650315` bytes, SHA-256 `2ABBB76C8DC3`)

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

## What's New in v1.1.0 / Что нового в v1.1.0

### Русский
- Умный сейв от Meat Hook (включая украденный): мгновенная реакция на хук, прогноз вытягивания с учётом пинга и скорости и отмена E, если цель ушла за дальность
- Расширенный автосейв через E: спасение из долгих станов и хексов, провокаций (Axe, Huskar) и опасных вражеских зон (Static Storm, Smoke Screen, Midnight Pulse, Acid Spray, Nethertoxin, Firestorm, Freezing Field, аура Doom) с защитой от сдвига при Rupture / Cursed Crown / Winter's Curse
- Улучшен сейв в Duel и захватах (Dismember, Pulverize, Fiend's Grip, Shackles): приоритет Q и Aghs F в Дуэли, запрет E на дуэлянта, добавлены настройки Blink для сейва и Перекат W для сейва
- Надёжное прерывание захватов в движении: асинхронный D -> E по подтверждённому камню без лишних W/Q вдогонку и мягкий возврат клика движения после замаха E
- Усилена защита от лишнего W после Blink (включая ручной Blink): сдерживание переката сохраняется при повторном нажатии Комбо, пока та же цель рядом
- Уточнён расчёт дальности E с Aghanim's Shard, исправлен сброс надзора сейва от Power Treads и неигровых приказов, а также фолбэк на Q/F/подход при ручном Сейве

### English
- Smart Meat Hook rescue (including stolen Hook): immediate hook trigger, speed/ping projection, and active E cancel when a missed hook leaves range
- Expanded E auto-save: extracts allies from long stuns/hexes, taunts (Axe, Huskar), and active hostile fields (Static Storm, Smoke Screen, Midnight Pulse, Acid Spray, Nethertoxin, Firestorm, Freezing Field, Doom aura) while blocking unsafe moves under Rupture / Cursed Crown / Winter's Curse
- Improved Duel and channel-grab saves (Dismember, Pulverize, Fiend's Grip, Shackles): Q and Aghs F priority in Duel, strict E block on duelists, plus new Blink to save and Roll to save toggles
- Reliable channel interrupts while moving: confirmed-stone async D -> E without wasted follow-up W/Q and smooth ground-move resume after E windup
- Stronger post-Blink W restraint (including manual Blink): persists across Combo re-presses while the same target stays close
- Refined Aghanim's Shard E range math, protected save watch and queued ground move from Power Treads / non-action orders, and enabled manual Save Q/F/approach fallbacks when E is unavailable
