# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.3** (`838430` bytes, SHA-256 `1ADB0D9BCB3C`)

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

## What's New in v1.3.3 / Что нового в v1.3.3

### Русский
- Устранён ступор комбо после отказа от W или Blink: герой атакует с учётом дальности и размеров обоих героев или безопасно подходит по свободному пути вне вражеских башен и зон, в Агрессивном стиле при HP от 30% преследует выбранного врага в группе, а повторное нажатие Комбо сразу сбрасывает кэш пути
- Усилено подтверждение W при нулевой задержке каста в Комбо, Откидке и Побеге (свежий модификатор W и связка расхода маны с КД, голый КД не тратит D): повторный W в Побеге получает свою проверку, обновляет точку старта до замаха, использует камень на всей базовой дальности и может тратить последний заряд
- Обновлены сейвы в Chronosphere: у края купола в режиме Авто приоритет у безопасного пинка Q перед F, удерживаемая клавиша Сейв в Авто может пройти W через вражескую сферу со стартовым камнем и пнуть союзника Q на ходу (пинок Q работает и на ручном W в Сейве и фоновом автосейве, Ручной W остаётся Выкл), автосейв спасает второго союзника без перезаписи защиты первого, а E защищён на статуе внутри купола и Black Hole
- Добавлены сейвы от Reverse Polarity и Skewer Магнуса (реальный стан, известный таймер, видимый вражеский Магнус рядом, выборки движения Skewer, прогноз дальности и безопасная посадка E; одно замедление игнорируется) и ограничены повторный W и дубль D на границе 0.40с по тому же каналу Black Hole
- Из Настроек панели удалены кнопка, окно и история Последняя попытка: живые подсказки HUD и трассировка в debug.log сохранены, все бинды и боевые настройки остаются без изменений
- По итогам аудита добавлены проверка и очистка ручного W для save_cross, исправлен ранний выход по Магнусу для сейва из зон и таунтов, стабилизирован расчёт скорости Skewer, учтены реальный таймер заморозки и полное окно подтверждения W при проходе через купол, разрешён Q по RP в корнях, защищён активный щит F при автосейве двух союзников и отложены мгновенные баффы до подтверждения W

### English
- Fixed combo stalls after a rejected W or Blink: attacks within unified melee reach (range bonus and both hulls) or approaches along a clear path outside hostile towers and zones, pursues the locked enemy when outnumbered at 30%+ HP in Aggressive style, and clears the path cache on Combo re-press
- Hardened zero-cast-point W confirmation across Combo, Insec, and Escape (fresh own W modifier and mana+cooldown edges, raw cooldown never spends D): repeated Escape W gets its own confirmation, refreshes origin before windup, reuses stones along full base range, and may spend the last charge
- Upgraded Chronosphere saves: edge Q takes priority over F in Auto, dedicated Save in Auto can roll W through an enemy sphere with a starter stone and kick mid-roll (manual W mid-roll Q works in Save and Auto-Save while Manual W stays Off), two-ally auto-save protects both allies, and E stays guarded on statues inside Chrono or Black Hole
- Added Magnus RP and Skewer saves (active stun, known timer, visible nearby Magnus, Skewer velocity sampling, projected Grip range, and safe landing; slow tail ignored) plus duplicate W and 0.40s boundary duplicate D caps on the same Black Hole channel
- Removed the Last attempt button, popup window, and attempt history from Panel Settings while keeping live HUD hints and debug.log tracing; all keybinds and combat settings remain intact
- Audit fixes: validated and cleared manual W state for save_cross, restricted early Magnus exit to long_control so field/taunt saves work, stabilized Skewer velocity sampling, enforced actual Chrono freeze expiry and full W confirm window on crossing rolls, allowed Q on rooted RP allies, preserved active F shields during two-ally auto-save, and deferred immediate buffs until W confirms
