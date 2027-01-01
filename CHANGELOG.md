# Better Earth Spirit - Changelog / История обновлений

Русский | English - [README](README.md) | [Гайд (RU)](FEATURES.md) | [Feature Guide (EN)](FEATURES_EN.md) | [Direct Download](https://github.com/Paradox-IQ/better-earth-spirit/releases/latest/download/earth_spirit_pro.lua)

## v1.3.7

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

## v1.3.6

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

## v1.3.5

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

## v1.3.4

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

## v1.3.3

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

## v1.3.2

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

## v1.3.1

### Русский
- Надёжная очередь D + E и защита от лишних камней: подтверждение E по КД или фазе с расходом маны, ограниченный повтор при отказе по исходному камню и общий учёт неподтверждённого D между Q, E и F (без влияния на Побег и срочный Сейв)
- Улучшен бёрст по своему камню (F) и убран спам шагов: F использует реальную дальность по камню и радиус 450 с защитой от повторов, а одинаковые команды движения ближе 40 не дублируются во время прогресса с повтором при застревании
- Добавлена настройка Возврат к комбо (После паузы, И после Стоп, Вручную) и плавный переход из авторазмена в комбо: сохраняется полезный возврат камня без перезажатия, а ручной шаг, HOLD и потеря цели всегда отменяют возврат
- Единый расчёт дальности W с талантом 800 -> 950 без двойного сложения и улучшенные тайминги Aegis / TP / стазиса: снят порог 1650, поддержан видимый мёртвый владелец Aegis, а тайминг E подтверждается перед отметкой срабатывания
- Продление R в режиме Боевые режимы работает в свободные окна Комбо, Откидки, Размена и Сейва; для ручного F добавлен Радиус выбора F (130-400, по умолчанию 200) и запасной выбор в Сначала F без Аганима; убран вражеский Eul / Wind Waker только ради КД W; расширена трассировка приказов и сигналов
- По итогам аудита исправлена отмена возврата при Стоп -> ручной шаг в режиме И после Стоп, сохранение активного бокового шага W и подхода Сейва при дедупликации движения, блокировка второго D до спавна камня, отсев чужих/старых камней при повторе E, освобождение E -> Q при промахе и сохранение W при респавне Aegis

### English
- Reliable D + E queuing and shared pending-stone guard: confirms E via cooldown or phase plus mana spend, bounds refusal retries to the original stone, and shares pending D tracking across Q, E, and F without restricting Escape or urgent Save
- Upgraded own-stone F burst and movement deduplication: F uses live stone cast range and 450 AoE with anti-spam guards, while near-identical move orders within 40u are deduplicated while making progress with bounded stall retries
- Added Resume combo setting (After pause, Also Stop / Escape, Re-press only) and smoother auto-Trade to Combo handoff: keeps useful stone returns without re-pressing, while manual movement, HOLD, and lost targets always cancel resume
- Unified talent-aware W range model (800 -> 950 without double-adding) and upgraded Aegis / TP / stasis timings: removed the 1650 cap, supported visible dead Aegis owners, and required E confirmation before marking a landing fired
- Magnetize Combat modes now refresh during idle windows across Combo, Kick, Trade, and Save; added F aim radius slider (130-400, default 200) and non-Scepter F first fallback; removed enemy Eul / Wind Waker purely for W cooldown; added order/signal ref tracing
- Audit fixes: cancelled combo resume on Stop -> manual move in Also Stop / Escape, preserved active W sidesteps and Save approaches across move dedup, kept pending D lock until stone spawn, filtered pre-existing/enemy/ambiguous stones on E retry, released missed E -> Q handoffs immediately, and preserved timed W on exact Aegis respawn

## v1.3.0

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

## v1.2.1

### Русский
- Добавлена настройка Ручной W в Помощнике ручных кастов (по умолчанию Выкл; доступны По клику и Всегда с D): в режиме По клику выбирает ближайшую дальность 800/1600 (или 950/1900 с талантом), бережёт заряд на середине и усиливает перекат ради врага в точке клика
- При включённом Ручном W исправлены пропуски авто-камня при неизвестном теге приказа, задержке разворота, высоком пинге и без свежего события клавиши; обычный клик движения после старта переката не сбивает постановку D
- Переиспользование камней и защита от двойной траты D работают на всей базовой дистанции переката, включая связки D -> W и ручной или внешний D во время замаха
- Точка авто-камня использует актуальное смещение rolling_offset_distance (150) от фактического старта W, а повторная попытка после занятого D учитывает пинг и не тратит заряд позади валуна
- По итогам аудита убрана блокировка Побега, Комбо и автосейва при отменённом атакой или заблокированном корнями/сайленсом неподтверждённом ручном W, а также сброс отмены Stop при выключенном или неготовом ручном W

### English
- Added Manual W mode under Manual Cast Assist (Off by default; supports By click and Always D): By click picks the closer roll distance 800/1600 (or 950/1900 with the range talent), saves a charge on ties, and boosts for a reachable enemy at the click
- When Manual W is enabled, fixed missed auto-stone drops with unknown order tags, delayed turns, high ping, or stale key timestamps; normal movement clicks after roll windup starts no longer cancel D
- Stone reuse and anti-double-spend now cover the full base roll distance, including quick D -> W sequences and manual or external D casts during windup
- Auto-stone placement uses live rolling_offset_distance (150) from the actual W start position, and d_busy retries respect outgoing ping so a late stone is never wasted behind a launched boulder
- Audit fixes: prevented unconfirmed manual W from blocking Escape, Combo, or Auto-Save after attack-cancel, root, or silence, validated other_d readiness, and stopped disabled or unready manual W presses from clearing Stop cancellation

## v1.2.0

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

## v1.1.0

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

## v1.0.2

### Русский
- Исправлена ошибка записи автообновления на Windows: безопасная замена файла с откатом при сбое
- Исправлена блокировка обновлений из-за оставшегося старого .backup собственного скрипта (чужие файлы по-прежнему защищены)
- Добавлено уточнение причины в debug.log при отказе записи обновления

### English
- Fixed Windows auto-updater write error using safe swap-rename with automatic rollback
- Allowed safely refreshing a stale own-script .backup file while keeping foreign files protected
- Added explicit failure stage logging to debug.log if an update write ever fails

## v1.0.1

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

## v1.0.0

### Русский
- Автовыбор в комбо на 2 кнопки и 5 отдельных режимов (Комбо, Побег, Откидка, Сейв, Размен)
- Адаптивное комбо: Cast Guard в 0.6с замахе W, цепочка контроля, экономия камня и защита от Blade Mail / Chrono / Black Hole
- Умная откидка и похищение (F -> Q на 2000 ед.), сейв союзников (E / Q / F) и сбитие ченнелингов
- Побег на одной кнопке с 5 предметами (Glimmer, Force, Pike, Wind Waker, Eul), отпиныванием блокера и Blink
- Предметы 7.42 и 18 нейтралок, мультирольные метки инвентаря, компактный и учебный HUD
- Встроенное автообновление (6 источников проверки и 4 зеркала загрузки) с защитой от дубликатов

### English
- 2-key Auto-Select Combo plus 5 manual modes (Combo, Escape, Insec, Save, Trade)
- Adaptive combo: 0.6s W Cast Guard, chain CC, stone economy, Blade Mail and Chrono / Black Hole zone safety
- Smart Insec and Aghs kidnap (F -> Q 2000u), ally save (E / Q / F) and channel interrupts
- One-key Escape with 5 defensive items (Glimmer, Force, Pike, Wind Waker, Eul), bodyblocker kick and Blink
- Patch 7.42 items and 18 active neutrals, multi-role inventory badges, Compact/Training HUD
- Built-in auto-updater (6 version sources and 4 download mirrors) with duplicate file protection
