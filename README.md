# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.3.1** (`788902` bytes, SHA-256 `7A6E52A3FF42`)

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

## What's New in v1.3.1 / Что нового в v1.3.1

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
