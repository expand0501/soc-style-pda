# SoC style PDA statistic window by Expand

Goal: Shadow of Chernobyl PDA features in GAMMA: death counter, detailed kill statistics (mutants by kind, people by
faction + rank), encyclopedia read marks (unread white, read gray). Requested by Expand 2026-11-19. Shipped readmes:
`src/README_EN.txt`, `src/README_RU.txt` (cp1251). Log tag `[SoCPDA]`.

## Decisions (Expand, 2026-11-19)
- Kill details are shown in **our own "Statistics" tab** that replaces the engine tab (the engine's `CUIRankingWnd`
  rows are plain text, not clickable). MCM switch back to the engine tab (`socpda/socpda_stats/stats_tab`).
- Death counter imitates Invictus without permadeath: counts every real death, survives save loading.

## Files
- `scripts/socpda_core.script`: settings (`DEFAULTS`, `OPT_PAGE` = MCM page of each option), kill tracking, deaths,
  save data, rows for the UI, read-mark storage.
- `scripts/socpda_stats_tab.script`: the tab window + `pda.set_active_subdialog` wrapper.
- `scripts/socpda_guide.script`: encyclopedia patches.
- `scripts/socpda_mcm.script`: MCM (id `socpda`, pages `socpda_general`, `socpda_stats`, `socpda_guide`).
- `configs/ui/socpda_stats.xml`: tab layout, geometry copied from vanilla `pda_ranking_16.xml` (vanilla
  `pda_ranking.xml` only includes the `_16` file; script tabs use 1024x768 coordinates with the 16:9 layout, like
  the encyclopedia tab).
- `configs/text/{eng,rus}/ui_st_socpda.xml`: MCM + UI strings, generated once from one table (rus cp1251); edit by
  hand now, keep cp1251.

## How it works (verified in code 2026-11-19 unless marked)
- **Tab replacement**: `CUIPdaWnd::SetActiveSubdialog` (xray-monolith `UIPdaWnd.cpp`) calls
  `pda.set_active_subdialog(section)`; a returned script window replaces the engine page. Wrapped in `on_game_start`;
  for `eptRanking` we call the original first and only return our window when it returned nil (NPC PDA /
  SMR glitched PDA return windows for every section). Other mods wrapping the same function: PDA Taskboard (+ forks),
  Homestead, ZCP `smr_monkey_glitch_tab`; none handles `eptRanking`.
- **Tab content** = engine tab content through public functions: `pda.get_stat(0..18)` with captions
  `pda_stat_1..18` / `pda_stat_money` (positions from vanilla XML); achievements from `[achievements]`
  (`plugins/achievements.ltx`: icon/name/desc/hint/functor/repeatable; functor `module.func` called on refresh,
  non-repeatable ones stay once shown, reset on `actor_on_first_update` because the singleton outlives loads);
  rankings via `pda.get_rankings_array_size`, `coc_rankings_can_show/set_name/set_description/set_icon/set_hint`
  (texts re-set only when the name at an index changed; the list is recalculated by `info_portions` when the PDA
  opens).
