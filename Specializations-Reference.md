<!--
Purpose: Every option on a specialization page, plus each class's settings.
Type: Reference
Audience: everyone
Prerequisites: None.
-->
The **specializations reference** lists every option on a specialization's page under **/hekili > Priorities**, and the settings each class adds for its specializations. The tables are generated from the addon. Each specialization keeps its own values, saved in the profile, except the **Performance** options, which are one value for the whole profile.

| Specialization page | |
|---|---|
| Where | **/hekili > Priorities**, then *your specialization* |
| Tabs | **Specialization Settings**, **Targeting**, **Performance**, then one page per priority |
| Saved | Per specialization, in your profile; **Performance**: once per profile |

## Specialization page options

Shown for one specialization; every specialization has the same options, with its own name in place of *your specialization*. The sections are:

- **Specialization Settings**: the priority in use (**Priority**), the box that makes this specialization the active one, the potion to recommend, the class's own settings and the box that turns recommendations off for this specialization.
  The settings are laid out in cards: Consumables (the potion, and the health at which a Healthstone or a Healing Potion is recommended) first, then the specialization's own (*your specialization* Preferences), then a card for each group of the class's settings (on Feral, the Bear Form settings). The cards fill the window: two columns when the settings fit side by side, one when the window is narrow, a setting's name above its slider when even that is too narrow. A gold dot after a setting's name marks a value changed from its default, which it names; every setting's tooltip names its default, and each card's reset icon (in its title row) puts that card's settings back to their defaults. The page opens with a header band across its full width, darker than the cards. On its left are the specialization's icon and name, then **Active** (ticked and greyed out while this specialization is the one Hekili recommends for: you switch from another specialization's page; otherwise an empty box: tick it to switch to this one) and a Disable box (no recommendations while this specialization is active). On its right are **Priority**, the drop-down with the magnifier that opens the priority, Settings, the **Show advanced settings** check box (shows each card's advanced settings, in orange, below a line, and the cards that hold only advanced settings, such as Feral's Rip and Ferocious Bite Timing; greyed out while the specialization has none; saved per profile), and Preset ([Presets](#presets)). With **Priority** set to (none) on a specialization without priority tabs, the settings each priority keeps for itself are greyed out, and their tooltip says to select a priority (with tabs, each tab names its priority and stays editable); the potion and the health thresholds stay available.
  A specialization with two or more priorities, where at least one of them reads a setting of its own, gets a row of priority tabs under the shared cards (Consumables and the health thresholds, which every priority of the specialization shares). Today that is Survival, Retribution, Affliction and Demonology, and any specialization you add a custom or imported priority to, when its priorities have settings of their own. Each tab shows the cards of that priority's own settings, with that priority's defaults; only the settings its lines read are shown. A change on a tab applies to that priority only. A tab does not change the priority Hekili uses: **Priority** in the header does. The tab of the priority in use has a gold dot, and the page opens on it. A tab you pick stays picked while the game runs, until you change **Priority**. A tab whose priority reads no settings of its own says so. On a narrow window the tabs wrap onto more rows. **Show advanced settings** covers every tab.
- **Targeting**: how enemies are counted ([How targets are counted](How-Targets-Are-Counted), [Setting up target counting](Setting-Up-Target-Counting)).
- **Performance**: **Frame Budget**, the share of each frame that working out recommendations may use, and **Forecast window (s)**, how far ahead the **Primary** and **AOE** displays look for the next ability that can be afforded. Raise the forecast window if the queue stays empty while a resource builds up. Both are saved once per profile: a change on one specialization's page applies to every specialization.

<!-- GENERATED:options-spec -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Section | Option | Type | Shown by default | Default | Values | Description |
|---|---|---|---|---|---|---|
| Targeting | Your Target | toggle | Yes | On | n/a | Your actual target is always counted as an enemy, even if you do not have a target. |
| Targeting | Count Nameplates Near You | toggle | Yes | On | n/a | If checked, enemy nameplates within the specified radius of your character will be counted as enemy targets. |
| Targeting > Nameplate Detection | Enemy Range Radius | slider | In some cases | Set per specialization | 0 to 100, step 1 | If Count Nameplates is enabled, enemies within this range will be included in target counts. |
| Targeting > Nameplate Detection | Show Enemy Nameplates | toggle | Yes | n/a | n/a | If checked, enemy nameplates will be displayed and can be used to count enemy targets. |
| Targeting > Nameplate Detection | Show All Nameplates | toggle | Yes | n/a | n/a | If checked, all enemy nameplates (rather than just your target) will be displayed and can be used to count enemy targets. |
| Targeting | Count Targets Near Your Pet | toggle | In some cases | Off | n/a | If checked and properly configured, the addon will count targets near your pet as valid targets, when your target is also within range of your pet. |
| Targeting | Count Damaged Enemies | toggle | Yes | On | n/a | If checked, targets you've damaged will be counted as a valid enemy for several seconds, distinguishing them from other enemies that you have not attacked. |
| Targeting > Damage Detection | Timeout | slider | Yes | 8 | 3 to 10, step 0.1 | Enemies will be counted until they have been ignored/undamaged for this period of time (or they die). |
| Targeting > Damage Detection | Include Enemies Damaged by Your Pets and Minions | toggle | Yes | Off | n/a | If checked, the addon will count enemies that your pets or minions have hit (or hit you) within the past several seconds. |
| Targeting > Damage Detection | Include Enemies With Your DOTs / Debuffs | toggle | Yes | Off | n/a | When checked, enemies that have your debuffs or damage-over-time effects will be counted as targets, regardless of their location on the battlefield. |
| Targeting > Damage Detection | Filter Off-Screen (Nameplate-less) Enemies | toggle | Yes | On | n/a | If checked, the damage-based target system will only count enemies that are on screen. |
| Targeting | Allow Target Swaps | toggle | Yes | Off | n/a | When target swapping is enabled, an icon may be shown when you should use an ability on a different target. |
| Targeting | Minimum Targets for Dedicated AOE Recommendations | slider | Yes | 2 | 2 to 10, step 1 | When the AOE display is shown (or AOE mode is active), its recommendations will assume that there are at least this many targets available. |
| Performance | Frame Budget | slider | Yes | 70% | 20% to 90%, step 5 | This setting determines how much time can be used to calculate recommendations. |
| Performance | Forecast window (s) | slider | Yes | 15 | 5 to 30, step 1 | How far ahead the recommendations look for the next affordable action. |

n/a: no fixed default (a keybind not set, or a value that follows the game or another option), no range, or no description. Shown by default: Yes means the option shows when this tab is open with its default settings; it can still hide when another setting changes. In some cases means it is hidden then and appears only in some cases, for example while another option is on, for a class with a pet, for one kind of entry, or with Advanced checked.
<!-- /GENERATED -->

Notes on the table:

- **Count Targets Near Your Pet** appears only for classes that have a pet ability it can use.
- **Filter by Time-to-Die** is not listed: it is always hidden on Forever, at 6 seconds by default ([How targets are counted](How-Targets-Are-Counted)).
- The **Nameplate Detection** options appear only while **Count Nameplates Near You** is checked, and **Enemy Range Radius** only once **Show Enemy Nameplates** and **Show All Nameplates** are both on. Those two settings follow the game's own nameplate settings and disappear once both are on, so they have no default here. The default of **Enemy Range Radius** is set per specialization: [Default radius by specialization](Setting-Up-Target-Counting#default-radius-by-specialization) lists it.
- A specialization with no priorities on Forever shows a notice in place of these options.

Each priority of the specialization has its own page below these tabs, with its summary, its source, its action lists and its export string. The [APL priority editor](APL-Priority-Editor) page describes them.

## Presets

A preset is a named set of a specialization's settings: the values on its cards, the shared ones (the potion among them) and each priority's own. The Preset row in the header picks one: its values replace the current ones, and a setting the preset does not hold goes back to its default. The priority in use and Disable are not part of a preset.

- The drop-down lists the built-in presets first, with a lock: Default (every setting at its default) and any a class adds for a specialization (Subtlety Rogue: Long boss fights, Slice and Dice Minimum Energy 100; its tooltip line shows while it is selected). A line follows, then your presets. Built-in presets come with Hekili Forever and follow its updates; they cannot be changed, renamed or deleted. When an update adds a built-in preset with the name of one of yours, capitals aside, yours is renamed once with a number after its name (such as *(2)*), keeping its settings, and a chat line says so.
- When the settings differ from the selected preset, its entry says *(changed)*, and Save and Revert become available. A setting put back to its default counts as unchanged. Save keeps the changes in the selected preset; on a built-in one it asks for a name and makes a new preset. Revert puts the selected preset's values back, after asking (it discards your unsaved changes).
- Picking another preset while there are unsaved changes asks first.
- The menu beside them holds Save as New Preset..., Rename... and Delete (your presets only; deleting one keeps the current settings), Export (a text to copy and share) and Import... (paste such a text: the preset is added to your list under its name, numbered when the name is taken; it is not applied until you pick it; a value for a setting this version does not have, or of the wrong kind, is left out, and the chat line says how many). A preset made by a newer version of Hekili Forever is refused until you update. A preset exported for another specialization is refused.

Presets are saved per specialization in your profile. Copying a profile copies its presets; resetting a profile keeps them, with the settings back at their defaults. After an update, a preset you saved with an older version is brought up to date the same way your current settings are.

`/hekili set preset` followed by a preset's name applies it from chat or a macro, in combat too ([Slash commands](Slash-Commands)).

## Class settings

The settings in the table below appear on **Specialization Settings** for the specializations listed. Built-in priorities read them. A setting with "(wowsims.com)" in its name is a switch of the wowsims.com rotation, with the default that wowsims.com gives it.

<!-- GENERATED:spec-settings -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Class | Specializations | Setting | Type | Default | Description |
|---|---|---|---|---|---|
| Warrior | Arms, Fury, Protection | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Warrior | Arms, Fury, Protection | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Warrior | Arms, Fury, Protection | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Warrior | Arms, Fury | Sunder Armor | choice | Help | None: never uses Sunder Armor. |
| Warrior | Arms | Heroic Strike Threshold | slider | 80 | Heroic Strike is queued once your rage is at or above this. |
| Warrior | Arms | Cleave Threshold | slider | 30 | With more than one enemy, Cleave is queued once your rage is at or above this. |
| Warrior | Arms, Fury | Use Recklessness | toggle | Off | Recommends Recklessness when another use still fits in the fight or the fight is about to end, and lines your racial and trinket cooldowns up with it. |
| Warrior | Arms | Stance Dance | toggle | On | Fights from Battle Stance. |
| Warrior | Arms | Maintain Thunder Clap | toggle | Off | Keep Thunder Clap's slow on the target, recasting it only when it is missing (that includes the levels before Mortal Strike). |
| Warrior | Arms, Fury, Protection | Stoneform Threshold | slider | 50 | Recommend Stoneform in the Defensives display when your health falls below this percent. |
| Warrior | Arms, Fury, Protection | Shatter Curse Threshold | slider | 50 | Recommend Shatter Curse in the Defensives display when your health falls below this percent. |
| Warrior | Fury | Overpower Weaving | toggle | On | Swaps to Battle Stance for Overpower when it becomes usable, then back to Berserker Stance. |
| Warrior | Fury | Heroic Strike Threshold | slider | 40 | Heroic Strike is queued once your rage is at or above this. |
| Warrior | Fury | Heroic Strike Threshold (Cooldowns Away) | slider | 60 | While neither Bloodthirst nor Whirlwind is ready within one GCD, Heroic Strike is queued once your rage is above this. |
| Warrior | Fury | Cleave Threshold | slider | 25 | With more than one enemy, Cleave is queued once your rage is at or above this. |
| Warrior | Fury | Rend Weave | toggle | On | Swaps to Battle Stance to keep Rend on a single target outside Execute range, then back to Berserker Stance. |
| Warrior | Protection | Heroic Strike Threshold | slider | 20 | Heroic Strike is queued once your rage is at or above this. |
| Warrior | Protection | Cleave Threshold | slider | 40 | With more than one enemy, Cleave is queued once your rage is at or above this. |
| Warrior | Protection | Execute Swap | toggle | Off | Below 20% target health, swaps to Berserker Stance for Execute. |
| Warrior | Protection | Use Recklessness | toggle | Off | Recommends Recklessness below 20% target health, in Berserker Stance (turn on Execute Swap). |
| Warrior | Protection | Maintain Demoralizing Shout | toggle | Off | Keep Demoralizing Shout on the target, as a raid tank does. |
| Warrior | Protection | Last Stand Threshold | slider | 40 | Recommend Last Stand in the Defensives display when your health falls below this percent. |
| Warrior | Protection | Shield Wall Threshold | slider | 35 | Recommend Shield Wall in the Defensives display when your health falls below this percent. |
| Druid | Balance, Feral, Guardian | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Druid | Balance, Feral, Guardian | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Druid | Balance, Feral, Guardian | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Druid | Balance | Barkskin Threshold | slider | 50 | Recommend Barkskin in the Defensives display when your health falls below this percent. |
| Druid | Feral, Guardian | Always Behind | toggle | Off | Hekili assumes you are always behind the target. |
| Druid | Feral, Guardian | Bleed-Immune Target | toggle | Off | Hekili treats your target as immune to bleeds: no Rip, Rake or Lacerate, and Ferocious Bite or Swipe instead. |
| Druid | Feral, Guardian | Barkskin Threshold (Cat Form) | slider | 50 | Recommend Barkskin in the Defensives display when your health falls below this percent while in Cat Form. |
| Druid | Feral, Guardian | Rip Combo Points | slider | 4 | The combo points Rip is applied with. |
| Druid | Feral, Guardian | Preferred Rip Combo Points | slider | 5 | The combo points Rip waits for while one more builder still leaves energy for it, unless you have 2 points in Blood Frenzy without Shifting Power. |
| Druid | Feral, Guardian | Rip Minimum Time to Die | slider | 8 | No new Rip once the target has less than this left to live; below it, the fight-end Ferocious Bite is used instead. |
| Druid | Feral, Guardian | Rake Minimum Time to Die | slider | 3 | No new Rake once the target has less than this left to live. |
| Druid | Feral, Guardian | Ferocious Bite Minimum Combo Points | slider | 5 | The combo points Ferocious Bite needs without Blood Frenzy. |
| Druid | Feral, Guardian | Ferocious Bite Combo Points (Frenzy) | slider | 4 | The combo points Ferocious Bite needs with Blood Frenzy. |
| Druid | Feral, Guardian | Ferocious Bite Minimum Rip Time | slider | 4 | The time Rip must have left on the target before a Ferocious Bite, without Blood Frenzy. |
| Druid | Feral, Guardian | Ferocious Bite Rip Time (Frenzy) | slider | 4 | The time Rip must have left on the target before a Ferocious Bite, with Blood Frenzy. |
| Druid | Feral, Guardian | Ferocious Bite Fight-End Combo Points | slider | 5 | The combo points of the last Ferocious Bite before the target dies. |
| Druid | Feral, Guardian | Bleed-Immune Ferocious Bite Combo Points | slider | 5 | With Bleed-Immune Target on, the combo points Ferocious Bite is used at; builders stop there. |
| Druid | Feral, Guardian | Ferocious Bite Energy | slider | 75 | The energy pooled before a Ferocious Bite. |
| Druid | Feral, Guardian | Ferocious Bite Energy (Frenzy 1) | slider | 85 | The energy pooled before a Ferocious Bite with 1 point in Blood Frenzy. |
| Druid | Feral, Guardian | Ferocious Bite Energy (Frenzy 2) | slider | 65 | The energy pooled before a Ferocious Bite with 2 points in Blood Frenzy. |
| Druid | Feral, Guardian | Ferocious Bite Reduced Energy | slider | 60 | The lower energy pooled before a Ferocious Bite at 5 combo points. |
| Druid | Feral, Guardian | Ferocious Bite Clearcasting Energy | slider | 45 | The energy pooled before a Ferocious Bite while Clearcasting is up. |
| Druid | Feral, Guardian | Bleed-Immune Ferocious Bite Energy | slider | 95 | With Bleed-Immune Target on, the energy pooled before a Ferocious Bite. |
| Druid | Feral, Guardian | Builder Energy | slider | 60 | The energy at which a builder that costs energy is used once combo points are pooled. |
| Druid | Feral, Guardian | Builder Energy (Cheap Claw) | slider | 65 | The builder energy instead while Reduced Claw and Rake Cost is up, in a build with Shifting Power and neither Blood Frenzy nor Shredding Attacks. |
| Druid | Feral, Guardian | Builder Energy (Fast Cooldown) | slider | 70 | The builder energy instead while the cooldown of Shifting Power is under 8 seconds (the 272427), in a build with neither Blood Frenzy nor Shredding Attacks, outside a short fight. |
| Druid | Feral, Guardian | Pooling Combo Points | slider | 4 | Below these combo points a builder is used whatever your energy; from them on it waits for the builder energy. |
| Druid | Feral | Minimum Rip Time | slider | 2 | In a short fight with Claw, the time Rip must have left on the target before a Ferocious Bite. |
| Druid | Feral | Length Limit | slider | 60 | A fight this long or shorter counts as a short fight. |
| Druid | Feral, Guardian | Shifting Power Energy | slider | 53 | Shifting Power is used at or below this energy. |
| Druid | Feral, Guardian | Shifting Power Energy (Fast Cooldown) | slider | 48 | Shifting Power is used at or below this energy instead while its cooldown is under 8 seconds (the 272427), in a build with neither Blood Frenzy nor Shredding Attacks, outside a short fight. |
| Druid | Feral, Guardian | Innervate Mana Threshold | slider | 1400 | Innervate is used below this mana. |
| Druid | Feral, Guardian | Innervate Minimum Fight Time | slider | 15 | Innervate is used only while the fight has at least this long left. |
| Druid | Feral, Guardian | Bleed-Immune Swipe Rage | slider | 30 | With Bleed-Immune Target on, the rage Swipe needs against fewer than three enemies. |
| Druid | Feral, Guardian | Maintain Demoralizing Roar | toggle | Off | Keep Demoralizing Roar on the target, as a raid tank does, and recast it only when it is missing (that includes the levels before Lacerate). |
| Druid | Feral, Guardian | Barkskin Threshold (Bear Form) | slider | 60 | Recommend Barkskin in the Defensives display when your health falls below this percent while in Bear Form. |
| Druid | Feral, Guardian | Frenzied Regeneration Threshold | slider | 28 | Recommend Frenzied Regeneration in the Defensives display when your health falls below this percent. |
| Druid | Guardian | Short Fight Rip Time | slider | 2 | In a short fight with Claw, the time Rip must have left on the target before a Ferocious Bite. |
| Druid | Guardian | Short Fight Length | slider | 60 | A fight this long or shorter counts as a short fight. |
| Rogue | Assassination, Combat, Subtlety | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Rogue | Assassination, Combat, Subtlety | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Rogue | Assassination, Combat, Subtlety | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Rogue | Assassination, Combat, Subtlety | Evasion Threshold | slider | 50 | Recommend Evasion in the Defensives display when your health falls below this percent. |
| Rogue | Assassination, Combat, Subtlety | Stoneform Threshold | slider | 50 | Recommend Stoneform in the Defensives display when your health falls below this percent. |
| Rogue | Assassination, Combat, Subtlety | Shatter Curse Threshold | slider | 50 | Recommend Shatter Curse in the Defensives display when your health falls below this percent. |
| Rogue | Assassination, Combat, Subtlety | Use Backstab | toggle | Off | Builds combo points with Backstab, keeps Hemorrhage on the target and spends 4 combo points on Eviscerate, for a dagger in your main hand. |
| Rogue | Assassination, Combat, Subtlety | Use Expose Armor | toggle | Off | Keeps Expose Armor on the target and holds your other finishers while it needs refreshing, for when your raid assigns it to you. |
| Rogue | Assassination, Combat, Subtlety | Start in Stealth | toggle | Off | Recommends Stealth before the pull. |
| Rogue | Assassination, Combat, Subtlety | Use Ambush Opener | toggle | Off | Opens the fight with Ambush when you start in Stealth. |
| Rogue | Assassination, Combat, Subtlety | Use Vanish for Damage | toggle | On | Recommends Vanish during the fight, then Garrote from the Stealth it gives, while Garrote's effect is not on the target. |
| Rogue | Assassination, Combat, Subtlety | Prioritise Slice and Dice | toggle | Off | Refreshes Slice and Dice before your damage finishers. |
| Rogue | Assassination, Combat, Subtlety | Slice and Dice Minimum Energy | slider | 0 | With Death Mark, waits for this much energy before Slice and Dice. |
| Rogue | Assassination, Combat, Subtlety | Slice and Dice Combo Point Cap | slider | 3 | With Death Mark, casts Slice and Dice at up to this many combo points. |
| Rogue | Assassination, Combat, Subtlety | Slice and Dice Only With Bleeds | toggle | Off | With Death Mark, casts Slice and Dice only while Garrote, Death Mark and Rupture are all on the target. |
| Rogue | Assassination, Combat, Subtlety | 7676 During Death Mark | toggle | Off | With Death Mark, uses 7676 at 25 energy or less while Death Mark is on the target and you have fewer than 3 combo points, in place of its usual timing. |
| Rogue | Assassination, Combat, Subtlety | 7676 Only During Eureka! | toggle | Off | With Eureka!, uses 7676 only while Eureka! |
| Rogue | Assassination, Combat, Subtlety | Shank Energy Cap | slider | 80 | Uses Shank only at or below this much energy. |
| Rogue | Assassination, Combat, Subtlety | No Wait for Slice and Dice or Death Mark | toggle | Off | Uses your trinkets, racial abilities and the other cooldowns the priority saves for Slice and Dice or Death Mark as soon as they are ready. |
| Rogue | Assassination, Combat, Subtlety | Preparation Energy Cap | slider | 75 | Uses Preparation only at or below this much energy. |
| Rogue | Assassination, Combat, Subtlety | Preparation After Vanish | toggle | Off | Also waits for Vanish to be on cooldown before Preparation. |
| Paladin | Protection, Retribution | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Paladin | Protection, Retribution | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Paladin | Protection, Retribution | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Paladin | Protection, Retribution | Divine Shield Threshold | slider | 20 | Recommend Divine Shield in the Defensives display when your health falls below this percent. |
| Paladin | Protection, Retribution | Divine Protection Threshold | slider | 20 | Recommend Divine Protection in the Defensives display when your health falls below this percent. |
| Paladin | Protection, Retribution | Lay on Hands Threshold | slider | 15 | Recommend Lay on Hands in the Defensives display when your health falls below this percent. |
| Paladin | Protection, Retribution | Stoneform Threshold | slider | 50 | Recommend Stoneform in the Defensives display when your health falls below this percent. |
| Paladin | Retribution | Delay Major Cooldowns | slider | 0 | Holds your major cooldowns until this many seconds into the fight. |
| Paladin | Retribution | Assigned Judgement | choice | None | The Judgement your raid assigned you: its seal is cast before the pull and judged on your way in, then you switch to your own seals. |
| Paladin | Retribution | Assigned Aura | choice | Retribution Aura | The aura you turn on before the pull. |
| Paladin | Retribution | Seal | choice | Both | Which seal you keep up. |
| Shaman | Elemental, Enhancement | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Shaman | Elemental, Enhancement | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Shaman | Elemental, Enhancement | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Shaman | Elemental, Enhancement | Stoneform Threshold | slider | 50 | Recommend Stoneform in the Defensives display when your health falls below this percent. |
| Shaman | Elemental, Enhancement | Shatter Curse Threshold | slider | 50 | Recommend Shatter Curse in the Defensives display when your health falls below this percent. |
| Shaman | Elemental | Shield | choice | Water Shield | The shield you put up before the pull. |
| Shaman | Elemental | Water Shield Refresh | toggle | Off | Recasts Water Shield in combat once it is gone, while your mana is under Water Shield Refresh Threshold. |
| Shaman | Elemental | Water Shield Refresh Threshold | slider | 20 | With Water Shield Refresh on, Water Shield is recast in combat while your mana is under this share of your maximum. |
| Hunter | Beast Mastery, Marksmanship, Survival | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Hunter | Beast Mastery, Marksmanship, Survival | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Hunter | Beast Mastery, Marksmanship, Survival | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Hunter | Beast Mastery, Marksmanship, Survival | Deterrence Threshold | slider | 35 | Recommend Deterrence in the Defensives display when your health falls below this percent. |
| Hunter | Beast Mastery, Marksmanship, Survival | Stoneform Threshold | slider | 50 | Recommend Stoneform in the Defensives display when your health falls below this percent. |
| Hunter | Beast Mastery, Marksmanship, Survival | Shatter Curse Threshold | slider | 50 | Recommend Shatter Curse in the Defensives display when your health falls below this percent. |
| Hunter | Beast Mastery, Marksmanship, Survival | Use Multi-Shot | toggle | Off | Recommends Multi-Shot in the rotation. |
| Hunter | Beast Mastery, Marksmanship, Survival | Use Aimed Shot | toggle | On | Recommends Aimed Shot in the rotation. |
| Hunter | Beast Mastery, Marksmanship, Survival | Use Sniper Shot | toggle | On | Recommends Sniper Shot before the pull and in the rotation. |
| Hunter | Beast Mastery | Use Summon Hawk | toggle | On | Recommends Summon Hawk in the rotation. |
| Hunter | Beast Mastery, Marksmanship, Survival | Use Arcane Shot | toggle | On | Recommends Arcane Shot in the rotation. |
| Hunter | Marksmanship, Survival | Use Summon Hawk | toggle | Off | Recommends Summon Hawk in the rotation. |
| Hunter | Survival | Rapid Fire at the Pull | toggle | Off | Opens the fight with Rapid Fire; off, Rapid Fire waits 5 seconds into the fight. |
| Mage | Arcane, Fire, Frost | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Mage | Arcane, Fire, Frost | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Mage | Arcane, Fire, Frost | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Mage | Arcane, Fire, Frost | Ice Block Threshold | slider | 15 | Recommend Ice Block in the Defensives display when your health falls below this percent. |
| Mage | Arcane, Fire, Frost | Ice Barrier Threshold | slider | 60 | Recommend Ice Barrier in the Defensives display when your health falls below this percent. |
| Mage | Arcane, Fire, Frost | Mana Shield Threshold | slider | 35 | Recommend Mana Shield in the Defensives display when your health falls below this percent. |
| Mage | Arcane, Fire, Frost | Shatter Curse Threshold | slider | 50 | Recommend Shatter Curse in the Defensives display when your health falls below this percent. |
| Priest | Shadow | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Priest | Shadow | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Priest | Shadow | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Priest | Shadow | Prefer Starshards | toggle | Off | Shadow only, and only when you know Starshards (the Night Elf racial). |
| Priest | Shadow | Use Vampiric Embrace | toggle | Off | Recommends Vampiric Embrace in the rotation. |
| Priest | Shadow | Inner Focus on Starshards | toggle | Off | Shadow only, and only when you know Starshards (the Night Elf racial) and Inner Focus. |
| Priest | Shadow | Power Word: Shield Threshold | slider | 50 | Recommend Power Word: Shield in the Defensives display when your health falls below this percent. |
| Priest | Shadow | Desperate Prayer Threshold | slider | 40 | Recommend Desperate Prayer in the Defensives display when your health falls below this percent. |
| Priest | Shadow | Stoneform Threshold | slider | 50 | Recommend Stoneform in the Defensives display when your health falls below this percent. |
| Warlock | Affliction, Demonology, Destruction | Healthstone Threshold | slider | 30 | Recommend Healthstone in the Defensives display when your health falls below this percent. |
| Warlock | Affliction, Demonology, Destruction | Healing Potion Threshold | slider | 25 | Recommend Healing Potion in the Defensives display when your health falls below this percent. |
| Warlock | Affliction, Demonology, Destruction | Defensive Item Threshold | slider | 50 | Recommend a defensive on-use item you wear (a trinket or other gear) in the Defensives display when your health falls below this percent. |
| Warlock | Affliction, Demonology, Destruction | Assigned Curse | choice | Curse of the Elements | The curse the wowsims.com priority keeps on the target (wowsims's Curses option). |
| Warlock | Affliction, Demonology, Destruction | Death Coil Threshold | slider | 35 | Recommend Death Coil in the Defensives display when your health falls below this percent. |
| Warlock | Affliction, Demonology, Destruction | Shatter Curse Threshold | slider | 50 | Recommend Shatter Curse in the Defensives display when your health falls below this percent. |
| Warlock | Affliction | Bane of Doom Minimum Time to Die | slider | 60 | Bane of Doom is cast only on a target with at least this long left to live. |

n/a: no description.
<!-- /GENERATED -->

A class setting can also be changed from chat or a macro with `/hekili set spec`, followed by the setting's name and a value. `/hekili help` lists the current specialization's settings by name, with their values. For example, for a Druid:

```text
/hekili set spec behind on
```

## See also

- [Choosing a priority](Choosing-A-Priority)
- [Pack settings](Pack-Settings): how a class addon declares a setting
