# Better Earth Spirit (`Earth Spirit Pro`)

Better Earth Spirit (Earth Spirit Pro, патч 7.42) для Umbrella (Dota 2): автовыбор в комбо на 2 кнопки, адаптивное комбо с Cast Guard и экономией камней, защита от Blade Mail / Chrono / Black Hole, умный Insec и похищение F -> Q, сейв союзника, побег с 5 предметами, 18 нейтралок 7.42, мультирольные метки инвентаря и автообновление. Ранняя супербета: в реальных матчах не проверялось.

Better Earth Spirit (Earth Spirit Pro, Patch 7.42) for Umbrella Dota 2: 2-key Auto-Select Combo, adaptive combo with W Cast Guard and stone economy, Blade Mail / Chrono / Black Hole guards, smart Insec and Aghs kidnap (F -> Q), ally save, 5-item one-key Escape, 18 active neutrals, multi-role inventory badges, and 6-source auto-updater. Early super-beta: untested in real matches.

Latest Version: **v1.2.1** (`701514` bytes, SHA-256 `1C5086B5CE70`)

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

## What's New in v1.2.1 / Что нового в v1.2.1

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
