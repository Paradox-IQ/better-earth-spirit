# Better Earth Spirit (`earth_spirit_pro.lua`) - Full Feature Guide

[Русский](FEATURES.md) | English | [README](README.md) | [Changelog](CHANGELOG.md)

> **Status: early super-beta.** This build has only been checked locally on offline models and has not been tested in real matches. Bugs and awkward decisions are expected. Please share a short clip, what happened, and `debug.log` (with **Debug Combat Trace** enabled under **Main Settings -> Enable -> Gear**).

---

## Quick Start & Compatibility

- **Menu Path:** `Heroes -> Hero List -> Earth Spirit Pro` (3 tabs: **Main Settings**, **Combo Settings**, **Panel Settings**).
- **Important:** make sure to **disable Umbrella's built-in Earth Spirit script** to avoid conflicting orders.
- **Kill Stealer:** if Umbrella's built-in `General -> Kill Stealer` is enabled, it may interrupt casts or consume the same Linken's Sphere breaker. If conflicts occur, disable the main `Enable` switch in `General -> Kill Stealer` during matches.
- Under **Main Settings -> Enable -> Gear**, you will find role presets (**Mid / Core**, **Offlane**, **Support Save**), restore previous settings, damaged snapshot recovery, and **Debug Combat Trace** (off by default).

---

## 1. Two-Key Control & 5 Manual Modes

- **Auto-Select in Combo** (enabled by default): you can bind just two keys (**Combo** and **Escape**). While holding Combo:
  - Over a nearby enemy or valid opener: runs the full adaptive Combo.
  - Over a distant enemy without a safe entry: runs a single short **Trade** (and can transition into a full offense while holding if the target closes in, Roll clears, or Blink becomes ready).
  - Over an enemy with a clean Q angle into an allied tower: runs one **Insec** kick without chasing.
  - Over an endangered ally: runs targeted **Ally Save** without chasing across the map.
- **5 separate manual binds** remain available with priority order: **Escape**, **Save**, **Insec**, **Trade**, **Combo**.
- **Opening Mode:** `Adaptive` (default), `Silence First (E)`, or `Roll First (W)`.
- **Rolling Boulder (W) & Cast Guard:** cancels W during windup if the target blinks, dies, gains immunity, or a dangerous zone appears, and drops the stone late inside windup.
- **Stone Economy:** chains W and E without wasting overlap, reuses one stone for Q and E, and respects the configurable Stone Remnant reserve.
- **Trade without chasing:** one Q+E or E+Q sequence that returns the stone while keeping mana for W.
- **Manual Cast Assist:** drops a stone automatically for manual Q/W/E and reuses nearby stones.

---

## 2. Teamfights (5v5) & Counter-Mechanics

- **Smart Magnetize (R):** `Smart`, `Combo Only`, `Always (with Reserve)`, and `Off`. Tracks real remaining durations, skips lone debuff-immune targets when saving stones, chooses optimal spread midpoints, and supports **early group spread** before the refresh window.
- **Silence Targeting & Combat Interrupts:** cross-silences enemy savers (Oracle, Dazzle, Shadow Demon, etc.), spreads silence across Magnetize carriers, and interrupts dangerous ability channels during Combo (never wastes E silence on TP scrolls).
- **Blade Mail Protection:** detects active damage return and holds back direct burst and new attacks without self-protection.
- **Chronosphere & Black Hole Zones:** tracks known Chronospheres from both teams and enemy/unknown Black Holes during movement, Roll, and Blink (confirmed allied Black Hole does not block movement by itself).
- **External Order Respect:** observes non-queued external orders and yields cleanly; **Power Treads** switching stays handled by Umbrella's built-in module.

---

## 3. Smart Insec, Aghs Kidnap & Ally Save

- **Insec & Aghanim's Scepter Kidnap (F -> Q):**
  - Vectors: `Auto`, `To Ally`, `To Tower / Fountain`, `To Cursor`.
  - Ally priority: `Auto`, `Highest DPS / Core`, `Closest`, `Selected Hero Only`.
  - Fragile ranged protection (places melee threats in front instead of on top of ranged cores), optional Blink initiation, silence E follow-up, and smart landing selection.
  - Protects allied Chronosphere, Black Hole, RP, Duel, and Arena from accidentally kicking enemies out.
- **Ally Save (manual & auto-save):**
  - Pulls with E (accounting for Aghanim's Shard range), kicks with Q out of roots/CC, shields with Enchant Remnant (F) on lethal ultimates or Duel.
  - Extracts petrified allies with Q or E. Idle auto-save is off by default (enabled by the Support Save preset).

---

## 4. One-Key Escape & Timings

- While holding **Escape** (toward cursor or fountain):
  - Checks root dispels (Heavy Blade, Disperser, BKB, Minotaur Horn, Lotus Orb), kicks bodyblockers with Q, rolls with W, and uses safe Blink upgrades.
  - **5 defensive items on the same Escape key** (enabled by default in **Escape Items**):
    - **Glimmer Cape:** self-cast while being chased.
    - **Force Staff / Hurricane Pike:** self-cast when facing the safe escape direction (checks actual forward vector, zones, and traversability).
    - **Wind Waker:** used for heavy danger or roots, steering only after confirming our own lift.
    - **Eul's Scepter:** last-resort below the HP slider (5-35%, default 22%) combined with clear danger or a usable Blink escape window.
- **Channel Interrupts:** separates ability channels from item channels (uses W/Hex/Eul/Wind Waker for TP and Starforge instead of E silence).
- **Stasis, TP & Aegis Timings:** times W or E right as Eul, Astral, Disruption, Aegis, or incoming TP ends.

---

## 5. Patch 7.42 Items, HUD & Auto-Updater

- **Combat Items & 18 Active Neutrals (7.42):** supports Blood Grenade (post-cost HP floor), Essence Distiller (ally heal toggle off by default, separate HP slider), shared Urn/Vessel cooldown, Veil, Shiva, BKB (distance slider), Bloodstone (HP slider), Hex/Orchid/Bloodthorn/Atos/Gleipnir/Nullifier/Halberd/Skypiercer/E-Blade/Dagon/Disperser, and 18 active neutrals with RU/EN tooltips.
- **Linken's & Reflections:** drag-to-reorder list of 17 real Linken's breakers (excluding Urn/Vessel/Distiller), plus Lotus Orb and Counterspell safety.
- **Multi-Role Inventory Badges:** clickable `ON`/`OFF`/`POP` badges on slots `0..5` and the neutral slot (`Ctrl + LMB` guard) that remember each item's roles (Linken, Combo, Escape).
- **Visuals & Diagnostics:**
  - 4 live themes (`Minimal`, `Classic`, `Glow`, `Arcane`) synced with `Menu.Style()`.
  - 3 detail modes: `Plain`, `Compact` (default), and `Training` (adds peel/creep hints).
  - 5-row Keybinds Panel with stone charge counter and configurable drag mode, plus active target chevron (gold for enemies, cyan for allies). Overhead Magnetize timers are removed from drawing (durations stay internal for combat decisions).
  - Dual E range rings (off by default: `Off`, `Auto`, `Both`, `Stone`, `Ally`) and Insec vector arrow.
  - **Last Attempt** button (shown when trace is on): compact summary of the latest episode.
- **Built-in Auto-Updater:** checks 6 version sources (GitHub Raw, jsDelivr API, GitHub API, and 3 CDN mirrors), downloads strictly from the release tag across 4 mirrors, verifies integrity with backup before writing, and protects against duplicate files in `scripts`.
