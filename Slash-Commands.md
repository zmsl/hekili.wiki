<!--
Purpose: Every public command and alias.
Type: Reference
Audience: everyone
Prerequisites: None.
-->
The **slash commands** of Hekili Forever are chat commands that open the options, change toggles and settings, and switch priorities, profiles and specializations. Each one starts with `/hekili` or its short form `/hek`. Typed alone, `/hekili` opens the options window. The tables on this page are generated from the addon.

Commands work in macros too, so a toggle or a priority can be changed from an action bar button.

## Commands

<!-- GENERATED:slash-commands -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Command | Aliases | What it does |
|---|---|---|
| `/hekili help` | n/a | Lists the chat commands, with your specialization's settings and their current values. |
| `/hekili set <toggle \| mode \| cycle \| spec> [value]` | n/a | Turns a toggle on or off, changes the display mode or target swaps, or changes a specialization setting. |
| `/hekili priority [name \| default]` | `/hekili prio` | Lists your specialization's priorities, switches to one by name, or returns to the built-in default. |
| `/hekili spec [name]` | n/a | Lists your class's specializations, or activates one for your current talent tree. |
| `/hekili profile [name]` | n/a | Lists your profiles, or switches to one by name. |
| `/hekili move` | n/a | Unlocks the displays so they can be moved. Not available in combat. |
| `/hekili unlock` | n/a | The same as `/hekili move`. |
| `/hekili lock` | n/a | Locks the displays in place. |
| `/hekili enable` | n/a | Turns Hekili Forever on. |
| `/hekili disable` | n/a | Turns Hekili Forever off. |
| `/hekili snapshot` | `/hekili snap` | Takes a snapshot of the current recommendations, shown on the Snapshots tab. |

n/a: the command has no shorter form.
<!-- /GENERATED -->

Notes on the table:

- `/hekili set` takes a toggle name ([Toggles](Toggles)), `mode` with a display mode, `cycle` to turn target swaps on or off, `spec` with the name of a specialization setting, or `preset` with the name of one of the current specialization's presets ([Presets](Specializations-Reference#presets)). `/hekili help` lists the current specialization's settings and the values each one accepts.
- `/hekili set preset` takes the rest of the line as the preset's name; capitals do not matter, and a built-in preset also answers to its English name (`default`). It applies the preset even when the settings have unsaved changes, and its chat line says they were discarded. An unknown name lists the presets. It works in combat.
- `/hekili priority` with a name switches to the first of your specialization's priorities whose name starts with what you typed; capitals do not matter. `/hekili priority default` returns to the built-in default ([Choosing a priority](Choosing-A-Priority)).
- `/hekili spec` takes a specialization's short name, such as `feral` or `guardian`.
- `/hekili move`, `/hekili unlock` and `/hekili lock` do nothing in combat.

Examples:

```text
/hekili set cooldowns on
/hekili set mode single
/hekili set spec behind on
/hekili set preset default
/hekili priority default
/hek snap
```

`behind` is a Druid setting; other classes have their own ([Specializations reference](Specializations-Reference#class-settings)).

## Word aliases

A few words after `/hekili` have shorter forms. `/hekili prio` is `/hekili priority`, and `/hekili snap` is `/hekili snapshot`. Inside `/hekili set`, the words in the table below can be shortened.

<!-- GENERATED:slash-command-words -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Alias | Stands for | Names |
|---|---|---|
| `auto` | `automatic` | The Automatic display mode |
| `cd` | `cooldowns` | The Major Cooldowns toggle |
| `cds` | `cooldowns` | The Major Cooldowns toggle |
| `swap` | `cycle` | Target swaps |
| `target_swap` | `cycle` | Target swaps |
| `display` | `mode` | The display mode |
| `pot` | `potions` | The Potions toggle |
<!-- /GENERATED -->

## See also

- [Getting started](Getting-Started)
- [Specializations reference](Specializations-Reference): the specialization settings that `/hekili set spec` changes
