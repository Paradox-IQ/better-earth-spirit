# Better Earth Spirit (`earth_spirit_pro.lua`) - Full Feature Guide

[Русский](FEATURES.md) | English | [README](README.md) | [Changelog](CHANGELOG.md)

> **Status: early super-beta.** This build has only been checked locally on offline models and has not been tested in real matches. Bugs and awkward decisions are expected. Please share a short clip, what happened, and `debug.log` (with **Debug Combat Trace** enabled under **Main Settings -> Enable -> Gear**).

---

## Quick Start & Compatibility

- **Menu Path:** `Heroes -> Hero List -> Earth Spirit Pro` (3 tabs: **Main Settings**, **Combo Settings**, **Panel Settings**).
- The right column **Main Settings -> Items Settings** uses the compact native Umbrella layout (4 sections: **Items Usage**, **Team Items**, **Items Conditions**, **Linken Breaker**).
- **Important:** make sure to **disable Umbrella's built-in Earth Spirit script** to avoid conflicting orders.
- **Kill Stealer:** if Umbrella's built-in `General -> Kill Stealer` is enabled, it may interrupt casts or consume the same Linken's Sphere breaker. If conflicts occur, disable the main `Enable` switch in `General -> Kill Stealer` during matches.
- Under **Main Settings -> Enable -> Gear**, you will find role presets (**Mid / Core**, **Offlane**, **Support Save**), restore previous settings, damaged snapshot recovery, and **Debug Combat Trace** (off by default).

---

## Play style

Use Play style in Combo Settings. The opener still controls E and W priority. All styles respond to input at the same speed.

- **Aggressive** is the default. The hero pursues and uses available items more readily. A zero manual reserve allows spending the last stone.
- **Adaptive** keeps at least one stone and considers nearby heroes and mana for W.
- **Cautious** keeps at least two stones, saves W more often and limits solo pursuit. Offensive item decisions also consider mana for E.

Higher manual reserves still apply. The HUD highlights the effective reserve in amber. Leave Check entry risk enabled for safety checks before W and Blink. Escape and Ally Save retain their own stone rules.

## 1. Two-Key Control & 5 Manual Modes

- **Combo target** defaults to **Adaptive**. Aim at an enemy and hold Combo. You can move the cursor away while that enemy is alive. After a confirmed death, the script selects the eligible enemy closest to your cursor within the selection radius. When you see `Aim at next enemy`, keep holding Combo and point at another enemy. A roll in progress finishes before the next engagement.
  - Brief loss of vision pauses the combo for up to 0.6 seconds without switching enemies. If the lock expires, release and press Combo again.
  - Choose **Cursor** to change targets mid-fight or **Hold** to require a fresh press after each kill.
- **Resume combo** returns to the same visible enemy after captured input or a higher priority combat key if you keep holding Combo. **Also Stop / Escape** adds those two actions. **Re-press only** requires a new press. Manual movement and Hold Position cancel the return. Manual `STOP` cancels the exact physically held binds until released (chat and lower-priority binds cannot revive Save or Escape, while a fresh higher-priority press fires immediately). Unified `Aegis`/`Eul` timing cancellation survives particle removal.
- When automatic Trade ends and neither W nor Blink is ready, the hero may close a safe gap on foot. When switching modes, the hero can finish a useful return with the same stone. The separate Trade key still runs one sequence.
- The existing HUD line explains why an action is on hold. After Blink, the hero saves W at close range unless it can interrupt, chase, protect an ally, extend control or finish the target. An earlier lethal attack gets priority.
- **Auto-Select in Combo** (enabled by default): you can bind just two keys (**Combo** and **Escape**). While holding Combo:
  - Over a nearby enemy or valid opener: runs the full adaptive Combo.
  - Over a distant enemy without a safe entry: runs a single short **Trade** (and can transition into a full offense while holding if the target closes in, Roll clears, or Blink becomes ready).
  - Hold Combo in Auto to keep the target near an ally who can attack or near a group of teammates. For an isolated target, Combo looks for a useful kick toward an ally. Auto only uses a regular Q for a tower. Select Tower to allow a long tower kick.
  - To Ally only considers allies. Choose Selected under Recipient and select your ally first to specify a receiver. Combo rechecks the landing after entry and before Q.
  - Adaptive Combo prefers a clear, safe Roll near teammates and keeps Blink as a fallback. It saves BKB against a lone idle target near allies. Low health, roots, silence, an enemy cast or a second nearby threat can still trigger BKB.
  - Over an endangered ally: runs targeted **Ally Save** without chasing across the map.
