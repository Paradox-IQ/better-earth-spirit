# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.4** (`860509` bytes, SHA-256 `7EC18AA03018`)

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

## What's New in v1.3.4 / Что нового в v1.3.4

### Русский
- Усилены сейвы союзников: детерминированный приоритет одновременных угроз (Black Hole, Scythe, Duel, Lasso, Chrono, Curse и захваты), выбор Hex/Eul/Abyssal против Enigma без траты F (при движении остаётся E), учёт Q у края купола при активном щите F на другом союзнике, раздельный трекинг неподтверждённого F для каждого союзника, снятие ложного duel_over для новой угрозы и защита от позднего F в истекающей Дуэли или Хроносфере
- Улучшены комбо, размен и откидка: выход из ступора Trade при потере или смене цели по курсору, быстрый сброс неподтверждённого пинка Q, независимое продление R при паузе фокуса, обход оси ручного переката W при постановке R и поддержка троек и бонуса радиуса AoE в Magnetize
- Повышена надёжность Побега и ручного W: сохранение безопасного короткого переката 800 вместо STOP при появлении зоны на 1450, пассивная страховка камня D при позднем подтверждении W без блокировки предметов, учёт флага use_rock в issue_order, повтор W через купол при неподтверждённом касте и сброс зависшего manual_roll от неизвестного STOP и по таймауту 0.85с
- Уточнены предметы, синхронизация и механики: лечение команды Mekansm/Greaves работает даже при noheal на себе (плюс корректные ключи радиуса Pipe/Greaves), добавлено развеивание Satanic, разделены правила внешнего Force/Pike/Eul/Wind Waker (вражеский Pike учитывает толчок назад), унифицирован учёт бонусной дальности атаки и разрешён сейв Q/F при корнях под RP
- Улучшены HUD и диагностика: корректная ширина и подсказки активных ролей и независимых Blink/Distiller на метках инвентаря, сброс залипшего жеста мыши после пропущенного KEY_UP, актуальные подсказки резерва камней, обновлённый маркер сборки reliability_15 и версия v1.3.4 в панели обновлений

### English
- Hardened ally saves: deterministic priority across simultaneous threats (Black Hole, Scythe, Duel, Lasso, Chrono, Curse and grabs), Hex/Eul/Abyssal interrupts on Enigma without wasting F (E-only while moving), edge Chrono Q under cursor while an F shield protects another ally, per-ally pending F tracking, clearing false duel_over blocks on new threats, and skipping late F at expiring Duel or Chrono
- Improved Combo, Trade and Kickback: clean Trade recovery when a cursor target disappears or switches, faster recovery from unconfirmed auto-kick Q, independent R refreshes during focus pause, manual W roll ray filtering for R stones, and 3-target centroid/intersection plus AoE-bonus Magnetize geometry
- Increased Escape and manual W reliability: downgrades unsafe long Escape W to short 800 without STOP or D waste when a zone appears at 1450, adds passive late D placement after unconfirmed Escape W without blocking items, respects planner use_rock in issue_order, allows bounded retry on unconfirmed Chrono-crossing W, and clears stale manual_roll on unknown STOP and 0.85s idle TTL
- Refined items, external sync and mechanics: Mekansm/Greaves heal wounded allies even when self has noheal (with accurate Pipe/Greaves radius keys), added Satanic dispel, split external Force/Pike/Eul/Wind Waker rules (enemy Pike still tracks self push), unified attack range bonus across combat and save checks, and allowed Q/F save on rooted RP allies
- Updated HUD and diagnostics: fixed badge width and active/independent role hover tooltips (Blink/Distiller), cleared lingering mouse press state after missed KEY_UP, updated stone reserve tooltips, switched build trace marker to reliability_15, and updated the updater label to v1.3.4
