<!--
Purpose: The Priorities editor, the Edit Priority, Edit Entry and Edit Conditions windows with every field.
Type: Reference
Audience: theorycrafters
Prerequisites: [APL overview](APL-Overview).
-->
The **priority editor** is the part of the options where a priority is viewed, copied, edited, imported and exported. Each priority has its own page under **/hekili > Priorities**, inside its specialization, with four tabs: **Summary**, **Source**, **Action Lists** and **Export**. A whole priority is changed in the window **Edit Priority**, one entry in the window **Edit Entry**. This page lists the fields of the tabs and of that window. The text form behind the fields is described in [APL syntax reference](APL-Syntax-Reference).

A built-in priority is replaced by the shipped version whenever the addon updates, so changes made to it are not kept, and its name and specialization are locked. To change one, copy it first ([APL tutorial: your first custom priority](APL-Tutorial-Your-First-Custom-Priority)).

## The tabs

| Tab | What it holds |
|---|---|
| **Summary** | Whether the priority is active, its name and specialization, its description, and buttons to copy it and to reload a built-in priority or delete a custom one |
| **Source** | The author, the date, the source link, the SimulationCraft text, the **Edit Priority** button, and **Import** with its **Import Log** |
| **Action Lists** | One list and one entry at a time: what the entry does, what is set on it and its conditions, to read. The pencil icon beside it opens **Edit Entry** |
| **Export** | The **Priority Export String**, to share the priority |

The buttons beside **Priority Name** on the **Summary** tab are icons. Hover over one for its name: Copy Priority, Reload Priority (built-in priorities only) or Delete Priority (custom priorities only).

The **Priorities** page itself has **Create a New Priority**, with **Priority Name**, **Specialization** and **Create New Pack**, and **Import / Export** for share strings.

## The fields of the tabs

The table below lists the fields, shown for the Warrior's Arms priority: list names such as `cd_racials`, the action counts and the **Specialization** choices are that priority's. **Stress Test Results** has no description: it shows the automatic stress test's result and the warnings about this priority, made when the export string is built.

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
| Source | Edit Priority | button | Yes | n/a | Edit this priority's Source text. |
| Source | Import | button | Yes | n/a | Replaces your action lists with the Source text below. |
| Source | Priority (SimulationCraft Action Priority List) | text | Yes | n/a | This priority's Source text. |
| Source | Import Log | text | In some cases | n/a | n/a |
| Action Lists | Action List | choice | Yes | cd_racials; cd_trinkets; default; pre_pull_move; pre_pull_stance; precombat; sunder_armor; sunder_armor_refresh | Select the action list to view or modify. |
| Action Lists | Entry | choice | Yes | 38 choices | Select the entry to modify in this action list. |
| Action Lists | Create New Entry | button | In some cases | n/a | n/a |
| Export | Priority Export String | text | Yes | n/a | Press CTRL+A to select, then CTRL+C to copy. |
| Export | Stress Test Results | text | Yes | n/a | n/a |

n/a: free text, or no description. Shown by default: Yes means the option shows when this tab is open with its default settings; it can still hide when another setting changes. In some cases means it is hidden then and appears only in some cases, for example while another option is on, for a class with a pet, for one kind of entry, or with Advanced checked.
<!-- /GENERATED -->

## Editing an entry

