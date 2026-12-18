<!--
Purpose: Every field of the Priorities editor, and which do nothing on Forever.
Type: Reference
Audience: theorycrafters
Prerequisites: [APL overview](APL-Overview).
-->
The **priority editor** is the part of the options where a priority is viewed, copied, edited, imported and exported. Each priority has its own page under **/hekili > Priorities**, inside its specialization, with four tabs: **Summary**, **Source**, **Action Lists** and **Export**. This page lists every field of those tabs and marks the ones that have no effect on Forever. The text form behind the fields is described in [APL syntax reference](APL-Syntax-Reference).

A built-in priority is replaced by the shipped version whenever the addon updates, so changes made to it are not kept, and its name and specialization are locked. To change one, copy it first ([APL tutorial: your first custom priority](APL-Tutorial-Your-First-Custom-Priority)).

![The Action Lists tab of a copied Feral priority with entry 6, Ferocious Bite, selected: Enabled checked, its condition shown in the Conditions box](images/APL-Priority-Editor-1.png)
<!-- Hekili Forever 0.11.0; Druid Feral; options, Priorities, Feral copy, Action Lists tab -->

## The tabs

| Tab | What it holds |
|---|---|
| **Summary** | Whether the priority is active, its name and specialization, its description, and buttons to copy it and to reload a built-in priority or delete a custom one |
| **Source** | The author, the date, the source link, and the SimulationCraft text with its **Import** button and **Import Log** |
| **Action Lists** | One list and one entry at a time, with the fields of the selected entry |
| **Export** | The **Priority Export String**, to share the priority |

The buttons beside **Priority Name** on the **Summary** tab are icons. Hover over one for its name: Copy Priority, Reload Priority (built-in priorities only) or Delete Priority (custom priorities only).

The **Priorities** page itself has **Create a New Priority**, with **Priority Name**, **Specialization** and **Create New Pack**, and **Import / Export** for share strings.

## Every field

The table below lists every field, shown for the Warrior's Arms priority: list names such as `cd_racials`, the action counts and the **Specialization** choices are that priority's. The Shown column is taken with the first line of the Arms `default` list selected, a `call_action_list` line, so the second **Action List** field (the list that line names) reads Yes; it shows only on a `call_action_list` or `run_action_list` line. The **Action Lists** fields shown depend on the entry's action, and the Shown column marks those that appear only in some cases: for example **Variable Name** appears only on a `variable` line. **Stress Test Results** has no description: it shows the automatic stress test's result and the warnings about this priority, made when the export string is built. The field that pools for the next entry is shown as "Pool for Next Entry" followed by the next line's ability.

