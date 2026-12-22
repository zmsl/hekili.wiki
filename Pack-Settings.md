<!--
Purpose: RegisterSetting, toggle and choice settings, how a priority reads settings.x.
Type: Reference
Audience: Lua developers
Prerequisites: [Pack API reference](Pack-API-Reference).
-->
A **class setting** is an option a class pack adds to its specializations' options pages, such as the Druid's Always Behind. The class pack registers it with `RegisterSetting`, the player changes it on the spec's page or with `/hekili set`, and priorities and class pack code read it as `settings.<key>`. This page describes the call, the kinds of setting, how each layer reads a setting, and lists every class setting the class packs ship.

| Class settings | |
|---|---|
| Call | `kit:RegisterSetting(key, default, option, specKey, ...)` |
| Defined in | `src/Hekili/Engine/Schema/Spec.lua` |
| Kinds | Toggle (`"toggle"`), number (`"range"`), choice (`"select"`) |
| Shown on | The specialization's page under **Priorities** |
| Read as | `settings.<key>` in a priority, a `handler`, a `now` or a `usable` |
| Saved | Per priority (a shared content setting: per specialization), in the player's profile, only once the player changes it |

## RegisterSetting

```lua
kit:RegisterSetting(key, default, option, specKey, ...)
```

| Parameter | Meaning |
|---|---|
| `key` | The setting's key: what `settings.<key>` reads and what the profile stores |
| `default` | The value until the player changes it. Never a table: a priority's own default goes in `defaults`. |
| `option` | An AceConfig option table: `type`, `name`, `desc`, `width` and, for a choice, `values` and `sorting`. The extra fields are described below. |
| `specKey, ...` | The specs that get the setting, by key. Without any, every supported spec gets it. An unknown key is an error. |

Called on the class kit, the setting is registered on each wanted spec with its own copy of `option`, so each spec keeps its own value. From `src/Hekili_Druid/Druid.lua`:

```lua
local behind = {
    type = "toggle",
    name = L["Always Behind"],
    desc = L["Hekili assumes you are always behind the target. ..."],
    width = "full",
}
spec:RegisterSetting("behind", false, behind, "feral", "balance")
```

The `name` and `desc` are player text, so they are written as `L["..."]`.

### Extra option fields

These fields of `option` are read by the core and removed before the table reaches AceConfig. Each is checked when the class pack loads; a wrong one raises an error naming the setting.

| Field | Meaning |
|---|---|
| `section` | `{ name, desc }`: the card the setting sits in; the options page opens a section, with a header and a line of text, before this setting |
| `defaults` | `{ [priority id] = value }` (a built-in priority's id, its class file's `RegisterPackIDs`): that priority's default instead of `default`. Each value has the type of `default`; a choice's is one of its candidates. |
| `advanced` | `true`: an advanced setting |
| `unit` | The kind of unit the value is in: `"seconds"`, `"percent"`, `"combo_points"`, or a resource whose name the game gives (`"energy"`, `"rage"`, `"mana"`, `"focus"`, `"runic_power"`). Never a translated word: the settings page names it in the player's language (a resource by the game's own name) on its own line of the tooltip ("Entered in seconds.") and in the default ("Default: 60 seconds", a count in the singular at 1: "1 combo point"); the value box shows the number only |
| `item` | An item ID: the item the setting is for (the Healthstone's 5509). The settings page draws the ability's name in the label as that item's icon and name, the way a spell is drawn. |
| `spell` | An ability key of the class or the shared content: the setting's label shows that ability's icon and in-game name (a spell's icon, an item's list label) where the label names it. Text that names a spell, in the label, the description, a card title or a drop-down entry, writes the kit's token `{spell:<id>}` for it (`L["Maintain {spell:99}"]`), and an item `{item:<id>}`: the settings page draws the client's own icon and name, in every language, so no string and no translation types a spell name. A translation keeps each token of its English text (`python3 tools/locales.py --check` fails otherwise) |
| `spells` | A choice's `{ [value] = ability key }`: that value's drop-down entry shows the ability's icon and in-game name (each value must be one of `values`) |

The test harness's own values (a raid boss's maintenance debuffs on) are not part of the registration: the harness sets them on its test profile (`tests/Forever/helpers/harness_settings.lua`, which the loop writes after each boot).

From `src/Hekili_Druid/Druid.lua`: keeping Demoralizing Roar on the target is off in game.

