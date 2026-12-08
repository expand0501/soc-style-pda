SoC style PDA statistic window 1.1.5 by Expand
For S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

WHAT IT DOES
Brings PDA features of Shadow of Chernobyl to the PDA:
- Death counter: "Deaths: N" in the Statistics tab. A death still counts after you
  load a save, so at the end of the game you see how often you died (like Invictus,
  without the permadeath). If the mod was installed mid-game, hovering the counter
  shows how long you had been in the Zone by then. The arrow opens deaths by
  location and cause, Seraphim saves, and zombifications with Psy Stress Remake.
  Zombification breakdowns show which weather event was active when psy health
  reached zero. Revival System adds revivals and rescues to safety.
- Detailed kill statistics: the arrows next to "Mutants killed" and "Stalkers killed"
  open lists - every mutant kind with its count ("Boars - 100") and the people you
  killed by faction ("Bandits - 650"); click a faction to show its ranks
  ("Rookie - 500").
- More lists: the arrow next to "Tasks completed" shows completed tasks by faction
  of the task giver, the arrow next to "Level changes" shows how many times you
  arrived at each level.
- Arrows at more statistics: PDAs delivered by faction, boxes smashed and
  stashes found by location, artefacts picked up by kind, field dressings by
  mutant, helicopters downed by location, wounded helped and enemies surrendered
  by faction and rank. Kill lists also show kills by weapon; people killed also
  show companions lost and surrendered enemies killed; tasks also show failed and
  cancelled ones.
- Every statistic of the upper table has an arrow: time in the Zone per location
  and time slept, storms survived (emissions and psi-storms with separate
  totals and locations), money (earned
  and spent on trade, biggest sale and purchase, task rewards, money found on
  bodies, in stashes and boxes). Time per location, sleep and money are counted
  from the install of the mod. Lists open in the left panel; the stalker
  rankings stay visible.
- Encyclopedia read marks: articles you have not opened yet are white, opened ones
  gray. A category stays white while it holds unread articles.
- Immersive mode (MCM, off by default): the Statistics tab shows only what your
  stalker could really know. Boxes smashed and the death counter are hidden
  (achievements stay unless you switch them off in MCM). Kills count only when
  confirmed: you saw the target die (within the set distance) or searched the
  body. A stalker's rank is known only after you search his body, a mutant kind
  only once its encyclopedia article is unlocked. Hover over a statistic to see
  where the PDA got it from. With Revival System (1.1.0+) installed, "Times
  brought back" takes the death counter's place; its arrow lists how you were
  brought back, why you went down, who helped and where you were carried.

The Statistics tab of this mod shows everything the standard one shows
(statistics, achievements, stalker rankings) plus the new parts.

SETTINGS (MCM -> SoC style PDA statistic window)
- Statistics: use the new tab (off = standard tab), show the death counter, show
  kills made before the mod was installed.
- Encyclopedia: mark read articles, highlight categories, old articles count as read
  when the mod is installed mid-game, button to mark all articles unread again.
- Immersive mode: on/off, kill confirmation distance, show unconfirmed kills,
  name only known mutants, rank known only after searching the body, show
  achievements.
- General: debug log.
Works without MCM using the built-in defaults. Immersive mode and debug logging
are off by default. Guide colors refresh the next time you open the Guide.

INSTALL / REMOVE MID-GAME
- Install: safe. Kills are counted from now on; the kills the game counted before
  appear as "Before this mod was installed". Deaths start at 0. With the default
  setting all articles unlocked so far count as read.
- Remove: safe. The standard Statistics tab comes back; the mod's data stays unused
  in your saves.

WHERE THE DEATHS ARE STORED
Deaths, Seraphim saves and zombifications survive loading older saves. New
events are logged per playthrough in
  <Anomaly>\appdata\savedgames\socpda_outcomes.log
Old totals in socpda_deaths.ltx still count, but have no location or cause.
Revival System keeps its own statistics with the loaded save. After installing
mid-game or upgrading an old installation, save once with this version to keep
the new outcome history when reloading. If older versions merged two campaigns
with the same name, their previously recorded outcomes remain shared history.

COMPATIBILITY
- With Fatal Error 1.7.9.6, the SoC tab is available on PDAs that support Statistics.
- Replaces no game or GAMMA files: it hooks pda.set_active_subdialog (the Statistics
  tab) and the encyclopedia's UpdateColor / SelectArticle functions.
