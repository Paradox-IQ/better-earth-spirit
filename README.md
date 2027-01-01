# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.6** (`992915` bytes, SHA-256 `F5AB375959E8`)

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

## What's New in v1.3.6 / Что нового в v1.3.6

### Русский
- Усилен ручной W и выход из Хроносферы: защита от короткого переката в активный купол ставит один D для свободного длинного выхода при любом положении настроек ручной помощи (включая Выкл и появление купола в движении), распознает подтверждение W с нулевым замахом по связке расхода маны, КД и раннего root, поддерживает запасной путь через ЛКМ, переиспользует камень на пути и избегает дублей D
- Доработаны сейвы в Хроносфере и при нескольких угрозах: защищена пауза между замахом и стартом W от преждевременного фонового F, добавлен выбор прямого или бокового пинка Q (до 120 градусов) в полете с проверкой источника центра купола и не более одного принятого сейва за проход, исключен поздний F на остаточной заморозке после окончания купола или удаления частицы, а при трех и более союзниках автосейв умеет одним быстрым прерыванием Black Hole спасать сразу двоих
- Улучшены ввод, откидка, E и Magnetize: повторное нажатие Комбо или Сейва распознается даже между тиками (приоритет STOP/HOLD и ручного движения сохранен), откидка Q проверяет адресный пинок героя и короткий шаг при помехе камня или крипа, E учитывает уже отправленный приказ при переходе из тайминга в Комбо без повторного D по молчанию сервера, а Magnetize разделяет расход камня и продление по каждой цели
- Усилена геометрия тимфайтов: адаптивный Blink с готовой R ищет точку с большим охватом без потери основной цели и роста риска, Q корректирует угол вокруг активного Blade Mail с проверкой остатка собственной BKB до контакта (для R также до первого тика урона), а E по стоящей цели в режиме экономии может совместить один камень с продлением R на соседе
- Уточнена логика предметов и интерфейса: учтены 15 групп общей перезарядки (включая Force/Pike/Caduceus и Urn/Vessel/Distiller), обновлена работа Bloodslinger, Caduceus, Crozier и Drum без вмешательства в штатный Power Treads, усилена защита от частичного чтения настроек и отката пресета ролей, а жесты меток инвентаря отменяются при смене героя, слота, языка или масштаба
- Обновлены диагностика и сборка: добавлены компактные причины выбора и пропуска для ручного W и прохода через Хроносферу в трассировке, защита замера скорости от одинаковых координат и скачков после остановки, подпись фактического перехвата W в учебном HUD, обновлены описания функций и версия v1.3.6 (маркер chrono_20)

### English
- Strengthened manual W and Chronosphere exit: short-roll protection places one D for a clear long exit regardless of manual assist switches (including Off and spheres appearing mid-roll), confirms zero-cast-point W via paired mana spend, cooldown and early root, supports an LMB aim-click fallback, reuses stones on the path and prevents duplicate D casts
- Refined Chronosphere and multi-threat saves: protects the gap between W windup and launch from premature background F, evaluates direct and lateral mid-roll Q exits (up to 120 degrees) from verified sphere centers with at most one accepted save per pass, blocks late F on lingering freeze after sphere expiry or particle destruction, and lets auto-save free two allies with one fast Black Hole interrupt when three or more candidates compete
- Improved input handling, kickback, E and Magnetize: detects rapid Combo or Save re-presses between ticks while keeping STOP/HOLD and manual move priority, checks direct hero Q kicks and short alignment steps when stones or creeps interfere, respects pending E orders when transitioning from timings into Combo without duplicating D on server silence, and separates stone spend from per-target Magnetize refresh observations
- Enhanced teamfight geometry: adaptive Blink with R ready evaluates higher-coverage landings without losing the primary target or raising assessed risk, Q adjusts around active Blade Mail while verifying own BKB duration through impact (and through the first damage tick for R), and Grip on a stationary target in economy mode can share one stone to refresh R on a nearby enemy
- Refined items and UI safeguards: covers 15 shared cooldown groups (including Force/Pike/Caduceus and Urn/Vessel/Distiller), refines Bloodslinger, Caduceus, Crozier and Drum without interfering with native Power Treads, protects preset saves and restores against partial reads or failed writes, and cancels inventory badge gestures on hero, slot, language or scale changes
- Updated diagnostics and release build: adds throttled selection and skip reasons for manual W and Chronosphere crossing in combat trace, guards velocity sampling against duplicate positions and post-stop jumps, distinguishes actual W intercepts in Training HUD, updates feature guides and bumps version to v1.3.6 (build marker chrono_20)