```lua
local roar = {
    type = "toggle",
    name = L["Maintain {spell:99}"], -- the token: the client's icon and name of Demoralizing Roar
    spell = "demoralizing_roar", -- the setting's ability: its icon where the label names it
    desc = L["Keep {spell:99} on the target, as a raid tank does, ..."],
    width = "full",
}
spec:RegisterSetting("maintain_demoralizing_roar", false, roar, "guardian")
```

## String tokens

One resolver serves every Hekili string that names something the client owns. A token is `{kind:argument}` in an already translated string: `{spell:99}` and `{item:5}` become the client's icon and name, in every language. The settings page draws the icon; chat shows the plain name. A token the resolver does not know, or whose argument its kind cannot read, stays as written.

Core resolves with `Hekili:ResolveTokens(text)` (or `Hekili:ResolveTokens(text, "plain")` for names without icons), which returns the text and whether the client is still loading something. A new kind is one call, `Hekili:RegisterToken(kind, fn, plainFn)`: `fn(argument)` returns the markup, nil while the client has not loaded it, or false to leave the token as written; `plainFn` is the same without an icon (without it `fn` serves both). Registering a kind twice raises an error. The locale check (`python3 tools/locales.py --check`) requires a translation to keep every `{kind:argument}` token of its English text.

## Kinds of setting

- Toggle, `type = "toggle"`: true or false. `/hekili set spec <key>` flips the value in force; `on` or `off` sets it.
- Number, `type = "range"` with `min`, `max` and `step`: `/hekili set spec <key> <number>` sets it within its range.
- Choice, `type = "select"`: one of several candidates. `values` maps each candidate key to the name shown, and `sorting` lists their order. The default and each of `defaults` must be candidates, or `RegisterSetting` raises an error. The options page shows a dropdown, and `/hekili set spec <key> <candidate>` sets it.

From `src/Hekili_Warlock/Warlock.lua`, shortened:

```lua
spec:RegisterSetting("assigned_curse", "elements", {
    type = "select",
    name = L["Assigned Curse"],
    desc = L["The curse the wowsims.com priority keeps on the target ..."],
    values = { -- a curse's entry is its token: the page draws the client's own icon and name
        elements = "{spell:440892}",
        recklessness = "{spell:704}",
        weakness = "{spell:702}",
        nocurse = L["No Curse"],
    },
    width = "full",
})
```

## Reading a setting

Every setting's tooltip on the specialization's page ends with a dim line `In APL: settings.<key>`, the text a priority line reads it by; the Potion has it too (`settings.potion`: nil while unset, the string `"default"` once Default is picked from another potion; the drop-down does nothing when the entry it already shows is picked again). The page's Priority and Disable controls have none: they are the specialization's own options, not settings a priority line is written against.

A priority line reads `settings.<key>`. A toggle reads as true or false, a number as the number, and a choice as its candidate key, compared with a quoted string. From the Warlock's generated priorities, shortened:

```simc
actions+=/curse_of_recklessness,if=settings.assigned_curse='recklessness'&...
```

The script language passes a quoted string through as it is, so a candidate key may contain any name.

Class pack code reads the same name in both layers:

