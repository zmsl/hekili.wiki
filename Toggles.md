<!--
Purpose: Every toggle, its keybind and what it skips; Display Mode; Pause.
Type: Reference
Audience: players
Prerequisites: None.
-->
**Toggles** are switches that let the active priority use, or skip, whole groups of abilities, such as major cooldowns, defensives or interrupts. Each toggle can have a key bound to it, so it can be flipped during a fight. The same page holds the **Display Mode**, which sets how many enemies the displays plan for, and the **Pause** and **Snapshot** keys. All of them are under **/hekili > Toggles**.

## How a toggle works

Each ability can be tied to one toggle with its **Require Toggle** setting ([Abilities and items](Abilities-And-Items)). While that toggle is off, Hekili Forever treats the ability as unusable, as if it were on cooldown. The priority then moves on to its next line, so the recommendation becomes the next ability that is allowed. Turning the toggle back on lets the ability be recommended again at once.

A toggle can be changed in three ways:

- its key, set under **/hekili > Toggles**;
- its check box on the same page;
- a chat command or a macro: `/hekili set <toggle> on`, `/hekili set <toggle> off`, or `/hekili set <toggle>` with no value to flip it.

The toggle names that `/hekili set` accepts are `cooldowns` (also `cd` or `cds`), `minor_cooldowns`, `potions` (also `pot`), `interrupts`, `defensives`, `movement`, `custom1` and `custom2`. For example:

```text
/hekili set cooldowns off
/hekili set defensives
```

Some toggles have their own options:

- The "Show in Separate ... Display" box of **Major Cooldowns**, **Interrupts** and **Defensives** moves the abilities of that toggle out of the **Primary** display and into the **Cooldowns**, **Interrupts** or **Defensives** display. Those displays show something only while this option is on. It is on by default for **Interrupts** and **Defensives**, so a defensive or an interrupt never takes the **Primary** display's place; turn it off to show them there.
- The "Active During Bloodlust" and "Active During Power Infusion" boxes treat **Major Cooldowns** as on while that effect is up, even when the toggle is off.
- **Auto-Enable when Major Cooldowns Active**, under **Minor Cooldowns** and **Potions**, lets those abilities be recommended whenever **Major Cooldowns** is on.
- **Interrupt Timing** sets how late in an enemy's cast an interrupt is recommended: by default, when 0.25 seconds or less of the cast remain. Enemy cast times are hidden on Forever; Hekili reads how much of the target's cast is left through the LibHiddenValues library, so with the default 0.25 seconds an interrupt reads ready about a quarter second before the cast ends. An interrupt that triggers the global cooldown (Kick, Pummel, Shield Bash, Earth Shock, Silence) is suggested one global cooldown earlier, once your usual global cooldown (1 second for Rogues, 1.5 seconds for the others, less with haste) plus the Interrupt Timing remain, so a rotation press cannot lock it out; on casts of about 2 to 3 seconds it can show up to about 1.25 seconds earlier still (not Kick). Counterspell and Feral Charge, off the global cooldown, keep the Interrupt Timing alone. Until the library first reads a cast (about 10 frames), and whenever the library does not answer, Hekili counts back from an assumed end 2 seconds after the cast starts (ready 1.75 seconds in with the default, one global cooldown sooner for an interrupt that triggers it; without the library, set Interrupt Timing to 2 or more to have it ready from the start: 0.5 for Pummel, Shield Bash, Earth Shock and Silence, a little more with haste, 1 for Kick). While the library is still reading a new cast, an interrupt the assumed end would make ready waits for the first read, at most half a second into the cast, so it does not read ready and then count down again (below about 20 frames per second the first read can take longer than that half second, and the interrupt may then read ready briefly before it); on a cast shorter than about 2 seconds it shows ready at that first read. After a pushback it keeps the end it knew until the library reads the new one. If the library loses track of a cast while more than 3 seconds of it remain, the interrupt waits and does not read ready for that cast (until the game says the cast ended, at most 10 seconds). A cast keeps its interrupt until the game says the cast ended (at most 10 seconds).

