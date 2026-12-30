# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.5** (`903117` bytes, SHA-256 `63D1040D141E`)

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

## What's New in v1.3.5 / Что нового в v1.3.5

### Русский
- Закреплено право игрока на отмену и безопасность карточки обновления: ручной STOP отменяет конкретные удерживаемые клавиши до их физического отпускания (чат и младшие бинды не воскрешают Сейв или Побег, приоритетный свежий бинд и возврат Комбо И после Стоп сохранены), единая отмена событий Aegis/Eul переживает удаление частицы, а карточка обновления срабатывает только по полному клику DOWN -> UP на одной кнопке (включая главное меню)
- Усилены W, Побег и проход через Chronosphere: чужой неочередной W по другой оси снимает старые D/STOP/Q, поздний камень D в Побеге переживает временную занятость/0 зарядов и учитывает фактический старт MOD_ROLL, проход через купол сохраняет Q при задержке сигнала и не сжимает окно ожидания без STOP, ограничитель шага больше не задерживает защитные предметы Побега (включая Wind Waker, Eul, Glimmer, Blink и Ghost) с немедленным пробуждением от снарядов, добавлен безопасный короткий перекат при лишнем заряде и точный 2-сегментный прогноз движения для повторной проверки Побега
- Улучшены сейвы нескольких угроз: локальное ожидание прерывания Black Hole предотвращает лишний F сразу после Hex без заморозки других союзников и реакции на BKB, активный щит F на первом союзнике больше не скрывает стационарное прерывание ради второго, исправлен приоритет при одновременных Duel и Black Hole (даже при F на КД), а автосейв детерминированно сравнивает доступность мгновенного прерывания при равенстве срочности и HP
- Исправлены Комбо, Размен, E/Q/R и предметы: убраны ложные подтверждения пинка Q от шага 35u или маны W, исправлен сброс старой цели в режиме За курсором после Размена и Откидки, оборванный туманом Размен не блокирует продление R, E использует 2-сегментный прогноз относительного движения (и знаковый интервал с переиспользованием свободного камня в таймингах Aegis/TP), Magnetize проверяет пары не-срочных целей и боковые точки вне луча ручного W, E-Blade пропускается при летальном Dagon с учётом магических барьеров и сейвов, улучшена трассировка и защита от повтора расходников с зарядами
- Улучшены интерфейс, пресеты и FPS: добавлен кэш нейтрального слота (с мгновенным сбросом по событию инвентаря), подсказки включённых нейтральных предметов и независимых ролей Blink/Distiller/Escape-диспела, стадии W (замах/движение/перехват/не начался) на панели биндов, привязка попытки и режима в трассировке, строгая проверка и откат профиля при ошибке восстановления, латентная правка дистанции Q по BKB и маркер сборки control_16

### English
- Hardened manual cancellation and update card safety: STOP cancels the specific physically held binds until released (chat and lower-priority binds cannot revive Save or Escape while fresh higher-priority binds and Combo Resume after Stop stay intact), unified Aegis/Eul cancellation survives particle removal, and update card buttons only fire on a matching DOWN -> UP click on the same button (including the main menu)
- Strengthened W, Escape and Chronosphere crossing: superseding non-queued W on another axis clears stale D/STOP/Q rights, late Escape D survives temporary busy/CC/0-charge windows and follows actual MOD_ROLL start, Chrono crossing keeps Q on delayed start without shrinking the confirm window absent STOP, Escape move throttle no longer delays defensive items (Wind Waker, Eul, Glimmer, Blink, Ghost) and projectiles wake OnUpdate immediately, safe short Escape W is checked when holding charges, and Escape re-checks use 2-segment relative motion
- Improved multi-threat ally saves: local Black Hole interrupt tracking stops redundant F right after Hex without freezing other allies or BKB reactions, an active F shield on ally A no longer blocks stationary interrupts for ally B, simultaneous Duel + Black Hole prioritizes breaking Enigma even with F on cooldown, and auto-save deterministically breaks urgency/HP ties by available instant interrupts
- Fixed Combo, Trade, E/Q/R and items: removed false Q kick confirmations from 35u sidesteps or W mana cost, fixed stale target lock in Cursor mode after Trade/Insec, fog-aborted Trade no longer blocks R refreshes, E uses 2-segment relative motion (plus signed timing intervals and unambiguous free-stone reuse on Aegis/TP), Magnetize checks non-urgent pair midpoints and off-ray manual W projections, E-Blade is skipped when Dagon is already lethal including magic barriers and saves, and consumable charge tracking/family locks are tightened
- Improved HUD, presets and FPS: added neutral slot caching (invalidated on inventory updates), hover tooltips for active neutrals and independent Blink/Distiller/Escape-dispel roles, live W stages (windup/rolling/intercept/not started) on the Keybinds Panel, original attempt/mode fields in trace signals, strict preset validation with rollback on restore error, latent BKB edge formula fix in Q planning, and build trace marker control_16
