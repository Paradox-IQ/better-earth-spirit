# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.2.0** (`689838` bytes, SHA-256 `0AF439A3C0AD`)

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

## What's New in v1.2.0 / Что нового в v1.2.0

### Русский
- Добавлена настройка Цель комбо (Фиксация по умолчанию): выбранный враг удерживается на время комбо даже при отводе курсора и краткой потере обзора до 0.6с, а после авторазмена доступен безопасный пеший подход
- Добавлена настройка Ручной сейв (Авто, Сначала F, Только F) для отдельной клавиши Сейва с защитой статуи от лишнего перемещения и повторной оценкой посадки после F
- Умный перекат W после Blink: бережёт W в упор, но применяет его для прерывания, погони, продолжения контроля, защиты атакуемого союзника или добивания с учётом силы, резистов, барьеров и приоритета более быстрой тычки
- Улучшен автосейв под Hex и станами: раздельное определение Hex и стана, учёт входящих атак и резкой потери HP и запасной сейв через F с места при недоступной безопасной E
- Обновлён HUD и диагностика: в строке статуса отображаются точные причины ожидания, скрытая цель и повод применения W
- По итогам аудита исправлены блокировка Сейва при коротком стане в режиме Сначала F, продолжение сейва в Авто при сохраняющейся угрозе, ручной вынос статуи после фонового F, учёт замедления атаки / уклонения / Mana Shield / Borrowed Time / Enrage при добивании W

### English
- Added Combo Target mode (Hold by default): locks onto the first enemy across cursor motion and brief 0.6s fog loss, plus safe on-foot approach after automatic Trade
- Added Manual Save mode (Auto, F first, F only) for the dedicated Save key with per-ally statue protection and landing reevaluation after F
- Smarter post-Blink W: saves W at close range unless needed to interrupt, chase, chain control, protect a focused ally, or finish with STR/barrier/resist math and faster lethal right-click priority
- Improved Hex and stun auto-save: separates Hex and stun flags/durations, tracks incoming attacks and burst HP loss, and adds stationary F fallback when safe E is unavailable
- Upgraded HUD and trace diagnostics: displays wait reasons, hidden lock status, and W trigger causes directly in the compact status line
- Audit fixes: prevented short-stun Save lockout in F first, allowed Auto Save continuation under ongoing danger and manual extraction after background F, and hardened finish math against attack slows, evasion/blind, Mana Shield, Borrowed Time, and Enrage