- Works with the encyclopedia of GAMMA's Massive Text Overhaul and the copies in
  Sleeping Ironman and Life Granter Counter.
- NPC PDAs and the SMR "glitched PDA" keep working (they take precedence).
- Mods that change the standard Statistics tab layout (pda_ranking.xml) don't
  affect the new tab; turn the new tab off in MCM to use them.
- Needs the GAMMA modded exes (actor death callback).

VERSION HISTORY
1.1.5  - human killers listed by faction; campfire deaths get their own cause.
1.1.4  - death causes work with GAMMA's damage balancer (mutants, anomalies,
         campfires, psy no longer Unknown). Revival knockdowns keep their cause.
         Deaths before 1.1.0 get their own row.
1.1.3  - fixes PDA Hacking payouts, surrender and weapon attribution, and Guide
         color refresh. Immersive kills need a sighting or a body search. New
         outcome records get a separate campaign ID.

1.1.2  - moves Levels Visited into the Level Changes detail list and removes Fake Start.

1.1.1  - moves the three header counters to their related panels and expands the lower panels.

1.1.0  - combined storm statistics and added detailed deaths and survival outcomes.

1.0.9  - compatibility with the Statistics tab in Fatal Error 1.7.9.6.

1.0.8  - mutant pelts are excluded from PDA artefact counts, including old saves.
        The number from before installation is shown separately as unfiltered.

1.0.7  - ranks expand in Wounded Helped and Enemies Surrendered.
        Rapid ground-money pickups count separately. The artefact breakdown
        follows the game's first-pickup counter. PDA sales no longer count as
        task rewards after a fetch task.

1.0.6  - money found: two rows, "On bodies" and "In boxes, stashes and on the
         ground" (everything not found on bodies). With the PDA Hacking mod: new
         row "Extracted from hacked PDAs".
1.0.5  - money picked up from the ground (smashed boxes, "Miser's skull"
         artefact and so on) is counted: new row "Picked up from the ground".
1.0.4  - money found in stashes and boxes: one row "In stashes and boxes" (box
         money was counted as stash money, so "In other boxes" stayed 0).
1.0.3  - fix: Lua error on every revival with Revival System 1.1.0 (the revival
         statistics were not counted, other mods missed the event).
1.0.2  - immersive mode: "Times brought back" moved into the free cell of the
         statistics table.
1.0.1  - renamed to "SoC style PDA statistic window".
1.0.0  - first public release (same as 0.11.0).
0.11.0 - immersive mode shows achievements again (MCM switch); "Times brought
         back" list: how, why you went down, who helped, where you were carried.
0.10.0 - immersive mode: "Times brought back" where the death counter was, when
         Revival System 1.1.0+ is installed (hint: where you were carried).
0.9.0 - lists open in the left panel, the stalker rankings stay visible; money
        list: money found on bodies, in stashes and other boxes, biggest find.
0.8.0 - immersive mode (MCM): only what your stalker could really know; confirmed
        kills only, rank after searching the body, unknown mutants until their
        article is unlocked, source hints on the statistics.
0.7.1 - fixed: traders (Sidorovich, Forester) showed as "Mutant" in the PDA list and
        their tasks as "No giver"; fetch task rewards (paid a moment after the
        task) were missing from task rewards in the money list.
0.7.0 - lists for time in the Zone, emissions, psi-storms and money; equal table
        cells with a full grid, smaller arrows, the open list's arrow is colored;
        fixed: the death counter hint went past the PDA screen.
0.6.0 - lists for helicopters downed (by location), wounded helped and enemies
        surrendered (by faction and rank); read encyclopedia articles are darker.
0.5.0 - detail lists for PDAs, boxes, artefacts, stashes, field dressings; kills by
        weapon; totals of failed/cancelled tasks, companions lost, prisoners killed.
0.4.0 - new lists: completed tasks by faction of the giver, visits per level.
0.3.1 - fixed: crash when opening the list of people killed (0.3.0).
0.3.0 - people killed are grouped by faction: click a faction to open or close the
        list of its ranks.
0.2.0 - fixed: hints of the hidden standard tab showed up in the new tab (also over
        the kill lists and twice over achievements). New: death counter hint with the
        time in the Zone at install; MCM button to mark all articles unread.
0.1.0 - first version.