- **In the simulation** (a `handler`, a `usable`, a state expression), `settings.<key>` reads the active spec's value under its selected priority.
- **In the belief** (a `now`, a window's evaluator), `settings.<key>` reads a plain copy of the same values.

The core keeps one table of those values (`Hekili.Engine.effective`) and rebuilds it, with the belief's copy, when a setting is changed, the spec or its priority changes, or the profile changes.

## Where a value is saved

Nothing is saved until the player changes a setting; an unset setting reads its default, so a changed default reaches every player who never changed it. A value is saved for the priority it was set under, in `specs[<spec id>].packSettings[<priority id>]`, so each priority of a spec keeps its own. A priority's id never changes: a built-in's is written by hand in its class file (`spec:RegisterPackIDs({ [<name>] = "<class>-<spec>-wowsims" })`, beside the generated `RegisterPack` blocks), a custom one's is made once (`custom-<name as a slug>`, a number added if taken) and saved in the priority (`packs[<name>].id`). A setting the shared content registers on every spec (the Healthstone and Healing Potion thresholds), and every health threshold made with `HealthOption` (the class defensives, such as Divine Shield or Shield Wall), is common to the spec's priorities and saved in `specs[<spec id>].settings`. Copying a priority copies its values to the copy's new id, renaming one changes nothing (the id stays) and deleting one removes them. An imported priority keeps the id it carries unless another priority holds it; one imported over a priority of the same name keeps that priority's values when it carries that priority's id or no id. One imported over a built-in's name gets a custom id; the built-in's values stay under the built-in's id and return with it when it is restored. The saved values migrate in numbered steps (`Hekili.Engine.STORE_STEPS`, the spec's `settingsStore` marker): 1 moves values saved before the store under each priority, 2 moves values saved under a priority's name onto its id. When an update retires a built-in priority, its values go to the priority that replaces it (the spec's default; with none, every remaining priority of the spec), where that priority has none of its own.

A spec's presets ([Presets](Specializations-Reference#presets)) are saved beside those values, in `specs[<spec id>].presets`: `list[<name>] = { settings, packSettings, potion, store }` (the same two layers and the spec's potion choice, only the values set, and the store marker they were saved at) and `selected`, the one the values came from. Every store step runs on each saved preset too, from its own marker, and a retired built-in priority's values go to its successor inside each saved preset as they do in the current values. Copying or deleting a priority acts on the current values only: a copy starts with no values in the saved presets, and a deleted priority's values stay in them unused (its id is never given to another priority). A preset's "changed" mark compares the values with a value equal to its current default counted as unset. A class declares a built-in preset with `spec:RegisterPreset(name, { settings = { [key] = value }, packSettings = { [priority id] = { [key] = value } }, potion = <potion key>, desc = <one line, shown in the Preset tooltip while it is selected> })` (on the class kit: every supported spec, or the spec keys after the table); `name` is English and the class's string table labels it, as a priority's name. Built-in presets are never saved; every spec has the core's **Default** first. A saved preset a newer built-in names (any case) is renamed once to the first free `<name> (n)` at login.

`/hekili set spec <key>` changes the value under the active priority. It takes the exact key, else the one key the text begins; when the text begins several keys, it lists them and changes nothing.

Each spec keeps its own value, and `settings.<key>` always reads the active spec's. A setting that another spec's imported lists read must therefore also be registered on the importing spec; the Druid registers `behind` on Guardian, and `maintain_demoralizing_roar` on Feral, each under a section that names where it comes from.

The wowsims translator turns some of wowsims's switches into settings whose keys start with `wowsims_`; the class file registers each one ([Pack translator rules](Pack-Translator-Rules)).

### Generated settings

A wowsims APL constant a class declares in `tools/wowsims/settings/<class>.lua` (its `var`, the wowsims variable's name) is read by the translated lines as `settings.<key>` ([Pack translator rules](Pack-Translator-Rules), rule 26). `make wowsims-settings` (`tools/wowsims/settings.lua`) writes the class file's registrations between the `-- BEGIN generated settings` and `-- END generated settings` lines, outside the priority blocks: each setting on the specs whose built-in priorities read it (an importing priority reads its source's too), its `default` the value at the spec's pinned wowsims version in the spec's default priority, `defaults` for each other priority whose value differs. The declaration holds the label (`importName`: its label in an import's card, whose title does not say the setting's own card), tooltip, card (`sections`), `spell`, `advanced`, `unit` and range; never the defaults. A choice (rule 27: `values`, `labels`, `spells` and its `shows`, `reads` or `casts` targets) is written as a `select`; its default is the pinned value unless the declaration gives `default`, and a spec that reads a setting only through an imported priority shows it in the declaration's `imports` card for that source (Feral's Bear Form card, Guardian's Cat Form card), after the spec's own cards. Edit the declaration, run `make wowsims-packs`, `make packs` and `make wowsims-settings`; `tests/Forever/settings_generated_spec.lua` checks the block is current, every setting is read, each default is in its range and the text is player text.

## Every class setting

The table below lists every class setting the shipped class packs register, generated from the class files.

<!-- GENERATED:pack-settings -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Class | Specializations | Key | Label | Type | Default |
|---|---|---|---|---|---|
| Warrior | Arms, Fury, Protection | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Warrior | Arms, Fury, Protection | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Warrior | Arms, Fury, Protection | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Warrior | Arms, Fury | `sunder_armor` | Sunder Armor | choice | Help |
| Warrior | Arms | `heroic_strike_rage` | Heroic Strike Threshold | slider | 80 |
| Warrior | Arms | `cleave_rage` | Cleave Threshold | slider | 30 |
| Warrior | Arms, Fury | `wowsims_recklessness` | Use Recklessness | toggle | Off |
| Warrior | Arms | `wowsims_stance_dance` | Stance Dance | toggle | On |
| Warrior | Arms | `maintain_thunder_clap` | Maintain Thunder Clap | toggle | Off |
| Warrior | Arms, Fury, Protection | `stoneform_health` | Stoneform Threshold | slider | 50 |
| Warrior | Arms, Fury, Protection | `shatter_curse_health` | Shatter Curse Threshold | slider | 50 |
| Warrior | Fury | `overpower_weaving` | Overpower Weaving | toggle | On |
| Warrior | Fury | `heroic_strike_rage` | Heroic Strike Threshold | slider | 40 |
| Warrior | Fury | `heroic_strike_rage_cooldowns` | Heroic Strike Threshold (Cooldowns Away) | slider | 60 |
| Warrior | Fury | `cleave_rage` | Cleave Threshold | slider | 25 |
| Warrior | Fury | `wowsims_rend_weave` | Rend Weave | toggle | On |
| Warrior | Protection | `heroic_strike_rage` | Heroic Strike Threshold | slider | 20 |
| Warrior | Protection | `cleave_rage` | Cleave Threshold | slider | 40 |
| Warrior | Protection | `wowsims_execute_swap` | Execute Swap | toggle | Off |
| Warrior | Protection | `wowsims_recklessness` | Use Recklessness | toggle | Off |
| Warrior | Protection | `maintain_demoralizing_shout` | Maintain Demoralizing Shout | toggle | Off |
| Warrior | Protection | `last_stand_health` | Last Stand Threshold | slider | 40 |
| Warrior | Protection | `shield_wall_health` | Shield Wall Threshold | slider | 35 |
| Druid | Balance, Feral, Guardian | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Druid | Balance, Feral, Guardian | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Druid | Balance, Feral, Guardian | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Druid | Balance | `barkskin_health` | Barkskin Threshold | slider | 50 |
| Druid | Feral, Guardian | `behind` | Always Behind | toggle | Off |
| Druid | Feral, Guardian | `bleed_immune` | Bleed-Immune Target | toggle | Off |
| Druid | Feral, Guardian | `barkskin_cat_health` | Barkskin Threshold (Cat Form) | slider | 50 |
| Druid | Feral, Guardian | `rip_target_cp` | Rip Combo Points | slider | 4 |
| Druid | Feral, Guardian | `rip_preferred_cp` | Preferred Rip Combo Points | slider | 5 |
| Druid | Feral, Guardian | `rip_min_fight_left` | Rip Minimum Time to Die | slider | 8 |
| Druid | Feral, Guardian | `rake_min_fight_left` | Rake Minimum Time to Die | slider | 3 |
| Druid | Feral, Guardian | `bite_min_cp` | Ferocious Bite Minimum Combo Points | slider | 5 |
| Druid | Feral, Guardian | `bite_min_cp_blood_frenzy` | Ferocious Bite Combo Points (Frenzy) | slider | 4 |
| Druid | Feral, Guardian | `bite_min_rip_remains` | Ferocious Bite Minimum Rip Time | slider | 4 |
| Druid | Feral, Guardian | `bite_min_rip_remains_blood_frenzy` | Ferocious Bite Rip Time (Frenzy) | slider | 4 |
| Druid | Feral, Guardian | `bite_fight_end_cp` | Ferocious Bite Fight-End Combo Points | slider | 5 |
| Druid | Feral, Guardian | `bleed_immune_bite_cp` | Bleed-Immune Ferocious Bite Combo Points | slider | 5 |
| Druid | Feral, Guardian | `bite_energy` | Ferocious Bite Energy | slider | 75 |
| Druid | Feral, Guardian | `bite_energy_blood_frenzy_1` | Ferocious Bite Energy (Frenzy 1) | slider | 85 |
| Druid | Feral, Guardian | `bite_energy_blood_frenzy_2` | Ferocious Bite Energy (Frenzy 2) | slider | 65 |
| Druid | Feral, Guardian | `bite_energy_reduced` | Ferocious Bite Reduced Energy | slider | 60 |
| Druid | Feral, Guardian | `bite_energy_clearcasting` | Ferocious Bite Clearcasting Energy | slider | 45 |
| Druid | Feral, Guardian | `bleed_immune_bite_energy` | Bleed-Immune Ferocious Bite Energy | slider | 95 |
| Druid | Feral, Guardian | `builder_energy` | Builder Energy | slider | 60 |
| Druid | Feral, Guardian | `builder_energy_ferocity` | Builder Energy (Cheap Claw) | slider | 65 |
| Druid | Feral, Guardian | `builder_energy_howling` | Builder Energy (Fast Cooldown) | slider | 70 |
| Druid | Feral, Guardian | `builder_pool_cp` | Pooling Combo Points | slider | 4 |
| Druid | Feral | `short_fight_rip_remains` | Minimum Rip Time | slider | 2 |
| Druid | Feral | `short_fight_length` | Length Limit | slider | 60 |
| Druid | Feral, Guardian | `shifting_power_energy` | Shifting Power Energy | slider | 53 |
| Druid | Feral, Guardian | `howling_shifting_power_energy` | Shifting Power Energy (Fast Cooldown) | slider | 48 |
| Druid | Feral, Guardian | `low_mana` | Innervate Mana Threshold | slider | 1400 |
| Druid | Feral, Guardian | `mana_cooldown_min_fight_left` | Innervate Minimum Fight Time | slider | 15 |
| Druid | Feral, Guardian | `bleed_immune_swipe_rage` | Bleed-Immune Swipe Rage | slider | 30 |
| Druid | Feral, Guardian | `maintain_demoralizing_roar` | Maintain Demoralizing Roar | toggle | Off |
| Druid | Feral, Guardian | `barkskin_health` | Barkskin Threshold (Bear Form) | slider | 60 |
| Druid | Feral, Guardian | `frenzied_regeneration_health` | Frenzied Regeneration Threshold | slider | 28 |
| Druid | Guardian | `short_fight_rip_remains` | Short Fight Rip Time | slider | 2 |
| Druid | Guardian | `short_fight_length` | Short Fight Length | slider | 60 |
| Rogue | Assassination, Combat, Subtlety | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Rogue | Assassination, Combat, Subtlety | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Rogue | Assassination, Combat, Subtlety | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Rogue | Assassination, Combat, Subtlety | `evasion_health` | Evasion Threshold | slider | 50 |
| Rogue | Assassination, Combat, Subtlety | `stoneform_health` | Stoneform Threshold | slider | 50 |
| Rogue | Assassination, Combat, Subtlety | `shatter_curse_health` | Shatter Curse Threshold | slider | 50 |
| Rogue | Assassination, Combat, Subtlety | `use_backstab` | Use Backstab | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `use_expose_armor` | Use Expose Armor | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `start_in_stealth` | Start in Stealth | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `use_ambush_opener` | Use Ambush Opener | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `use_vanish_for_damage` | Use Vanish for Damage | toggle | On |
| Rogue | Assassination, Combat, Subtlety | `prio_slice_and_dice` | Prioritise Slice and Dice | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `snd_minimum_energy` | Slice and Dice Minimum Energy | slider | 0 |
| Rogue | Assassination, Combat, Subtlety | `snd_max_combo_points` | Slice and Dice Combo Point Cap | slider | 3 |
| Rogue | Assassination, Combat, Subtlety | `snd_only_with_bleeds_up` | Slice and Dice Only With Bleeds | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `thistle_tea_during_death_mark` | 7676 During Death Mark | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `thistle_tea_only_during_eureka` | 7676 Only During Eureka! | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `shank_energy_cap` | Shank Energy Cap | slider | 80 |
| Rogue | Assassination, Combat, Subtlety | `cooldowns_without_snd_or_death_mark` | No Wait for Slice and Dice or Death Mark | toggle | Off |
| Rogue | Assassination, Combat, Subtlety | `preparation_energy_cap` | Preparation Energy Cap | slider | 75 |
| Rogue | Assassination, Combat, Subtlety | `preparation_after_vanish` | Preparation After Vanish | toggle | Off |
| Paladin | Protection, Retribution | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Paladin | Protection, Retribution | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Paladin | Protection, Retribution | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Paladin | Protection, Retribution | `divine_shield_health` | Divine Shield Threshold | slider | 20 |
| Paladin | Protection, Retribution | `divine_protection_health` | Divine Protection Threshold | slider | 20 |
| Paladin | Protection, Retribution | `lay_on_hands_health` | Lay on Hands Threshold | slider | 15 |
| Paladin | Protection, Retribution | `stoneform_health` | Stoneform Threshold | slider | 50 |
| Paladin | Retribution | `delay_major_cds` | Delay Major Cooldowns | slider | 0 |
| Paladin | Retribution | `assigned_judgement` | Assigned Judgement | choice | None |
| Paladin | Retribution | `assigned_aura` | Assigned Aura | choice | Retribution Aura |
| Paladin | Retribution | `seal` | Seal | choice | Both |
| Shaman | Elemental, Enhancement | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Shaman | Elemental, Enhancement | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Shaman | Elemental, Enhancement | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Shaman | Elemental, Enhancement | `stoneform_health` | Stoneform Threshold | slider | 50 |
| Shaman | Elemental, Enhancement | `shatter_curse_health` | Shatter Curse Threshold | slider | 50 |
| Shaman | Elemental | `shield` | Shield | choice | Water Shield |
| Shaman | Elemental | `shield_refresh` | Water Shield Refresh | toggle | Off |
| Shaman | Elemental | `shield_refresh_threshold` | Water Shield Refresh Threshold | slider | 20 |
| Hunter | Beast Mastery, Marksmanship, Survival | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Hunter | Beast Mastery, Marksmanship, Survival | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Hunter | Beast Mastery, Marksmanship, Survival | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Hunter | Beast Mastery, Marksmanship, Survival | `deterrence_health` | Deterrence Threshold | slider | 35 |
| Hunter | Beast Mastery, Marksmanship, Survival | `stoneform_health` | Stoneform Threshold | slider | 50 |
| Hunter | Beast Mastery, Marksmanship, Survival | `shatter_curse_health` | Shatter Curse Threshold | slider | 50 |
| Hunter | Beast Mastery, Marksmanship, Survival | `use_multi_shot` | Use Multi-Shot | toggle | Off |
| Hunter | Beast Mastery, Marksmanship, Survival | `use_aimed_shot` | Use Aimed Shot | toggle | On |
| Hunter | Beast Mastery, Marksmanship, Survival | `use_sniper_shot` | Use Sniper Shot | toggle | On |
| Hunter | Beast Mastery | `use_summon_hawk` | Use Summon Hawk | toggle | On |
| Hunter | Beast Mastery, Marksmanship, Survival | `use_arcane_shot` | Use Arcane Shot | toggle | On |
| Hunter | Marksmanship, Survival | `use_summon_hawk` | Use Summon Hawk | toggle | Off |
| Hunter | Survival | `rapid_fire_at_pull` | Rapid Fire at the Pull | toggle | Off |
| Mage | Arcane, Fire, Frost | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Mage | Arcane, Fire, Frost | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Mage | Arcane, Fire, Frost | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Mage | Arcane, Fire, Frost | `ice_block_health` | Ice Block Threshold | slider | 15 |
| Mage | Arcane, Fire, Frost | `ice_barrier_defensive_health` | Ice Barrier Threshold | slider | 60 |
| Mage | Arcane, Fire, Frost | `mana_shield_health` | Mana Shield Threshold | slider | 35 |
| Mage | Arcane, Fire, Frost | `shatter_curse_health` | Shatter Curse Threshold | slider | 50 |
| Priest | Shadow | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Priest | Shadow | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Priest | Shadow | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Priest | Shadow | `prefer_starshards` | Prefer Starshards | toggle | Off |
| Priest | Shadow | `use_vampiric_embrace` | Use Vampiric Embrace | toggle | Off |
| Priest | Shadow | `inner_focus_starshards` | Inner Focus on Starshards | toggle | Off |
| Priest | Shadow | `power_word_shield_health` | Power Word: Shield Threshold | slider | 50 |
| Priest | Shadow | `desperate_prayer_health` | Desperate Prayer Threshold | slider | 40 |
| Priest | Shadow | `stoneform_health` | Stoneform Threshold | slider | 50 |
| Warlock | Affliction, Demonology, Destruction | `healthstone_health` | Healthstone Threshold | slider | 30 |
| Warlock | Affliction, Demonology, Destruction | `healing_potion_health` | Healing Potion Threshold | slider | 25 |
| Warlock | Affliction, Demonology, Destruction | `use_defensive_items_health` | Defensive Item Threshold | slider | 50 |
| Warlock | Affliction, Demonology, Destruction | `assigned_curse` | Assigned Curse | choice | Curse of the Elements |
| Warlock | Affliction, Demonology, Destruction | `death_coil_defensive_health` | Death Coil Threshold | slider | 35 |
| Warlock | Affliction, Demonology, Destruction | `shatter_curse_health` | Shatter Curse Threshold | slider | 50 |
| Warlock | Affliction | `doom_tick` | Bane of Doom Minimum Time to Die | slider | 60 |
<!-- /GENERATED -->

The [Specializations reference](Specializations-Reference) lists the same settings for players, with their descriptions.

## See also

- [Specializations reference](Specializations-Reference)
- [Pack API reference](Pack-API-Reference)
- [APL expression reference](APL-Expression-Reference)
