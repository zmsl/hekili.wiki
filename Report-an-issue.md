# Report an issue with Hekili Forever

Hekili Forever is a fork of Hekili for the WoW Forever client, made with the original author's permission. **Please do not report Hekili Forever problems to the original Hekili project.** Report them here.

Reports go in the [**#support**](https://discord.com/channels/1561791635220725912/1561795098038108333) channel of the Hekili Forever Discord: [https://discord.gg/JaC6W4Pkur](https://discord.gg/JaC6W4Pkur).

**[#support](https://discord.com/channels/1561791635220725912/1561795098038108333) is a forum channel.** Do not post in a thread that someone else started. Click **New Post**, give it a short title, and put your report in the post. One problem per post.

Reports can be:

- **In-game errors.** A Lua error from BugSack or BugGrabber, or an error shown in `/hekili` > **Warnings**.
- **Recommendation problems.** The addon recommends something you disagree with, or shows nothing when it should. These need a snapshot taken while the problem is on screen.
- **Feature requests.** Something the addon does not do yet, and that is not one of the two types above.

You can also open an issue on GitHub: [https://github.com/zmsl/hekili/issues](https://github.com/zmsl/hekili/issues). Discord is the first place to ask.

---

> [!WARNING]
> ### Before you post
> - You have the **latest version** of Hekili Forever (check the releases page or the Discord announcements).
> - You use the **default, unmodified** priority pack for your spec. Custom or edited packs cannot be supported.
> - You searched the [#support](https://discord.com/channels/1561791635220725912/1561795098038108333) forum for your problem, so you do not open a duplicate. If a post already covers it, add your details there.
> - You have **no other rotation addon** loaded that could interfere (a quick test: `/reload` with only Hekili Forever enabled).

---

## What to put in your post

Use the title for the class, spec and what is wrong, for example `Fury Warrior: shows Overpower too late`.

Copy this into your post and fill it in:

```
Class / spec / level:
Hekili Forever version:
Game client build (Help > About or the login screen):
What I expected:
What I saw:
How often it happens / when it started:
Snapshot: attached as a .txt file (recommendation problems)
Screenshot (optional): attached
BugSack text (errors):
```

Always include:

- **Your class, spec and level**, and your talents if the problem depends on them.
- **The addon version.** Type `/hekili` and read the version at the top, or look at the addon list on the character screen.
- **What you expected versus what you saw.** A sentence each is enough.

For a **recommendation problem**, also attach a **snapshot** as a `.txt` file (see below). A screenshot alone is not enough.

**Screenshots are optional but welcome**, on a [#support](https://discord.com/channels/1561791635220725912/1561795098038108333) post or a GitHub issue. They show what you saw, which a snapshot cannot. Good ones:

- the Hekili display with the wrong or missing recommendation, with the rest of your UI visible (action bars, buffs, your target);
- the tooltip of the icon, taken after you use the pause keybind and mouse over it;
- for a missing or wrong keybind, your action bar and the display together.

Attach screenshots as image files (PNG or JPG), the same way as the snapshot. A screenshot never replaces the snapshot. If you prefer, `/hekili` > **Snapshots (Troubleshooting)** has an option to take a screenshot automatically when you create a snapshot by hand. Turn it on and attach both files.

For an **in-game error**, also include the **error text**:

1. Install **BugSack** and **BugGrabber** if you do not have them.
2. Reproduce the error.
3. Open BugSack, select the error, and copy its text into your post. Use a code block (` ``` `) so it stays readable.

---

## How do I get a snapshot?

A snapshot is not a screenshot. It is a text log of what the addon saw and why it chose the recommendation it showed (and why it did not choose the others).

1. **Take it while the problem is happening.** Type `/hek snap`. You can also use the snapshot keybind, which you can set under `/hekili` > **Toggles**. The pause keybind (same screen, in the Troubleshooting section) makes a snapshot as well and freezes the displays so you can mouse over the icons.
2. **Find it.** Open `/hekili` and go to **Snapshots (Troubleshooting)**. Pick your snapshot from the dropdown. You usually want the one that says **Primary**.
3. **Copy it.** Click in the text box, press **Ctrl+A** to select everything (the box shows only part of it), then **Ctrl+C**.
4. **Save it as a text file.** Paste it into Notepad (or any text editor) and save it as a `.txt` file, for example `fury-warrior-snapshot.txt`. If you took more than one snapshot, save each as its own file.
5. **Attach it to your post.** Drag the `.txt` file(s) into your [#support](https://discord.com/channels/1561791635220725912/1561795098038108333) post, or use the **+** / paperclip button in the post editor. Do not paste the snapshot into the message itself: it is far too long.

If the recommendation changes quickly, use the pause keybind first. Then mouse over the icon, which also shows why that ability was picked.

If Discord says the file is too large, zip the `.txt` file and attach the `.zip` instead.

---

## What is a snapshot, in more detail?

### How the addon decides
Behind the scenes, Hekili Forever reviews the current state of combat: your enemies, your resources, buffs and debuffs, cooldowns and toggles. When it recommends an ability, that ability

1. can be used,
2. has the resources it needs, and
3. has the conditions of its priority entry met,

and none of the entries above it in the priority meets all three.

### Some values are hidden in combat
On WoW Forever the game hides some values from addons in combat, for example your rage and energy and your health numbers. Hekili Forever tracks those with its own model instead. A snapshot records both what the game let the addon read and what the model believes. A recommendation problem is often a difference between the two, so a snapshot is the most useful thing you can attach.

### Pause and review
Pressing the **Pause** keybind freezes the displays. Mouse over an icon to see:

- which ability it is,
- which entry of the priority list picked it,
- when it is recommended (`+0` is right now),
- the entry's conditions, and
- the value of each condition at that moment.

Conditions use a SimulationCraft-like syntax:

- `&` means "and": `rage.current > 30 & buff.battle_shout.up`.
- `|` means "or": either side being true is enough.
- `!` means "not".
- `(` and `)` group conditions.

Press Pause again to resume. The best time to use it is when you want to know *why* you see what you see, for example an icon you do not recognise, or a priority entry that fires when you think it should not.

### What the file contains
The snapshot has your character, gear, talents, buffs and debuffs, the toggles that were on, and every priority entry the addon checked, with the reason it was skipped or chosen. It is long and technical, and you do not need to read it. It is the main thing that makes a recommendation problem fixable.

---

## What happens next

- A maintainer replies in your post, usually asking a follow-up question or for a second snapshot.
- Fixed problems are noted in the post and listed in the release notes.
- A post that has not had a reply from you for a long time may be closed. Reopen it by replying.

Thank you for reporting. Every report on a real client helps, because many details of how WoW Forever behaves can only be checked in game.