## Every toggle

The table below lists every option on the **Toggles** page, with its default.

<!-- GENERATED:options-toggles -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Section | Option | Type | Default | Description |
|---|---|---|---|---|
| Damage Cooldowns | Major Cooldowns | keybind | ALT-SHIFT-R | Set a key to toggle recommendations of Major Cooldowns on or off. |
| Damage Cooldowns | Enable Major Cooldowns | toggle | On | If checked, abilities and items that require the Major Cooldowns toggle can be recommended. |
| Damage Cooldowns | Show in Separate Cooldowns Display | toggle | Off | If checked, abilities controlled by this toggle will be shown separately in your Major Cooldowns display when the toggle is enabled. |
| Damage Cooldowns | Active During Bloodlust | toggle | Off | If checked, when any Bloodlust effect is active, the Major Cooldowns toggle will be treated as enabled, even if unchecked. |
| Damage Cooldowns | Active During Power Infusion | toggle | Off | If checked, when Power Infusion is active, the Major Cooldowns toggle will be treated as enabled, even if unchecked. |
| Damage Cooldowns | Minor Cooldowns | keybind | ALT-SHIFT-G | Set a key to toggle recommendations of Minor Cooldowns on or off. |
| Damage Cooldowns | Enable Minor Cooldowns | toggle | On | If checked, abilities that require the Minor Cooldowns toggle can be recommended. |
| Damage Cooldowns | Auto-Enable when Major Cooldowns Active | toggle | On | If checked, when Major Cooldowns are enabled (or auto-enabled), your Minor Cooldowns may be recommended even if the toggle itself is not checked. |
| Damage Cooldowns | Potions | keybind | n/a | Set a key to toggle recommendations of Potions on or off. |
| Damage Cooldowns | Enable Potions | toggle | Off | If checked, abilities that require the Potions toggle can be recommended. |
| Damage Cooldowns | Auto-Enable when Major Cooldowns Active | toggle | Off | If checked, when Major Cooldowns are enabled (or auto-enabled), your Potions may be recommended even if the toggle itself is not checked. |
| Interrupts and Defensives | Interrupts | keybind | ALT-SHIFT-I | Set a key to toggle recommendations of Interrupts (or utility abilities) on or off. |
| Interrupts and Defensives | Enable Interrupts | toggle | On | If checked, abilities that require the Interrupts toggle can be recommended |
| Interrupts and Defensives | Show in Separate Interrupts Display | toggle | On | If checked, abilities that require the Interrupts toggle will be shown separately in your Interrupts display. |
| Interrupts and Defensives | Interrupt Timing | slider | 0.25 | By default, interrupts are recommended when an enemy's cast has 0.25 seconds (or less) remaining. |
| Interrupts and Defensives | Defensives | keybind | ALT-SHIFT-T | Set a key to toggle recommendations of Defensives on or off. |
| Interrupts and Defensives | Enable Defensives | toggle | On | If checked, abilities that require the Defensives toggle can be recommended. |
| Interrupts and Defensives | Show in Separate Defensives Display | toggle | On | If checked, defensive/mitigation abilities will be shown separately in your Defensives display. |
| Movement | Movement | keybind | n/a | Set a key to toggle Movement on or off. |
| Movement | Enable Movement | toggle | On | If checked, a priority that moves to reach its next ability shows that ability while you are out of range, tinted as out of range. |
| Display Control | Display Mode | keybind | ALT-SHIFT-N | Pressing this binding will cycle your Display Mode through the options checked below. |
| Display Control | Select Display Mode | choice | Automatic | Select your Display Mode. |
| Display Control | Automatic (Default) | toggle | On | If checked, the Display Mode toggle can select Automatic mode. |
| Display Control | Single-Target | toggle | On | If checked, the Display Mode toggle can select Single-Target mode. |
| Display Control | AOE (Multi-Target) | toggle | On | If checked, the Display Mode toggle can select AOE mode. |
| Display Control | Dual | toggle | On | If checked, the Display Mode toggle can select Dual mode. |
| Display Control | Reactive Dual Display | toggle | On | If checked, the Display Mode toggle can select Reactive mode. |
| Troubleshooting | Pause | keybind | ALT-SHIFT-P | Set a key to pause processing of your action lists. |
| Troubleshooting | Pause | toggle | Off | n/a |
| Troubleshooting | Snapshot | keybind | ALT-SHIFT-[ | Set a key to make a snapshot (without pausing) that can be viewed on the Snapshots tab. |
| Custom Toggles | Custom #1 | keybind | n/a | Set a key to toggle your first custom set. |
| Custom Toggles | Enable Custom #1 | toggle | Off | If checked, abilities linked to Custom #1 can be recommended. |
| Custom Toggles | Custom #1 Name | text | Custom #1 | Specify a descriptive name for this custom toggle. |
| Custom Toggles | Custom #2 | keybind | n/a | Set a key to toggle your second custom set. |
| Custom Toggles | Enable Custom #2 | toggle | Off | If checked, abilities linked to Custom #2 can be recommended. |
| Custom Toggles | Custom #2 Name | text | Custom #2 | Specify a descriptive name for this custom toggle. |

n/a: no keybind is set by default, or no description.
<!-- /GENERATED -->

The **Movement** toggle appears only for specializations whose priority uses it. While it is on, such a priority shows the ability that needs you to move closer, tinted as out of range. While it is off, that ability stays hidden until you are in range.

**Custom #1** and **Custom #2** start empty. Tie abilities to them with **Require Toggle**, and give each a name with **Custom #1 Name** or **Custom #2 Name**.

## Display modes

The **Display Mode** sets how many enemies the **Primary** and **AOE** displays plan for. **Select Display Mode** chooses the mode directly. The **Display Mode** key steps through the modes that are checked below it, and `/hekili set mode` does the same from chat.

| Mode | `/hekili set mode` | What the displays show |
|---|---|---|
| Automatic (Default) | `automatic` (also `auto`) | **Primary** plans for the number of enemies Hekili Forever counts. |
| Single-Target | `single` | **Primary** plans for one enemy, however many are counted. |
| AOE (Multi-Target) | `aoe` | **Primary** plans for at least the AOE minimum of enemies (2 by default). |
| Dual | `dual` | **Primary** plans for one enemy; **AOE** plans for at least the AOE minimum (2 by default), always shown. |
| Reactive Dual Display | `reactive` | **Primary** plans for one enemy; **AOE** appears only while the number of enemies counted reaches the AOE minimum (2 by default). |

The AOE minimum is **Minimum Targets for Dedicated AOE Recommendations**, on each specialization's **Targeting** tab. How enemies are counted is explained in [How targets are counted](How-Targets-Are-Counted).

## Pause and snapshot

- **Pause** freezes every display. While paused, hovering over an icon shows what it recommends. Pausing also takes a snapshot. Press the key again to resume.
- **Snapshot** records why the current recommendations were chosen, without pausing. Snapshots are read on the **Snapshots (Troubleshooting)** page; [Reporting a problem](Reporting-A-Problem) explains how to send one.

## The minimap menu

A left click on the Hekili Forever minimap button, or on its entry in the game's addon compartment, opens a menu of quick changes: "Enable", **Pause**, the **Display Mode**, the toggles Cooldowns, Minor CDs, Interrupts, Defensives, Potions and Movement, and, for the current specialization, Recommend Target Swaps, the preferred potion and the class's own on/off and choice settings. A right click opens the options window. Hovering over the button shows the display mode and whether **Major Cooldowns**, **Interrupts** and either **Minor Cooldowns** or **Defensives** are on. **/hekili > General > Hide Minimap Icon** hides the button; the addon compartment entry stays.

## See also

- [Slash commands](Slash-Commands)
- [Displays reference](Displays-Reference)
