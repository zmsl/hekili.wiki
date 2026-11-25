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

- **Specialization Settings**: the priority in use (**Priority**), the button that makes this specialization the active one, the potion to recommend, the class's own settings and the switch that turns recommendations off for this specialization.
- **Targeting**: how enemies are counted ([How targets are counted](How-Targets-Are-Counted), [Setting up target counting](Setting-Up-Target-Counting)).
- **Performance**: **Frame Budget**, the share of each frame that working out recommendations may use, and **Forecast window (s)**, how far ahead the **Primary** and **AOE** displays look for the next ability that can be afforded. Raise the forecast window if the queue stays empty while a resource builds up. Both are saved once per profile: a change on one specialization's page applies to every specialization.

<!-- GENERATED:options-spec -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Section | Option | Type | Shown by default | Default | Values | Description |
|---|---|---|---|---|---|---|
| Specialization Settings | Priority | choice | Yes | Set per specialization | The specialization's own | The addon will use the selected package when making its priority recommendations. |
| Specialization Settings | Activate *your specialization* | button | In some cases | n/a | n/a | Recommend for *your specialization* from now on. |
| Specialization Settings | Potion | choice | Yes | Set per specialization | The specialization's own | Unless otherwise specified in the priority, the selected potion will be recommended. |
| Specialization Settings | Disable *your specialization* | toggle | Yes | Off | n/a | No recommendations while this specialization is active. |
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
- **Filter by Time-to-Die** is not listed: it is always hidden on Forever, because only the current target's time to die is estimated, so the time until another enemy dies is unknown.
- The **Nameplate Detection** options appear only while **Count Nameplates Near You** is checked, and **Enemy Range Radius** only once **Show Enemy Nameplates** and **Show All Nameplates** are both on. Those two settings follow the game's own nameplate settings and disappear once both are on, so they have no default here. The default of **Enemy Range Radius** is set per specialization: [Default radius by specialization](Setting-Up-Target-Counting#default-radius-by-specialization) lists it.
- A specialization with no priorities on Forever shows a notice in place of these options.

Each priority of the specialization has its own page below these tabs, with its summary, its source, its action lists and its export string. The [APL priority editor](APL-Priority-Editor) page describes them.

## Class settings

The settings in the table below appear on **Specialization Settings** for the specializations listed. Built-in priorities read them. A setting with "(wowsims.com)" in its name is a switch of the wowsims.com rotation, with the default that wowsims.com gives it.