<!-- GENERATED:options-editor -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Section | Field | Type | Shown by default | Values | Description |
|---|---|---|---|---|---|
| Summary | Active | toggle | Yes | n/a | If checked, the addon's recommendations for this specialization are based on this priority package. |
| Summary | Priority Name | text | Yes | n/a | n/a |
| Summary | Specialization | choice | Yes | Arms; Fury; Protection | n/a |
| Summary | Description | text | Yes | n/a | n/a |
| Source | Source | text | Yes | n/a | If the Priority is based on a SimulationCraft profile or a popular guide, it is a good idea to provide a link to the source (especially before sharing). |
| Source | Author | text | Yes | n/a | The author field is automatically filled out when creating a new Priority. |
| Source | Last Updated | text | Yes | n/a | This date is automatically updated when any changes are made to the action lists for this Priority. |
| Source | Priority (SimulationCraft Action Priority List) | text | Yes | n/a | If this pack's action lists were imported from a SimulationCraft profile, the profile is included here. |
| Source | Import | button | Yes | n/a | Clear existing action list(s) and load the priority above. |
| Source | Import Log | text | In some cases | n/a | n/a |
| Action Lists | Action List | choice | Yes | cd_racials; cd_trinkets; default; pre_pull_move; pre_pull_stance; precombat; sunder_armor; sunder_armor_refresh | Select the action list to view or modify. |
| Action Lists | Entry | choice | Yes | 38 choices | Select the entry to modify in this action list. |
| Action Lists | List Name | text | In some cases | n/a | n/a |
| Action Lists | Add List | button | In some cases | n/a | n/a |
| Action Lists | Cancel | button | In some cases | n/a | n/a |
| Action Lists | Enabled | toggle | Yes | n/a | If disabled, this entry will not be shown even if its criteria are met. |
| Action Lists | Create New Entry | button | In some cases | n/a | n/a |
| Action Lists | Action | choice | Yes | 180 choices | Select the action that will be recommended when this entry's criteria are met. |
| Action Lists | Action Name | choice | In some cases | 180 choices | Specify the action to cancel; the result is that the addon will allow the channel to be removed immediately. |
| Action Lists | Buff Name | choice | In some cases | 30 choices | Specify the buff to remove. |
| Action Lists | Action List | choice | In some cases | cd_racials; cd_trinkets; pre_pull_move; pre_pull_stance; precombat; sunder_armor; sunder_armor_refresh | n/a |
| Action Lists | Max Energy | toggle | In some cases | n/a | When checked, this entry waits until the player has enough energy for the ability's full bonus from extra energy. |
| Action Lists | Potion | choice | In some cases | Default | n/a |
| Action Lists | Seconds | text | In some cases | n/a | n/a |
| Action Lists | Window Name | choice | In some cases | overpower; revenge; victory_rush | Specify the rotation window to open or close. |
| Action Lists | Description | text | Yes | n/a | This allows you to provide text that explains this entry, which will show when you Pause and mouseover the ability to see why this entry was recommended. |
| Action Lists | Variable Name | text | In some cases | n/a | Specify a name for this variable. |
| Action Lists | Operation | choice | In some cases | 14 choices | n/a |
| Action Lists | Pool for Next Entry (Shatter Curse) | toggle | In some cases | n/a | If checked, the addon will pool resources until the next entry has enough resources to use. |
| Action Lists | Extra Pooling | text | In some cases | n/a | Specify the amount of extra resources to pool in addition to what is needed for the next entry. |
| Action Lists | Pooling Time | text | In some cases | n/a | Kept with the line and in exports, but it has no effect here: the entries below this one wait while its conditions are true, and are shown from the time they stop being true. |
| Action Lists | Conditions | text | Yes | n/a | Specify Conditions that must be met for this action to be recommended or used in generating recommendations. |
| Action Lists | Value | text | In some cases | n/a | Provide the value to store (or calculate) when this variable is invoked. |
| Action Lists | Value when Conditions are Not Met | text | In some cases | n/a | Provide the value to store (or calculate) if Conditions are not met. |
| Action Lists | Caption | text | Yes | n/a | Captions are very short descriptions that can appear on the icon of a recommended ability. |
| Action Lists | Label | text | Yes | n/a | Text shown on the recommendation while the Label Condition (if any) holds, e.g. a downranking note. |
| Action Lists | Label Condition | text | Yes | n/a | If entered, the Label shows only while this is true. |
| Action Lists | Icon | text | Yes | n/a | A texture file ID or path to show on the recommendation in place of the ability's icon while the Icon Condition (if any) holds. |
| Action Lists | Icon Condition | text | Yes | n/a | If entered, the Icon shows only while this is true. |
| Action Lists | Cycle Targets | toggle | In some cases | n/a | If checked, the addon will check each available target and show whether to switch targets. |
| Action Lists | Max Cycle Targets | text | In some cases | n/a | If cycle targets is checked, the addon will check up to the specified number of targets. |
| Action Lists | Check Movement | toggle | In some cases | n/a | If checked, this entry can only be recommended when your character movement matches the setting. |
| Action Lists | Movement | choice | In some cases | Stationary; Moving | If set, this entry can only be recommended when your movement matches the setting. |
| Action Lists | Use Off GCD | toggle | In some cases | n/a | If checked, this entry can be checked even if the global cooldown (GCD) is active. |
| Action Lists | Use While Casting | toggle | In some cases | n/a | If checked, this entry can be checked even if you are already casting or channeling. |
| Action Lists | During Channel | toggle | In some cases | n/a | If checked, this entry can only be used if you are channeling another spell. |
| Action Lists | Focus Tier | slider | In some cases | 0 to 5, step 1 | Timeline style: 0 is off; a tier (1 highest) makes this entry a focus candidate. |
| Action Lists | Entry Cooldown | text | In some cases | n/a | If set, this entry cannot be recommended unless this time has passed since the last time the ability was used. |
| Action Lists | Test Conditions Immediately | toggle | In some cases | n/a | If checked, the Conditions (above) must be met immediately for this action to be recommended or used. |
| Action Lists | Additional Immediate Criteria | text | In some cases | n/a | If entered, these Immediate Criteria must be met before the Conditions above will be tested. |
| Action Lists | Show Unused Modifiers (if applicable) | toggle | Yes | n/a | If checked, additional modifiers that are not currently used by this entry. |
| Export | Priority Export String | text | Yes | n/a | Press CTRL+A to select, then CTRL+C to copy. |
| Export | Stress Test Results | text | Yes | n/a | n/a |

n/a: free text, or no description. Shown by default: Yes means the option shows when this tab is open with its default settings; it can still hide when another setting changes. In some cases means it is hidden then and appears only in some cases, for example while another option is on, for a class with a pet, for one kind of entry, or with Advanced checked.
<!-- /GENERATED -->

Each **Action Lists** field stores one line option. [APL line options](APL-Line-Options) gives the option behind each field.

### Editing an entry

- Choose the list in **Action List** and the line in **Entry**. A new list is added with **Add List** and a new line with **Create New Entry**.
- A change to a field takes effect at once, without an import. The **Conditions** box keeps the text exactly as typed, so the importer's conversions do not apply there ([Line edge cases](APL-Syntax-Reference#line-edge-cases)).
- **Enabled** switches one line off without deleting it.
- An entry's fields come in this order: the action and its parameters, a **Condition** section (**Description**, then the variable fields on a `variable` line, the pooling fields on a `pool_resource` line, **Conditions**, and the variable's **Value** fields), then a **Display** section (**Caption**, **Label**, **Label Condition**, **Icon**, **Icon Condition**), then the modifiers.

### Importing text

**Import** on the **Source** tab clears the priority's lists and rebuilds them from the text in **Priority (SimulationCraft Action Priority List)**. It is available only while the character is in the priority's specialization. Every change the importer made, and every line it could not use, is listed in **Import Log**.

## Fields that do nothing on Forever

These fields are shown and saved, but nothing in Hekili Forever reads them:

| Field | Shown for | Note |
|---|---|---|
| **Max Energy** | A Ferocious Bite line | Part of a pooling option that nothing reads |
| **Pooling Time** | A `pool_resource` line without pooling for the next entry | Pooling for a fixed time is not implemented. |
| **Use While Casting** | Every ability line | |
| **Test Conditions Immediately**, **Additional Immediate Criteria** | Every line | They act only on `call_action_list`, `run_action_list` and `use_items` lines. |

> [!WARNING]
> **Different from retail Hekili:** Pooling options carried over from the original Hekili are not needed. Each line already waits for its own cost in the forecast.

## See also

- [APL line options](APL-Line-Options)
- [APL tutorial: your first custom priority](APL-Tutorial-Your-First-Custom-Priority)
- [Profiles and sharing](Profiles-And-Sharing)