Choose the list in **Action List** and the line in **Entry**. Action lists are added and removed in [Edit Priority](#editing-a-whole-priority).

| To | Do this |
|---|---|
| Change the entry | Click the pencil icon. **Edit Entry** opens over the options |
| Change its conditions only | Click **Edit Conditions…** under them. That window opens alone |
| Add an entry | Click the plus icon. The same window opens for a new entry, which goes in below the chosen one |

Nothing changes until you press **Accept**; **Cancel**, Escape or closing the options leaves the entry as it was. An accepted change takes effect at once, without an import. During a fight both windows can be read, but nothing can be changed; what you had typed is still there afterwards.

### The Edit Entry window

- The **Action** card says what the entry does; its **Enabled** box switches the entry off without deleting it. An entry that is not enabled is grey in the list.
- The **Conditions** card shows the conditions. **Edit Conditions…** opens them as a list of checks to pick, change and drag, or as text. A sequence, a window and a restart_sequence have only this card and **Enabled**; change the rest of such a line in the text of the priority.
- The **Modifiers** card lists the modifiers the entry has. **Add Modifier** offers the others that fit this kind of entry; the **X** takes one away.
- The **Display** card holds the texts and the icon a recommendation shows. Folded, it says what is set in it.
- **Summary** says the conditions in sentences, each with a green, red or grey mark for yes, no or not known right now. Hover over a mark to see why. An entry with a **Target Condition** has that as its own part, and **Action Result** is yes only when both it and the conditions hold for your current target.
- **Issues** lists what is wrong. Click one to go to its field. While there is an error, **Accept** is off; a warning does not stop you.
- A comment (`-- note`) in a condition is kept until you change that condition here. The window tells you when one is gone.

Hover over a field for its help. The fields of each card:

<!-- GENERATED:edit-entry -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Card | Field | Entry types | Description |
|---|---|---|---|
| Action | Ability | Use Ability | What this entry recommends. |
| Action | Action List to Run | Call Action List; Run Action List | The action list this entry runs. |
| Action | Action Name | Cancel Action | The channel to stop. |
| Action | Additional Immediate Criteria | Call Action List; Run Action List | Tested first, and it must hold now. Only then are the conditions tested. |
| Action | Buff Name | Cancel Buff | The buff to remove. |
| Action | Default | Set Variable | Used when Value is empty. |
| Action | Enabled | Every type | When off, this entry is never recommended. |
| Action | Extra Pooling | Pool Resource | Save up this much more than the next entry costs. |
| Action | Operation | Set Variable | What happens to the variable. It decides what Value can be. |
| Action | Pool for Next Entry | Pool Resource | Wait until you can afford the next entry, instead of moving on to cheaper ones. |
| Action | Potion | Use Potion | The potion to use. |
| Action | Test Conditions Immediately | Call Action List; Run Action List | The conditions must hold now, not only later in the forecast. |
| Action | Value | Set Variable | The value to store or to calculate with. |
| Action | Value when Conditions are Not Met | Set Variable | Used instead of Value when the conditions do not hold. |
| Action | Variable Name | Set Variable | The name other entries read it by. Use lower case letters, digits and _. |
| Action | Wait Time | Wait | How long to wait, in seconds. |
| Action | Window Name | Open Window; Close Window | The rotation window to open or close. |
| Conditions | Conditions | Every type | When this entry may be recommended. Empty means always. |
| Modifiers | Any Entry Interrupts | Use Ability | Any entry above it in the whole priority may stop this channel at once. No effect beside Interrupt Condition, or while Interrupt Channel holds. |
| Modifiers | Chain Channel | Use Ability | Recommend it again once only its last tick is left, instead of after it ends. |
| Modifiers | Check Movement | Every type but Open Window and Close Window | Recommend this only while your movement matches the setting below it. |
| Modifiers | Cycle Aura | Use Ability | Swap to a target without this effect, instead of the ability's own. |
| Modifiers | Cycle Targets | Use Ability | Recommend a swap when your target has the ability's effect and another enemy does not. |
| Modifiers | During Channel | Use Ability | Only while you channel, and only for an ability that can be used during a channel. |
| Modifiers | Early Chain Condition | Use Ability | While this holds, the channel may start again at any tick, not only the last. |
| Modifiers | Entry Cooldown | Every type but Open Window and Close Window | After you use the ability in combat, wait this long before this entry recommends it again. |
| Modifiers | Focus Tier | Use Ability | Lets the entry take the Now circle of the Timeline style early. 1 goes first; 0 is off. |
| Modifiers | Interrupt Channel | Use Ability | Another entry may stop this channel at a tick. |
| Modifiers | Interrupt Condition | Use Ability | Another entry may stop this channel at a tick, or when the global cooldown ends, while this holds. |
| Modifiers | Interrupt at Once (under Interrupt Condition) | Use Ability | Stop the channel as soon as the condition holds, without waiting for a tick. |
| Modifiers | Max Cycle Targets (under Cycle Targets) | Use Ability | Stop swapping once this many enemies have the effect. |
| Modifiers | Max Energy | Use Ability | Wait until you have enough energy for the ability's full bonus. |
| Modifiers | Movement (under Check Movement) | Every type but Open Window and Close Window | Whether you must move or stand still for this entry. |
| Modifiers | Other Target Only | Use Ability | Recommend this only for another enemy, never for your current target. |
| Modifiers | Sync With | Use Ability | Wait until this ability is ready too. |
| Modifiers | Target Condition | Use Ability | Which enemy this entry is for. If your current target meets this, the entry is for it. If not, but another enemy does, Hekili suggests a target swap. Otherwise the entry is skipped. |
| Modifiers | Use Off GCD | Use Ability | Can be recommended while the global cooldown runs. |
| Modifiers | Use While Casting | Use Ability | Can be recommended while you cast. |
| Display | Caption | Every type | A short text on the icon, up to 20 characters. |
| Display | Description | Every type | Shown when you pause and point at the icon. |
| Display | Icon | Every type but Open Window and Close Window | Shown instead of the ability's own icon, while its condition holds: a texture file ID or a path. |
| Display | Icon Condition | Every type but Open Window and Close Window | The icon shows only while this is true. Empty means always. |
| Display | Label | Every type but Open Window and Close Window | Text on the recommendation, while its condition holds. |
| Display | Label Condition | Every type but Open Window and Close Window | The label shows only while this is true. Empty means always. |
<!-- /GENERATED -->

Each field stores one line option. [APL line options](APL-Line-Options) gives the option behind each field. An option that has no field for this kind of entry stays on it unchanged, and **Issues** says so where the entry cannot take it.

## Editing a whole priority

**Edit Priority** on the **Source** tab opens the priority's Source text in one window, with all its action lists. Like **Import**, it is available only while the character is in the priority's specialization.

1. Make the changes and press **Accept**. They go into the text on the **Source** tab, and the recommendations stay as they were.
2. Press **Import**. Until you do, it has a yellow mark; if the text differed from the action lists before your changes, the line beside it says so instead. Now the changes are in use.

The Source text is what you edit; **Import** puts it to use. If the text differs from the action lists in use, a line beside **Import** says so, and the window has a button **Start from My Action Lists**, which puts what the lists say into the window. Lines like `# words` over an entry the lists no longer have go too. A priority without a Source text starts from its action lists.

An edit on the **Action Lists** tab shows in the Source text at once, in the lines it is about, as long as the two said the same before it. If they did not, the edit is in the action lists alone and the text stays as it is. If you delete an entry or an action list there, the `# words` over its lines go from the text too, and the question before it shows them.

The window lies inside the options window and fills it. To make both larger or smaller, drag the bottom right corner, the right edge or the bottom edge of the options window. To move both, drag the title at the top of the options window.

**Cancel**, Escape or closing the options leaves everything as it was. For a built-in priority the window has a **Copy Priority** button: what you changed or typed so far goes on in the copy.

| To | Do this |
|---|---|
| Show another action list | Click its tab. The number beside the name is how many entries it has |
| Pick an entry | Click it. Its tools appear under it |
| Change an entry | Double-click it, or press **Edit Entry**. [Edit Entry](#the-edit-entry-window) opens over the window |
| Add an entry | Press **Add Entry Below** |
| Change the order | Drag the entry by the dots at its left, or use the arrows |
| Move an entry to another list | Drag it onto that list's tab, or press **Move to Action List**. It goes to the end of that list |
| Add an action list | Press **Move to Action List**, then **New Action List…**: a list begins with an entry. Then press **Add Call in** the line above its entries, so that the list is used |
| Remove an action list | Show it and press the **X** at the end of the tabs. `default` and `precombat` cannot be removed |

Before an action list goes, the window says how many entries go with it and which entries call it. **Delete Calls** deletes those calls too; **Change Calls** makes them run the list chosen in **Call Instead**. The same question comes when the last entry of a called list is deleted or moved away.

**Summary** and **Issues** are as in Edit Entry, for the picked entry and for the whole priority. An error the priority had before is a warning and does not turn **Accept** off.

**Text** at the top right shows the whole priority as text, to read, type or paste. A text that cannot be read stays as you typed it, and **Issues** gives the line and the reason; **Accept** is off until it reads. It is your **Source** text with your changes in it: every line you did not change stays as you wrote it, blank lines too. Lines that begin with `#` go with the entry they stand over. If you delete that entry, its `# words` go too, and the window tells you so; the other lines **Import** skips stay. An entry with an ability Hekili does not know, such as `flask`, keeps its name, in grey: Hekili skips it.

## Importing text

What you type in **Priority (SimulationCraft Action Priority List)** on the **Source** tab is the Source text as soon as you leave the box. **Import** rebuilds the priority's lists from it. An entry whose line is the same stays as it is. It is available only while the character is in the priority's specialization. Every change the importer made, and every line it could not use, is listed in **Import Log**.

> [!WARNING]
> **Different from retail Hekili:** Pooling options carried over from the original Hekili are not needed. Each line already waits for its own cost in the forecast.

## See also

- [APL line options](APL-Line-Options)
- [APL tutorial: your first custom priority](APL-Tutorial-Your-First-Custom-Priority)
- [Profiles and sharing](Profiles-And-Sharing)