<!-- GENERATED:spec-settings -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Class | Specializations | Setting | Type | Default | Description |
|---|---|---|---|---|---|
| Warrior | Arms, Fury, Protection | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Warrior | Arms, Fury, Protection | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Warrior | Arms, Fury | Recklessness (wowsims.com) | toggle | Off | The wowsims.com priority's Recklessness ON/OFF switch (its default in wowsims's own APL). |
| Warrior | Arms | Stance Dance (wowsims.com) | toggle | Off | The wowsims.com priority's Stance Dance ON/OFF switch (its default in wowsims's own APL). |
| Warrior | Arms | Maintain Thunder Clap | toggle | Off | Keep Thunder Clap's slow on the target, recasting it only when it is missing (that includes the levels before Mortal Strike). |
| Warrior | Fury | Rend Weave (wowsims.com) | toggle | On | The wowsims.com priority's Rend Weave ON/OFF switch (its default in wowsims's own APL). |
| Warrior | Protection | Maintain Demoralizing Shout | toggle | Off | Keep Demoralizing Shout on the target, as a raid tank does. |
| Warrior | Protection | Spell 12975: once health is under (%) | slider | 40 | The priority shows Spell 12975 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Warrior | Protection | Spell 871: once health is under (%) | slider | 35 | The priority shows Spell 871 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Warrior | Protection | Spell 20594: once health is under (%) | slider | 50 | The priority shows Spell 20594 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Warrior | Protection | Spell 1299026: once health is under (%) | slider | 50 | The priority shows Spell 1299026 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Druid | Balance, Feral, Guardian | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Druid | Balance, Feral, Guardian | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Druid | Balance, Feral, Guardian | Always Behind | toggle | Off | Hekili assumes you are always behind the target. |
| Druid | Balance | Spell 22812: once health is under (%) | slider | 50 | The priority shows Spell 22812 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Druid | Feral, Guardian | Spell 22812 (Spell 768): once health is under (%) | slider | 50 | The priority shows Spell 22812 (Spell 768) in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Druid | Feral, Guardian | Maintain Demoralizing Roar | toggle | Off | Keep Demoralizing Roar on the target, as a raid tank does, and recast it only when it is missing (that includes the levels before Lacerate). |
| Druid | Feral, Guardian | Spell 22812 (Spell 5487): once health is under (%) | slider | 60 | The priority shows Spell 22812 (Spell 5487) in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Druid | Feral, Guardian | Spell 22842: once health is under (%) | slider | 25 | The priority shows Spell 22842 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Rogue | Assassination, Combat, Subtlety | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Rogue | Assassination, Combat, Subtlety | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Rogue | Assassination, Combat, Subtlety | Spell 5277: once health is under (%) | slider | 50 | The priority shows Spell 5277 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Paladin | Protection, Retribution | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Paladin | Protection, Retribution | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Paladin | Protection, Retribution | Spell 642: once health is under (%) | slider | 20 | The priority shows Spell 642 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Paladin | Protection, Retribution | Spell 633: once health is under (%) | slider | 15 | The priority shows Spell 633 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Paladin | Protection | Spell 20594: once health is under (%) | slider | 50 | The priority shows Spell 20594 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Shaman | Elemental, Enhancement | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Shaman | Elemental, Enhancement | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Hunter | Beast Mastery, Marksmanship, Survival | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Hunter | Beast Mastery, Marksmanship, Survival | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Hunter | Beast Mastery, Marksmanship, Survival | Spell 19263: once health is under (%) | slider | 35 | The priority shows Spell 19263 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Mage | Arcane, Fire, Frost | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Mage | Arcane, Fire, Frost | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Mage | Arcane, Fire, Frost | Spell 11958: once health is under (%) | slider | 15 | The priority shows Spell 11958 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Priest | Discipline, Shadow | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Priest | Discipline, Shadow | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Priest | Discipline, Shadow | Spell 17: once health is under (%) | slider | 50 | The priority shows Spell 17 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Priest | Discipline, Shadow | Spell 13908: once health is under (%) | slider | 40 | The priority shows Spell 13908 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Priest | Shadow | Prefer Starshards | toggle | Off | Shadow only, and only when you know Starshards (the Night Elf racial). |
| Warlock | Affliction, Demonology, Destruction | Healthstone: once health is under (%) | slider | 30 | The priority shows Healthstone in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Warlock | Affliction, Demonology, Destruction | Healing Potion: once health is under (%) | slider | 25 | The priority shows Healing Potion in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |
| Warlock | Affliction, Demonology, Destruction | Assigned Curse | choice | Curse of the Elements | The curse the wowsims.com priority keeps on the target (wowsims's Curses option). |
| Warlock | Affliction, Demonology, Destruction | Spell 6789: once health is under (%) | slider | 35 | The priority shows Spell 6789 in the Defensives display once your health is under this percentage (Hekili reads it in 1% steps), and only while Hekili can read your health in combat. |

n/a: no description.
<!-- /GENERATED -->

A class setting can also be changed from chat or a macro with `/hekili set spec`, followed by the setting's name and a value. `/hekili help` lists the current specialization's settings by name, with their values. For example, for a Druid:

```text
/hekili set spec behind on
```

## See also

- [Choosing a priority](Choosing-A-Priority)
- [Pack settings](Pack-Settings): how a class addon declares a setting
