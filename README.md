# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.7** (`1029683` bytes, SHA-256 `E9EB3BD3E92A`)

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

## What's New in v1.3.7 / Что нового в v1.3.7

### Русский
- Улучшена откидка к союзнику и выбор Q: разделены адресная дальность Q по герою (150 + бонус), радиус поиска камня рядом и дистанция полета, в Авто добавлена короткая доставка под удар в небольшой драке с сохранением позиций остальных союзников, а в упор при невыгодном перелете скрипт сохраняет Q и продолжает атаку без лишней замены на удар камнем
- Усилено подтверждение откидки и связка с E и Magnetize: между приказом Q и реальным смещением цели действует защита от перебивания продлением R (камень R по возможности смещается в сторону с сохранением охвата даже при большом бонусе дальности), E после пинка срабатывает только после подтвержденного движения цели к точке посадки (учтена краткая перезарядка E и защита от ложного срабатывания по одной мане), а при помехе камня рядом с целью корректно работает снятие Linken's Sphere
- Исправлено похищение через Аганим (F -> Q): сохраняется исходный выбранный адресат, автоматический и ручной F -> Q переживают краткую потерю обзора между F и Q, а срок жизни статуи учитывает время поворота и реальный таймер окаменения вместо преждевременного пропуска
- Доработаны сейвы Q в Хроносфере на пролете: разведены обновление координат, подтверждение W и принятие решения, включена межкадровая проверка контакта Q в том числе при настройке Ручной W = Выкл, поддержаны два перекрывающихся купола, источник ауры тинкера с ранним таймером заморозки (с подсчетом серверных тиков) и сохранение удержания Сейва при кратком развороте игрока
- Переведена трассировка в debug.log: добавлен именной вывод через Logger с автоматическим откатом на Log.Write, строкой сборки в начале сессии и событиями kick_result, q_contact и save_q_result (при выключенной трассировке накладные расходы нулевые), а также снят ранний резерв D для Magnetize после завершения сейва или ускорения W
- По итогам независимого аудита закрыты крайние случаи с nil-координатами курсора, внешним приказом движения unknown, свежестью кэша камней, инициализацией Logger и типографикой документации, обновлены подсказки меню и версия v1.3.7 (маркер kick_22)

### English
- Improved ally kickback and Q targeting: separated unit cast range (150 + bonus), stone pickup radius and flight distance, added short delivery in small Auto fights while preserving nearby teammates' positions, and held Q in close range when a full kick would overshoot instead of falling back to a rock throw
- Hardened kick confirmation with E and Magnetize: protects a pending Q kick from Magnetize refresh interference (shifting refresh stones aside while keeping coverage even with high cast range bonus), triggers follow-up E only after observed target travel toward the landing area (preserving manual kick through brief E cooldown and rejecting mana-only false positives), and pops Linken's Sphere cleanly when a stone sits near the target
- Fixed Aghanim's Scepter kidnap (F -> Q): locks the original selected ally recipient, survives brief vision loss between F and Q in both automatic and manual modes, and accounts for turn time and live petrify duration instead of skipping still-active statues early
- Upgraded mid-roll Chronosphere Q saves: decoupled coordinate updates, W confirmation and decision ticks, enabled inter-frame Q contact checks even with the default Manual W = Off setting, supported overlapping spheres and aura thinker wrappers with early freeze timers (counted per server tick), and preserved held Save across brief local turn moves
- Routed combat trace to debug.log: added named Logger output with automatic Log.Write fallback, session build headers and kick_result, q_contact and save_q_result events (zero overhead when disabled), and released Magnetize D reservation once a crossing roll finishes or boosts
- Independent audit fixes: guarded nil cursor coordinates, external unknown move orders, stone cache freshness, Logger initialization and guide typography, refreshed kick tooltips and bumped release version to v1.3.7 (build marker kick_22)