- **5 separate manual binds** remain available with priority order: **Escape**, **Save**, **Insec**, **Trade**, **Combo**.
- **Opening Mode:** `Adaptive` (default), `Silence First (E)`, or `Roll First (W)`.
- **Attacks between spells.** If the roll or Blink is unsafe, Combo checks whether you can already hit the target or safely approach on foot. It considers attack range bonuses, both heroes' collision radii, your play style and your attack settings. Danger beyond the target on a missed roll does not by itself block a shorter approach. When a post-Blink auto-attack is lethal, Combo skips solo `R`/`Q`/`E`/`Dagon` while keeping group `R` and urgent interrupts (item evasion such as Butterfly, Radiance, and Halberd is respected).
  - In Aggressive style with at least 30% health, Combo can approach your selected enemy even when outnumbered. It still checks terrain, hostile towers and dangerous zones. Pressing Combo again triggers a fresh path check. Choose Adaptive or Cautious to limit pursuit.
- **W confirmation.** When no cast phase is visible, Combo and Insec can recognize their own W from a fresh cooldown paired with mana expenditure or a new effect from W. This keeps Q and E from starting prematurely during windup. A cooldown alone never triggers D.
- **Rolling Boulder (W)**. During Combo and Insec, the script waits for a confirmed windup or roll and checks for a usable stone along the path. When it needs another stone, **Late Stone in Roll** adjusts timing for distance and network delay. Disable that setting to place the stone at the first W confirmation.
  - If the target moves farther along the same line during the Combo windup, the script checks whether a boost can still reach it. This respects your stone reserve, obstacles and dangerous zones. Manual rolls, entry, escape and timed rolls share one talent-aware range calculation.
  - **Cast Guard** can cancel W during windup when the target dies, moves out of the path or gains immunity. Save and Escape take priority over a stone for an interrupted initiation.
- **Stone Economy:** chains W and E without wasting overlap, reuses one stone for Q and E, and respects the configurable Stone Remnant reserve. Delayed Grip orders are checked before issuing further Q, E and F orders. Repeated movement orders are suppressed while making progress.
- **Trade without chasing:** one Q+E or E+Q sequence that returns the stone while keeping mana for W.
- **Manual Cast Assist** helps with Q, W and E. Under **Manual W**, the default is **Off** so manual rolls stay predictable. You can optionally enable **By click** (picks the closer of the normal and boosted roll distances and checks whether a boost reaches a hero at the click) or **Always D** (boosts short rolls too).
  - The click sets direction. W can stop on the first enemy hero and an existing stone may extend even a short roll. With no obstructions, the default ranges are 800/1600 or 950/1900 with the range talent. On a tie the helper saves the charge.
  - Once W starts, it can place one stone just ahead of Earth Spirit, including the last charge. A stone on the path or a separate manual D prevents a second drop. Combo and Escape retain their existing rules.

---

## 2. Teamfights (5v5) & Counter-Mechanics

- **Focus and Rolling Boulder.** W checks who it will hit first. If another hero blocks the center, it tries an offset roll. With movement enabled, it can take a short side step when the path, landing and available stones allow it. It checks the route again before rolling. R waits until the selected enemy will be in range when the cast completes. Enabled saves, interrupts and shared silence retain their own priorities.
- **Save R and D vs BKB** considers enemy immunity and nearby targets when casting or refreshing Magnetize. Your own BKB does not stop the combo.
- **Smart Magnetize (R):** `Smart`, `Combat modes`, `Always (with Reserve)`, and `Off`. Tracks real remaining durations, skips lone debuff-immune targets when saving stones (including `Satanic` basic dispel), computes pair intersections and 3-target centroids with live AoE bonus, avoids active manual W roll rays, keeps refreshing during focus pause, and supports **early group spread** before the refresh window. Lethal refreshes may spend a reserved stone to secure a kill. Combat modes allow refresh during Combo, Kick, Trade and Save when the current action allows it.
- **Silence Targeting & Combat Interrupts:** cross-silences enemy savers (Oracle, Dazzle, Shadow Demon, etc.), spreads silence across Magnetize carriers, and interrupts dangerous ability channels during Combo (never wastes E silence on TP scrolls).
- **Blade Mail Protection:** detects active damage return and holds back direct burst and new attacks without self-protection.
- **Chronosphere & Black Hole Zones:** tracks known Chronospheres from both teams and enemy/unknown Black Holes during movement, Roll, and Blink (confirmed allied Black Hole does not block movement by itself).
- **External Order Respect:** observes non-queued external orders and yields cleanly; **Power Treads** switching stays handled by Umbrella's built-in module.

