# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.2** (`807808` bytes, SHA-256 `4BEE687A4B18`)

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

## What's New in v1.3.2 / Что нового в v1.3.2

### Русский
- Исправлена постановка камня D на дальнем перекате W в Комбо и Откидке: ожидание реальной фазы или модификатора W с учётом разворота, задержки сети и частоты тиков (голый КД W больше не тратит заряд)
- Обновлена работа настройки Поздний камень в W: при включении адаптирует момент постановки под дальность и пинг (с запасом от 300 мс на дальнем входе), при выключении ставит камень при первом подтверждении W; камень на пути и ручной D переиспользуются без дубля, при отказе API выполняется один повтор
- Динамическое усиление короткого W при отходе врага по линии с проверкой резерва, опасных зон, башни и препятствий; обновление списка героев между серверными тиками, отмена старого D при переключении на Сейв или Побег и защита от переноса запоздалого сигнала W на другого врага
- Режим цели комбо Адаптивно выбран по умолчанию (0 = Адаптивно, 1 = За курсором, 2 = Фиксация): удерживает живую цель, а после её подтверждённой видимой смерти автоматически переключается на ближайшего подходящего врага у курсора без отпускания клавиши Комбо (туман до 0.6с цель не меняет)
- При смене цели после убийства сбрасываются старые атаки, размен и откидка, а новая атака ждёт завершения текущего переката и подтверждения E; в HUD добавлена подсказка Наведи на следующего, настройка Ручной W осталась выключена по умолчанию
- По итогам аудита добавлена проверка опасных зон и блокеров до усиления короткого W (без лишнего STOP при выключенном Cast Guard), уточнён расчёт времени контакта, защищён нулевой вектор направления в sync_roll_start, сохранено ожидание следующей цели после краткого чата или Сейва в Возврате к комбо и очищена типографика гайда

### English
- Fixed Stone Remnant (D) placement on long W rolls in Combo and Insec: waits for confirmed W windup phase or roll modifier accounting for turn time, network latency, and tick rate (raw W cooldown alone never spends a stone)
- Upgraded Late Stone in Roll: when enabled, adapts drop timing to distance and latency (leaving at least 300ms margin on long entries); when disabled, places on first W confirmation; reuses path and manual D stones without duplicates and retries once on API refusal
- Dynamic short-W extension when a target retreats along the roll line with reserve, hazard zone, tower, and blocker checks; refreshes heroes between server ticks, cancels pending offensive D when switching to Save or Escape, and prevents stale W signals from boosting a new axis
- Combo target now defaults to Adaptive (0 = Adaptive, 1 = Cursor, 2 = Hold): stays locked while the enemy is alive, then switches on confirmed visible death to the closest eligible enemy near cursor while holding Combo (0.6s fog does not retarget)
- Post-kill transitions clear stale attacks, Trade, and Insec state and wait for active rolls, casts, and E confirmations before starting the next engagement; added Aim at next enemy HUD hint while keeping Manual W Off by default
- Audit fixes: validated hazard zones and bodyblockers before extending a short W (preventing spurious STOP with Cast Guard off), refined extended roll contact timing, guarded zero-length roll direction in sync_roll_start, preserved post-kill next-target waiting across brief chat or Save in Resume combo, and cleaned guide typography
