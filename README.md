# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.0** (`756810` bytes, SHA-256 `18D3EB49B6ED`)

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

## What's New in v1.3.0 / Что нового в v1.3.0

### Русский
- Добавлен выбор Стиль игры в Настройках комбо (Агрессивный по умолчанию, Адаптивный, Осторожный): управляет резервом камней, осторожностью входа, бюджетом маны и дальностью погони без замедления старта
- Ускорен старт комбо и переходы между кастами: досрочное снятие ожидания после подтверждения Q/E/R и предметов, уступка серийных анонимных кликов движения в зажатом комбо с сохранением защиты Dodger/Synergy, ожидание реального камня после D и диагностика combo_start / combo_w_start
- Улучшены траектория переката W и фокус Magnetize (R): точный порядок первого контакта, смещённый луч и безопасный боковой шаг в обход блокера, а R и AoE-предметы теперь ждут попадания основной цели в радиус
- Расширена поддержка предметов 7.42 (35 боевых, 18 нейтральных, 9 побега): добавлены Abyssal Blade (с контролем BKB/прерываний и защитой от двойного стана), Diffusal Blade, Harpoon (выкл по умолчанию), Phase Boots, Disperser для погони, а в Побег добавлены Shadow Blade, Silver Edge, Phase Boots и опциональный Ghost Scepter
- Доработаны сейв в Дуэли и Побег: подбор альтернативных углов Q, пинок дуэлянта от союзника и допуск 200 для Сначала F без Аганима; в Побеге улучшены трекинг урона и снарядов, перезажатие Wind Waker и боковой обход камня под Q
- По итогам аудита исправлены приоритет и соблюдение настроек прерываний для Abyssal Blade, активация Phase Boots в Побеге при низком HP, экономия Wind Waker на высоком HP при одиночной тычке, распознавание ближнего боя после смены формы и статус отключённой Линки в HUD

### English
- Added Play style selector in Combo Settings (Aggressive default, Adaptive, Cautious): tunes stone reserve, entry caution, mana budgeting, and chase range without adding input delay
- Faster combo startup and transitions: early wait release upon confirmed Q/E/R and item casts, quick yield for anonymous unknown movement bursts while preserving Dodger/Synergy protection, pending-stone waits after D, and combo_start / combo_w_start diagnostics
- Upgraded W trajectory and Magnetize (R) focus: exact first-contact ordering, offset roll rays, and safe sidesteps around blockers, while R and AoE items wait for the locked target to enter radius
- Expanded Patch 7.42 item support (35 combat, 18 neutral, 9 escape): added Abyssal Blade (BKB-piercing/interrupt logic and anti-overlap control guard), Diffusal Blade, Harpoon (off by default), Phase Boots, chase Disperser, plus Escape Shadow Blade, Silver Edge, Phase Boots, and optional Ghost Scepter
- Improved Duel saves and Escape: alternate Q angles, enemy duelist kicks, and 200u F first cursor tolerance without Scepter; upgraded Escape damage/projectile tracking, Wind Waker re-press steering, and sidestep Q around stones
- Audit fixes: respected interrupt toggles and priority pricing for Abyssal Blade, added low-HP Phase Boots fallback in Escape, prevented high-HP Wind Waker waste on stray shots, fixed melee form-switcher threat detection, and fixed disabled-Linken HUD status on multi-role slots