---

## 3. Smart Insec, Aghs Kidnap & Ally Save

- **Insec & Aghanim's Scepter Kidnap (F -> Q):**
  - Enable Auto-select, Q and Kidnap to kick a statue with Combo. The F icon under Combo Abilities only controls Stone Burst on your own remnant. The script compares both landing points and waits for petrification before Q.
  - Vectors: `Auto`, `To Ally`, `To Tower / Fountain`, `To Cursor`.
  - Ally priority: `Auto`, `Highest DPS / Core`, `Closest`, `Selected Hero Only`.
  - Fragile ranged protection (places melee threats in front instead of on top of ranged cores), optional Blink initiation, silence E follow-up, and smart landing selection.
  - Protects allied Chronosphere, Black Hole, RP, Duel, and Arena from accidentally kicking enemies out.
- **Ally Save (manual & auto-save):**
  - **Manual save** applies to the dedicated Save key. **Auto** is the default. For statue priority, enable Scepter saves, select **F first** or **F only**, aim near an ally and hold Save. **F aim radius** defaults to 200 and can be set from 130 to 400. Beyond 130 the ally must be alone in the search circle with no enemy under the cursor.
  - **F first** tries F from the current position. If the cast is unavailable or late, it looks for another option. **F only** skips walking, Blink, W, E and Q. Releasing the key keeps the statue protected from automatic displacement.
  - Other modes check threats, towers, support, terrain and time left before moving a petrified ally. If danger has passed, the ally can stay in place.
  - Auto-save tracks Hex and stun independently. It considers directed attacks and recent health loss. With imminent danger and no safe E, it may use F from the current position. An isolated Hex on a healthy ally may require no action.
  - In **Auto**, hold **Save** to approach an ally. During Duel, the script first checks for a close Q. From farther away, it can protect the ally with Scepter F, wait for petrification and approach for a kick. Q can separate the heroes while Duel continues.
  - If the direct landing is unsafe in Duel, Q can use a different direction. The dedicated Save key may take a short step or kick the confirmed duelist away if the ally cannot be moved safely. Automatic help acts from the current position. F only requires Scepter. F first can pick a single endangered ally in this radius without Scepter if Q saves are enabled.
  - **Blink to save** and **Roll to save** are on by default for the dedicated Save key. Save checks for help from the current position first. Blink requires an enabled item and a follow-up. Short gaps can be covered on foot.
  - W can interrupt a channel or close the gap through an enemy hero. During Duel, the script checks actual positions after landing and tries to kick the ally away. If necessary it may kick Legion away from the ally. It checks time, mana, blockers and known Chronosphere and Black Hole zones.
  - **Chronosphere.** In Auto, Save first checks whether Q can kick the ally beyond the edge. For a distant ally, hold Save over them with **Roll to save** enabled. The script checks time, mana, blockers and both exit points. A long crossing requires a visible stone on the path. Save can place one before W. F can protect the ally when the route is unsafe.
  - **With a manual W**, hold Save in Auto or enable Auto-Save without holding other modes. The kick requires actual movement, a tracked sphere, a frozen ally and a safe exit. Manual stone assistance is a separate setting. Background saves never start a roll through the sphere. An enemy crossing the path can still stop the roll.
  - **Two allies.** Auto-Save can protect one ally with F and kick another when both actions are available and safe. Holding Save in Auto can also Q-kick a cursor-targeted ally at the Chrono edge and fire a stationary interrupt for a second ally without replacing an active F shield. Simultaneous threats use deterministic priority (Black Hole over Chrono, breaking urgency/HP ties by instant interrupt availability). Against Black Hole (including Duel + Black Hole with F on cooldown), Save prefers interrupting Enigma with Hex/Eul/Abyssal instead of wasting F (E-only while moving).
  - **Reverse Polarity and Skewer.** A long stun from a nearby, visible enemy Magnus counts even when the ally has high HP (rooted RP allies allow Q/F saves while Tether and Arena stay blocked). During Skewer, Save checks movement, projected Grip range and the landing area. No new key is required.
  - Save checks the caster of Dismember, Pulverize, Fiend's Grip and Shackles. Grip can pull an ally through a caster to silence them. During Pulverize, Q can displace Primal Beast himself. Shard extends ally Grip range by 50%.
  - Grip is skipped during Duel, including on a petrified ally. Outside Duel, Save can use E subject to range and movement restrictions.
  - **Meat Hook rescue (including stolen Hook):** reacts immediately to hook events, projects pull distance using speed and ping, and cancels an active E order if a missed hook leaves range while restoring the player's pending ground move.
  - **Expanded E auto-save:** extracts allies from long stuns and hexes, taunts (Berserker's Call, Life Break), and active hostile fields (Static Storm, Smoke Screen, Midnight Pulse, Acid Spray, Nethertoxin, Firestorm, Freezing Field, Doom aura) while blocking unsafe displacement under Rupture, Cursed Crown, Noxious Plague, and primary Winter's Curse.
  - **Moving channel interrupts & post-Blink W restraint:** while walking, confirmed-stone async D -> E interrupts grabs without extra W/Q follow-ups and resumes the last ground move after E windup. After a confirmed Blink (including manual Blink), extra W restraint persists across Combo re-presses while the same target stays close.
  - Combo on an endangered ally and idle auto-save act from the current position. Idle auto-save is off by default and enabled by the Support Save preset. It only acts while action keys are released. Use the dedicated Save key when heroes overlap.

---

## 4. One-Key Escape & Timings

- While holding **Escape** (toward cursor or fountain):
  - Each W is confirmed separately. The start position updates as the hero walks. Escape reuses a stone on the path, downgrades an unsafe long roll to a safe short 800 roll without STOP or wasting D when a zone, enemy or tower blocks the far end (and checks a safe short W when long W and Blink fail), and uses a passive late-D watcher that survives temporary busy or 0-charge windows and follows actual `MOD_ROLL` start without blocking items. Escape's move throttle never delays defensive items (`Wind Waker`, `Eul`, `Glimmer`, `Blink`, `Ghost`), and incoming projectiles wake Escape immediately. Escape can spend the last charge.
  - Checks root dispels (Heavy Blade, Disperser, BKB, Minotaur Horn, Lotus Orb), kicks bodyblockers with Q, rolls with W, and uses safe Blink upgrades.
  - **Escape Items** offers nine choices. Eight are on by default. Escape checks recent damage and whom a ranged attack targets. If a stone prevents a safe Q, it can move sideways and check the angle again.
    - **Shadow Blade and Silver Edge** provide cover during retreat. **Phase Boots** help you run. Optional **Ghost Scepter** protects against an incoming attack at 35% health or lower.
    - **Glimmer Cape:** self-cast while being chased.
    - **Force Staff / Hurricane Pike:** self-cast when facing the safe escape direction (checks actual forward vector, zones, and traversability).
    - **Wind Waker:** used for heavy danger or roots, steering only after confirming our own lift. You can hold Escape again during the same confirmed lift.
    - **Eul's Scepter:** last-resort below the HP slider (5-35%, default 22%) combined with clear danger or a usable Blink escape window.
- **Channel Interrupts:** separates ability channels from item channels (uses W/Hex/Eul/Wind Waker for TP and Starforge instead of E silence).
- **Stasis, TP & Aegis Timings:** times W or E right as Eul, Astral, Disruption, Aegis, or incoming TP ends. The script checks vision, location, expiry and E confirmation, uses 2-segment relative motion and unambiguous free-stone reuse on E, and cleanly falls back to E after an unconfirmed timed W.
- Offensive Eul and Wind Waker can interrupt channels and purge buffs. W readiness alone no longer triggers a lift.

---

## 5. Patch 7.42 Items, HUD & Auto-Updater

- **Items Settings (4 native Umbrella-style sections):**
  - **Items Usage:** 5 expanded categories (**Important**, **Semi-important**, **Other**, **Additional**, **Neutral**).
  - **Pursuit.** Diffusal Blade and Disperser slow a fleeing target. Phase Boots help with pursuit on foot. Harpoon is off by default. When enabled it checks the danger of approaching and whether a teammate already has the target in reach. Each item has separate permissions for supported actions.
  - **Abyssal Blade** is enabled in Important items. Its separate Linken breaking permission defaults to off. Aggressive can stun an open target immediately, Adaptive prefers to keep the item when W is ready, and Cautious waits for an interrupt, a fleeing target, BKB or the end of another disable. The item is optional.
  - **Team Items:** thresholds for **Pipe of Insight**, **Crimson Guard**, **Mekansm / Guardian Greaves**, **Boots of Bearing**, **Shiva's Guard**, and the independent **Essence Distiller** ally heal toggle (off by default).
  - **Items Conditions:** master switches for active and neutral items, **BKB** threat distance, **Bloodstone** and **Blade Mail** HP thresholds, and **Blood Grenade** minimum HP reserve.
  - **Linken Breaker:** drag-to-reorder list of 17 real Linken's breakers (excluding Urn/Vessel/Distiller), plus **Lotus Orb** and **Counterspell** safety.
- **Combat Items & 18 Active Neutrals (7.42):** supports Blood Grenade, Essence Distiller, shared Urn/Vessel cooldown with charge-drop locks, Veil, Shiva, BKB, Bloodstone, Blade Mail, Pipe, Crimson Guard, Mekansm, Guardian Greaves (heal wounded allies even when self has `noheal`, plus root dispel during Escape), Boots of Bearing, Hex/Orchid/Bloodthorn/Atos/Gleipnir/Nullifier/Halberd/Skypiercer/E-Blade/Dagon (skips E-Blade when Dagon is already lethal including magic barriers and death saves)/Disperser, and 18 active neutrals with RU/EN tooltips.
- **Multi-Role Inventory Badges:** clickable `ON`/`OFF`/`POP` badges on slots `0..5` and the neutral slot (`Ctrl + LMB` guard) that remember each item's roles (Linken, Combo, Escape, with local fallback when `db` is unavailable), show active neutral and independent role tooltips (`Insec Blink`, `Save Blink`, `Essence Distiller` ally heal, root dispel), and stay synced with the owning category list. Neutral slot lookups are cached and invalidated on inventory updates.
- **Visuals & Diagnostics:**
  - 4 live themes (`Minimal`, `Classic`, `Glow`, `Arcane`) synced with `Menu.Style()`.
  - 3 detail modes: `Plain`, `Compact` (default), and `Training` (adds peel/creep hints).
  - Keybinds Panel showing assigned keys only with stone charge counter, configurable drag mode, and live W stages (windup/rolling/intercept/not started), plus active target chevron (gold for enemies, cyan for allies). Overhead Magnetize timers are removed from drawing (durations stay internal for combat decisions).
  - Dual E range rings (off by default: `Off`, `Auto`, `Both`, `Stone`, `Ally`) and Insec vector arrow.
- **Built-in Auto-Updater:** checks 6 version sources (GitHub Raw, jsDelivr API, GitHub API, and 3 CDN mirrors), downloads strictly from the release tag across 4 mirrors, verifies integrity with backup before writing, requires a matching `DOWN -> UP` click on the same update card button (including main menu), and protects against duplicate files in `scripts`.

## Combo timing

Hold your existing Combo key. The sequence can advance as soon as the game confirms an eligible ability or item. Active casts, dodges and pending stone placement can still require a short wait. Pressing Combo again preserves the guard against a duplicate E.

If the hero pauses before acting, enable Debug Combat Trace and include the debug.log lines around act=combo_start. The first_ms and spell_ms fields measure milliseconds from detection of the key press to the first order and first hero ability respectively. A value of -1 means the event was not observed during the measurement window. For a roll, include the act=combo_w_start line as well.