- **Engine window parking** (0.2.0, Expand's OK 2026-11-20): the engine `CUIRankingWnd` stays alive: the HUD
  updates it every 3 s (`CUIMainIngameWnd::UpdateMainIndicators` -> `CUIPdaWnd::UpdateRankingWnd`, so its
  achievement functors run anyway) and `CUIPdaWnd::DrawHint` draws its item hints whenever the section is
  `eptRanking`, over our window (bug seen in game in 0.1.0). In the wrapper, `pda:GetActiveDialog()` still returns
  the engine window (set before the functor call); we move it to -10000,-10000 while our tab is used and back to its
  old position (default 0,0) when the engine tab is shown. Only numbers are stored, the window is fetched each time
  (the PDA is recreated on level load).
- **Death counter hint**: `data.base_time` = `game.get_game_time():diffSec(level.get_start_time())` at install
  (0 on a new game; nil for saves that got the mod in 0.1.0). Shown when >= 60 s.
- **Reset read marks**: MCM button (`reset_read`, no `val`) -> `socpda_core.reset_read()` -> `socpda_guide.on_reset()`
  calls the encyclopedia's `get_ui():Reset()` so the lists are rebuilt with the new colors. Refresh on open (`OnOpen` from the wrapper) and every 3 s in `Update` (engine `m_delay` 3000). Hints:
  `utils_ui.UIHint`, cursor checked per frame only while the tab is shown, scroll view first, then its items.
- **Deaths**: `actor_on_death` (modded exes `callbacks_gameobject.script`, engine death callback; not sent for deaths
  cancelled in `actor_on_before_death`, e.g. by Revival System). File `$game_saves$\socpda_deaths.ltx`,
  `pid = count`. Read on each first update and before each write.
- **Playthrough id** (`data.pid`): new game (no `load_state` before the first update) -> random `n...`; save without
  our data -> `h` + djb2 hash of actor name + `level.get_start_time()` (stable, so reloading a pre-mod save after a
  death finds the same counter). Collision only if two pre-mod playthroughs share name and start time (inference:
  start time may be the same for every new game).
- **New game vs load**: `alife_storage_manager` (GAMMA Alife fixes) sends `load_state` only when a `.scoc` exists,
  i.e. on every save load and level change, never on a new game. `actor_on_first_update` without a preceding
  `load_state` = new game -> data reset.
- **Kills**: `npc_on_death_callback` / `monster_on_death_callback` with killer = actor (same condition as
  `game_statistics` / `bind_monster`). NPC key `community|rank` (`character_community`, `ranks.get_obj_rank_name`).
  Mutant key: `kind` (karlik, psysucker, lurker, polter variants) > section prefix (rotan, gigant_jumper,
  bibliotekar) > clsid (`ui_mutant_loot` table) > `sp_<species>`; phantoms ignored. Names `st_socpda_mon_<key>`,
  fallback encyclopedia article of `[encyclopedia_interactivity_mutants]`, then the key.
- **People list grouping** (0.3.0, Expand's choice 2026-11-20): `get_npc_groups()` -> one header row per faction
  (`detail_group`: count text + full-row text-only `CUI3tButton`, added last so it gets the click), ranks as
  indented `detail_rank` rows. Header rows are created once per faction and kept (`SetAutoDelete(false)`,
  `AddWindow(row, false)`), so each button is `Register`ed / `AddCallback`ed once. `Register` sets the dialog as
  message target (`CUIDialogWndEx::Register`), which is how clicks inside a scroll view reach our callbacks (MCM does
  the same). The click only sets `group_toggle`; the list is rebuilt in the next `Update`, never inside the button's
  own event (detaching a child while the parent iterates its children). Open state resets on each `OpenDetail`.
  Unknown: a 3t button without texture on the 0.9.5 exe (XML texture is optional in current xray-monolith).
  Button text: `btn:TextControl():SetText()` (CUIButton/CUI3tButton have no `SetText` binding, only CUIStatic's
  `TextControl`; 0.3.0 crashed on this). `ui_inGame2_pda_line_horizontal` is a frame-line texture set
  (`_b/_e/_back`), so lines use `InitFrameLine` + `vertical="0"`, never `InitStatic`.
- **Tasks per faction** (0.4.0): `actor_on_task_callback(tsk, state, tm, id)` (modded exes + GAMMA modpack_patches
  `callbacks_gameobject.script`, sent before `task_manager.task_callback`). Counted when `state == task.completed`
  and `tm.task_info[id]` exists (the same condition under which vanilla increments `tasks_completed`). Faction =
  `alife_character_community(alife():object(rtask.task_giver_id))`; missing giver / non-stalker -> `none`
  ("No giver"). Inference: a giver who died before completion is offline-removed -> `none`.
- **Level visits** (0.4.0): `data.cur_level` saved; on `actor_on_first_update`, `level.name() ~= cur_level` ->
  arrival counted (level change = first update on another level; save loads on the same level don't count; new
  game counts the start level). Pre-mod or pre-0.4.0 data: `base_lvl = level_changes + 1`, `base_task =
  tasks_completed`, `cur_level` = current level (not counted).
- Detail lists (0.5.0): `DETAIL[kind]` in the tab (stat index of its arrow, caption, empty text), rows from
  `socpda_core.get_rows(kind)` (`ROWS[kind]` builds them, incl. "before install" rows). Row kinds: plain,
  `summary` (game counter at the top), `section` (title + frame line), faction group. Arrows at stats 3, 4, 2, 12,
  8, 5, 10, 6, 14 (offset x-30, y-7); none at helicopters, surrenders, wounded (Expand, 2026-11-21).
- **Extra statistics** (0.5.0): `game_statistics.increment_statistic(name, ...)` wrapped once (module field; the
  module's own calls also go through it because script globals live in the module table). Base GAMMA winner:
  G.A.M.M.A. Economy `game_statistics.script` (same signature). Attribution at increment time:
  `boxes_smashed` / `stashes_found` -> `level.name()`; `pdas_delivered` -> faction of `get_speaker(true)` (fallback
  `get_speaker(true, true)`, the dialog partner); `field_dressings` -> mutant kind remembered from
  `monster_on_loot_init` (window opens) ; `artefacts_found` paired with our `actor_on_item_take` by equal
  `time_global()` (callback order unknown). Inference: several artefacts in one frame where some are not counted by
  the game (already picked up once, artefact container) could pair a wrong section when our callback runs first.
  Summaries read `killed_companions` (any companion death, not only by the actor: xr_motivator), `killed_prisoners`,
  `tasks_failed`, `tasks_cancelled`, `artefacts_found`. Kill weapon = `actor:active_item():section()` at the death
  callback, rows merged by `inv_name`.
- 0.6.0 (Expand, 2026-11-21): lists at helicopters downed (stat 9: `level.name()` at the increment, summary
  `helicopters_downed2` = with a launcher; only the actor's downs go through `increment_statistic`, NPC downs use
  `increment_npc_statistic`), wounded helped (stat 11: `wounded_helped` in `dialogs.script` heal / surrender
  dialogs -> dialog partner via `get_speaker`) and enemies surrendered (stat 13). Both as faction groups
  (`npc_groups(rows, t)`, key `faction|rank` from `npc_key`). Surrender: `xrs_kill_wounded` counts it inside its
  local `npc_on_update` without passing the NPC; we pick the closest NPC in `db.OnlineStalkers` that is
  `IsWounded`, enemy, within `actor_cause_surrender_max_dist` (+0.5 m) and has `victim_surrender` not yet 0/65535
  (set right after the increment). Inference: two such NPCs at once can pick the wrong one; none -> "unknown".
  Encyclopedia read color: `GetARGB(255,115,115,115)` instead of `ui_gray_1` (170) (Expand asked for more contrast).
- 0.7.0 (Expand, 2026-11-21): arrows in all 16 upper cells. Time per level (`data.ltime`): game seconds
  (`zone_seconds()`) from first update to `save_state` / `actor_on_net_destroy`, flushed there and when the list is
  built; `base_ltime` = zone seconds when tracking started. Sleep: `actor_on_sleep(hours)` (ui_sleep_dialog).
  Emissions / psi-storms per level via the `increment_statistic` hook. Money: `ui_inventory.UIInventory.TMode_Sell`
  / `TMode_Buy` wrapped (class methods; the script trade UI moves money itself, the engine
  `trade_sell_buy_item` callback is not used by it), actor money before/after = one deal; task rewards = money
  gained between `actor_on_task_callback` and the `tasks_completed` increment (vanilla `task_manager.task_callback`
  runs on_complete + `give_reward()` in between; same in Job to Done Redone, which wins in `v31.1 - radiation
  rework`; base GAMMA ships no task_manager). Layout: 4 x 4 cells 179 x 35 (`cell(col,row)` in the tab, grid lines
  in XML `background`). Open list arrow: a disabled static `btn_details_open` tinted over the button (verified:
  `CUIStatic::SetTextureColor` doesn't reach `CUI3tButton`'s `m_background` state textures). Hint: `UIHint` clamps
  to 1024, the PDA screen ends ~790 -> moved left of the cursor after `hint:Update`.
- Bases (`BASE_STAT`): every `base_*` missing in the save (nil) or on install = the game counter at that moment.
- **Before install**: on the first load of a pre-mod save, `base_mon/base_npc` = vanilla `killed_monsters` /
  `killed_stalkers`, shown as one row. (Not "total - ours": phantom kills etc. would make it drift.)
- **Encyclopedia** (`ui_pda_encyclopedia_tab`; base GAMMA: Massive Text Overhaul; in profile
  `v31.1 - radiation rework` Sleeping Ironman wins, same functions): wrap module `UpdateColor` (colors categories and
  articles, looked up at call time) and class method `SelectArticle`. List click calls it without argument; the
  game's `set_article` (new article unlocked) passes the section -> not marked. Categories: membership read from
  `plugins\encyclopedia.ltx`, white while any unlocked (`is_unlocked_article/note`) article is unread. On install
  (MCM `guide_mark_existing`) all unlocked articles are marked read.

- **0.7.1 bug fixes** (player report 2026-11-30; built, not yet confirmed in game):
  - Traders (Sidorovich, Forester: class `script_trader`) went to "monster" because `_g.character_community` /
    `alife_character_community` return "monster" for every non-stalker class -> PDAs sold showed "Mutant", task
    givers "No giver". Now `obj_community` / `se_community` accept `IsStalker or IsTrader` (`cse_alife_trader_abstract:community()`);
    old "monster" keys are shown as "Unknown".
  - Task rewards: fetch tasks (`tasks_fetch.fetch_reward_and_remove`, Tasks QoL Pack wins in `Claude Test`) pay from
    a 1 s `CreateTimeEvent` via `xr_effects.reward_random_money` -> `dialogs.relocate_money(.., "in")`, after
    `tasks_completed`. `dialogs.relocate_money` is wrapped: "in" money within 3 s after a completion counts as task
    reward (ignored while `task_money0` is set, the money difference covers that part). Inference: other "in" money
    in those 3 s (e.g. a PDA sale in the same dialog) would count as reward too.
  - "Legend PDA but no legend kill" (verified): PDA owner rank (`ui_pda_npc_tab.register_pda`, from death_manager on
    death) and our kill key use the same `ranks.get_obj_rank_name` at death. Kills count only when the killer is the
    actor (like vanilla `killed_stalkers`). Inference: in a mass-spawn fight the legend was killed by another NPC.

- **Immersive mode** (Expand, 2026-12-02: a switch in this mod, not a separate mod; rank comes from searching
  the body, because the corpse loot window shows it). MCM page `socpda_immersive`: `immersive` (off),
  `confirm_dist` (150 m), `show_unconfirmed`, `know_mutants`, `rank_on_search`. Hidden entries (fixed,
  `IMM_HIDDEN` in the tab): boxes smashed (stat 5 + its arrow), achievements (stat 16 + panel), deaths. Upper cells
  are packed in `UPPER` order, bottom bar `IMM_BOTTOM_X`, rankings panel shifted by `RANK_DX`. Kill cells 3/4 show
  `socpda_core.confirmed_kills()`. Hover hints `st_socpda_src_<STAT_SOURCE>` on each statistic.
  - Counters always tracked (save data v7): `imon`/`iwmon`, `inpc` ("faction|rank|0/1", 1 = body searched),
    `iwnpc`, `unconf` (mon/npc), `pend` (id -> body that can still confirm/reveal, max `PEND_MAX` 200, section
    checked on search against id reuse), bases `base_imon`/`base_inpc`.
  - Seen = within `confirm_dist` and (`actor:see(victim)` or victim within ~53 deg of `device().cam_dir`).
    Verified: `see` = `CheckObjectVisibility`, for the actor `memory().visual().visible_now()`. Inference: actor
    visual memory may not hold every victim, hence the camera-cone fallback (it ignores walls).
  - Body search: `npc_on_use(obj, who)` (vanilla `xr_motivator` use_callback, also sent for corpses; no MO2 mod
    ships `xr_motivator.script` in `Claude Test` or base GAMMA) and `monster_on_actor_use_callback` (bind_monster /
    bind_crow).
  - Mutant names: `mutant_known(key)` = any article of `[encyclopedia_interactivity_mutants]` unlocked
    (`ui_pda_encyclopedia_tab.is_unlocked_article`); ui_mutant_loot unlocks it on butchering (vanilla, GAMMA
    Economy, Hunting Kit Rework), bind_monster on poltergeist kills.
  - Not done (from the 2026-12-02 proposal): logging only while carrying a PDA; artefact name gating (artefacts
    are named on pickup anyway).
  - **Done in 0.10.0:** times brought back = `aaa_revival_system.revivals()` (Revival System 1.1.0, totals kept
    in its save, so no counter here; its callback `revival_system_on_revived` is not needed). Shown in immersive mode
    only, bottom bar slot x 540. Was planned:
    **Planned, Expand wants it (2026-12-02):** "times brought back" in immersive mode where the death counter was,
    counted from Revival System revivals. Waits until the other session that is changing revival-system is done;
    then add there a public callback (e.g. `revival_system_on_revived`, sent once when a revival really finishes,
    not on give-up/death), and here count it (runtime-detected, Revival System stays optional).

## Detail list placement and money found (0.9.0, player suggestions relayed by Expand 2026-12-02)
- Lists open in the left panel (achievements' place, x 42..445); rankings stay visible and keep refreshing and
  showing their hints. Immersive mode: rankings centered (RANK_DX) only while no list is open.
- Money found = positive change of actor money over one search window (ui_inventory "loot" -> actor_menu_mode 4
  on open, 0 on close; `ActorMenu_on_mode_changed`). Container = `ui_inventory.GUI.npc_id`: dead stalker -> body,
  anything else -> `found_box`; alive (companion) -> not counted. Until 1.0.3 a key of
  `treasure_manager.caches` counted as stash, but caches holds **every** non-blacklisted inventory box (verified in
  G.A.M.M.A. Rare Stashes Balance `treasure_manager.script`, which fills it from all `IsInvbox` server objects), so
  "In other boxes" stayed 0 (Expand's report 2026-12-04). Merged into one row on Expand's request; old saves'
  `found_stash` is added to it. **Verified** in vanilla
  ui_inventory/actor_menu/item_money/treasure_manager. Why not per take: item_money converts the money item in its
  own `actor_on_item_take`; the order vs. ours is registration order in the installed engine, `pairs` order in
  older ones, and only the newest xray-monolith (Nov 2026) has PRE/POST tiers.
- Rows (1.0.6, Expand 2026-12-04): "On bodies" (`found_body`) and "In boxes, stashes and on the ground"
  (`found_box` + old `found_stash`): everything not found on a body. A wallet withdrawal made inside the search window lowers
  that window's sum. Save keys money.found_body/found_stash/found_box/max_found are optional (no DATA_VER bump).
- Untested in game: row widths (365 px; long names may run into the count column), found money per container.

- **Ground money (1.0.5; since 1.0.6 counted in `found_box`, Expand 2026-12-04):** `actor_on_item_before_pickup`
  (engine `Actor_Feel.cpp`, ground pickups only; vanilla `bind_stalker_ext` + modded exes `aaaa_script_fixes_mp`)
  notes item id + wallet for money items (`IsItem("money")`); our `actor_on_item_take` for that id starts a 0 s
  `CreateTimeEvent` that adds the wallet difference to `money.found_box` (and `max_found`), so item_money's
  conversion has run whatever the callback order. Sources seen by Expand: smashed boxes (+3 RU) and the "Miser's
  skull" money fountain (`perk_based_artefacts`, G.A.M.M.A. Artefacts Reinvention, +7 RU). Not in game yet.
- **PDA Hacking money (1.0.6, Expand's idea and OK for the per-frame wrapper, 2026-12-04):** optional mod
  `PDA_Hacking_v1.23` (`z_pda_hacking`; on in `Claude Test`, off in `G.A.M.M.A`, not in base GAMMA). Its "Extract"
  command pays in `ui_pda_npc_tab.pda_npc_tab:Update` (`give_money`, `extracts_remaining - 1`, script line ~421) and
  sends no event; `get_extract_money` is also used for the preview text, so it can't mark a payout. We wrap `Update`
  (after touching `z_pda_hacking`, which loads it and its own override first): extracts_remaining changed in the call
  -> wallet difference -> `money.hacked`. Row "Extracted from hacked PDAs" shown when the mod is present or the key
  exists; not part of "Money found". Missing module = silent nil (engine `auto_load`, no log in release builds).
  Not in game yet.

## Achievements in immersive mode, revival list (0.11.0, Expand 2026-12-03)
- Expand: achievements should show in immersive mode -> MCM `imm_achievements` (default on). `no_ach` (immersive and
  option off) drives the achievements panel, the bottom counter and the rankings centering.
- Bottom bar: BOTTOM_ORDER 16, 17, 15, deaths, rev; x positions by count (BOTTOM_XS). pos["rev"] holds the arrow of
  the revival list (DETAIL.rev.stat = "rev").
- Revival list: totals per kind from `revivals()`; cause / savior name / carried-to level counted by us from
  `revival_system_on_revived` (counters revc, revs, revl; `#none` = no savior). base_rev = revivals before recording
  ("before install" row in cause and savior sections). Unknown cause ids show as "Other".
- Untested in game (Revival System 1.1.0 itself untested too).

## Open items / to test in game
- Immersive mode (untested in game): layout with/without deaths, hints, rankings panel position, kill seen at
  close range / unseen grenade kill + body search, rank reveal on search, unknown mutant until butchered,
  switching the mode with a detail list open, old save (v6) load -> "before install" rows.
- Everything is untested in game (0.1.0). Check: tab opens (2D and 3D PDA), arrows open/close lists, Back button,
  hints, rankings list scrolls, achievements show, money/time values, deaths after death + reload, level change keeps
  kills, new game resets, mid-game install row, encyclopedia colors and category colors, unlock of a new article stays
  white, MCM in eng/rus.
- `CUI3tButton` arrow textures `ui_inGame2_pda_Filtr_arrow_right/left` (vanilla relations tab uses them).
- DART (Dynamic Aspect Ratio Tweaks) upscales PDA fonts per XML file name; it is disabled in both profiles. Our XML
  is not scaled by it.
- Optional later: death counter row in the engine tab via DXML when our tab is off.

## Version
In `mod.json`, both readme titles + history, the three script headers, both text files (comment line).

- 1.0.3 (2026-12-03, built; run automatically, see the end of this item): `on_revived` called the local `inc_by` declared ~100 lines below it, so
  it resolved as a nil global: Lua error on every finished revival with Revival System 1.1.0 (**verified** in Revival System's
  autotest run 20261203-093846), no revival details counted, and the error stopped the `revival_system_on_revived` event for
  handlers registered after ours (axr_main calls them in one loop). `inc` / `inc_by` moved above it; the other scripts were
  scanned for locals used before their declaration: none. Test: Revival suite scenario `revived_event` with this source
  live (in `Claude Test` the installed `SoC_style_PDA_statistic_window_by_Expand_1.0.1` must be off; the old link
  `SoC-style PDA (Claude live)` already points at `src\gamedata`).
  Run 20261203-095031 (Revival suite, `Claude Test`, this source live): `revived_event` PASS, no `socpda_core` error; the
  runner's handler (registered after ours) got the event. Not yet checked by Expand in game (Statistics tab, hint).
- 1.0.4 (2026-12-04, released, confirmed in game by Expand): stashes and boxes merged into one money-found row (see "Detail list placement and money
  found").

## 1.0.7 regression checks
- Open each of People Killed, Wounded Helped and Enemies Surrendered with at least one faction. One click opens its ranks and the next closes them. An empty list is inconclusive.
- Pick up two money items in quick succession (e.g. payouts of 3 and 7 RU). The found total rises by 10 RU, and each pickup is logged separately with debug on. A cancelled pickup adds zero.
- Retake a counted artefact and take a new one in the same tick. Only the new section and the game total increase. Repeat after save/load.
- Complete a fetch task and sell a PDA in the same dialog. The delayed fetch payout increases Task Rewards once and the PDA payment does not change it. Check an immediate task reward as well.
- Implementation: the vanilla item-take handler is wrapped before the actor binder registers it. Ground money
  measures the wallet during that dispatch, and artefacts use the transition in the game's actor_artefacts table.
  The fetch effect wraps its own delay_reward callback when scheduling it. Variants with a different timer contract
  retain immediate task-reward tracking. These replace the shared ground timer, timestamp pairing and dialog-payment window.

## 1.0.8 artefact counter
- Anomaly defines pelts with the artefact engine class and the item kind i_mutant_belt. The PDA checks the
  item kind when a new artefact pickup is recorded and when loading old PDA breakdowns. The headline and
  detail summary count only tracked artefacts. The original pre-install number is shown separately and
  marked unfiltered. Show pre-install statistics (existing MCM setting) still controls that row.
- In-game check: load a save with a Flesh Hide, Pseudodog Fur and genuine artefacts in the old breakdown.
  Expect both pelt rows gone, the headline equal to the sum of genuine pickup rows, and the old baseline
  separate. Pick up a new pelt and a new artefact, then save and reload. Only the artefact changes the PDA
  count. Check a new playthrough for a zero baseline and verify the old row follows the existing MCM toggle.

## 1.0.9 Fatal Error compatibility

- Fatal Error 1.7.9.6 installs its PDA hook on `on_game_load`. Its `eptRanking` branch returns an error window
  when `tab_ranking` is false and falls through to the engine when it is allowed. It skips any earlier Statistics
  hook in both cases. The SoC hook installs on `actor_on_first_update` when Fatal Error's hook module is present.
- In MO2 profile `v33 - going even crazier`, load the save that showed the standard Statistics tab and open an
  equipped PDA that supports Statistics. Expect the SoC detail arrows with its existing MCM option on and the
  engine tab with it off. Reload and reopen to check that the hook still works. With a restricted PDA, expect
  Fatal Error's own restriction (or a hidden tab where that PDA hides it). Open Launcher and Area Map to check
  their normal routing. A restricted PDA alone cannot verify the SoC tab.
- In `G.A.M.M.A` or another profile with Fatal Error absent, enable this build and check Statistics with its
  existing MCM option on and off. This exercises the original startup path. Check a looted PDA in each profile.

## Storms and death details (1.1.0)

- The normal grid puts Deaths in the old psi-storm cell. Storms Survived combines the two vanilla counters and
  keeps their per-location lists. The existing Show Deaths option controls the Deaths cell. Immersive mode still
  hides it and shows the separate Revival System entry when the API is available.
- socpda_outcomes loads the existing socpda_deaths.ltx total and appends each new confirmed outcome to
  socpda_outcomes.log, keyed by the same playthrough id. Legacy deaths have no location or cause.
  Only actor_on_death records a death. Before-death and recent-hit callbacks supply best-effort cause attribution.
- The Seraphim camera-effector completion records a save for a living actor. Revival System uses its own
  save-backed totals and event breakdown. A rescue to safety is a completed carry to a base or other safe place.
- Psy Stress Remake logs a zombification only on its conversion message and logical zombified stage. Its health
  setter supplies the active weather event when psy health reaches zero. That context can survive the conversion
  scene ending after the weather event. The weather breakdown records context, since multiple sources can
  contribute to a terminal psy result.

### In-game checks for 1.1.0

- Open Statistics on a compatible PDA. Verify the third top cell, the combined Storms Survived total and both
  location lists, the Deaths arrow and the existing MCM / immersive layouts.
- In an isolated save, die to a known attacker and reload. Verify one new death with the matching map and cause
  and one legacy subtotal if a pre-1.1.0 death journal exists. A death without recognized evidence is Unknown.
- Trigger a Seraphim save and a Revival System recovery, including one successful carry. Verify only the matching
  survival counts advance. Test base GAMMA with the optional integrations absent.
- Force Psy Stress Remake zombification during each weather event and outside one. Verify the relevant row advances
  once, the death count stays unchanged, and reloading a zombified save does not count its faction restoration.

## Statistics panels (1.1.1)

- Emissions Survived keeps the combined weather total. Levels Visited is the second line in Level Changes.
  Achievements shows its count inside its own panel. Artefact details show the original Unlocked Articles
  guide-wide counter. Both modes use the taller panels and preserve the centered ranks when achievements
  are hidden and no detail is open.
- 1.1.2: Levels Visited is now the summary row in Level Changes details in both modes. The level-visit
  breakdown skips Fake Start and removes older entries for it when loading a save.

## 1.1.3 review fixes and regression checks

- PDA Hacking 1.23 binds the Extract click to OnSelectCommand. A successful decrement and positive wallet delta
  inside that command record the payout. Check a successful Extract, a decrypt-only click, then save and reload.
- Stock surrender attribution reads the NPC argument of the scheme that increments the counter. An unknown producer
  or a stripped stack falls back to Unknown. Check one wounded enemy, then two from different factions with the
  scheme enabled. LSZ AI Tweaks disables the scheme in v34 - fatal error mod setup and G.A.M.M.A.
- Immediate kill confirmation requires engine visibility and the existing MCM distance. Check a visible kill and
  an occluded kill within range. Search the latter's body and check for exactly one confirmation and rank reveal.
- A recent hit with an engine weapon ID identifies the weapon. Hit tracking uses the engine callback after damage
  calculations and is cleared on load, level exit, death of the target and server unregistration. Check a rifle kill
  and a grenade kill after switching to the rifle. Missing hit evidence uses No weapon / other.
- Guide options and the reset button refresh existing colors on reopen. Check both color options and the reset
  action in an already opened Guide in Sleeping Ironman and Massive Text Overhaul.
- Save data v8 stores an optional historical ID. Saves without an ID receive a fresh one. Older name-based IDs
  contribute historical journal entries only. Save once to persist the replacement ID in a migrated playthrough.
  Check two same-name saves, legacy totals on upgrade, and death persistence across two post-migration saves.

Verified on 2026-12-06: six offline LuaJIT 2.0 mock scenarios passed against the ZIP payload.
Mod-check reported zero errors and three existing dynamic string-prefix warnings. Expand confirmed in-game testing on 2026-12-06.
