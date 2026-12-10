<!--
Purpose: How closely the recommendations follow wowsims.com, and what the hidden values cost.
Type: Reference
Audience: everyone
Prerequisites: None.
-->
The **Accuracy** page reports, for most specializations and priorities, how closely Hekili Forever's recommendations follow the rotations from [wowsims.com](https://wowsims.com), and how much the values the game hides cost. All numbers come from test simulations run outside the game. None was measured in live play.

<!-- GENERATED:accuracy-meta -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Accuracy measurements |  |
|---|---|
| Measured on | Hekili Forever v1.0.0 |
| Priorities | Built from wowsims.com as of 2026-12-02 |
| Specializations and priorities | 32 |
| Scale | 0 to 1; higher is better |
| Produced by | `make accuracy` in the repository |
<!-- /GENERATED -->

## Reading the table

Each cell holds two numbers, **full information / live-like**.

- **Full information**: the test lets Hekili Forever see the player's own buffs and debuffs, as the original Hekili could. Resources stay hidden.
- **Live-like**: the player's own buffs and debuffs are also hidden in combat, as on the live client, and the game's Cooldown Manager shows none of them. This is the lower bound. In real play the result lies between the two numbers, depending on what the Cooldown Manager shows.

The three measures are:

- **Matches wowsims**: wowsims.com's own log of a 180-second fight is played back to Hekili Forever, with the hidden values kept hidden. The number is the share of decisions where Hekili Forever's first icon was the ability wowsims cast next.
- **Hidden values, solo**: twenty simulated fights, each played twice: once with only the values the game shows, and once with the true values. The number is the share of moments where both runs showed the same first icon, taking the worst of three sets of fights. 1.000 means the hidden values cost a player fighting alone nothing.
- **Hidden values, crowded target**: the same test with 39 other simulated players attacking the target. It is reported only; no check fails when it drops.

## Results

<!-- GENERATED:accuracy -->
<!-- Do not edit: written by `make wiki-build` (tools/wiki/manifest.lua). -->
| Class | Specialization or priority | Matches wowsims | Hidden values, solo | Hidden values, crowded target |
|---|---|---|---|---|
| Druid | Balance | 0.918 / 0.816 | 0.994 / 0.972 | 0.882 / 0.881 |
| Druid | Feral | 0.989 / 0.956 | 0.984 / 0.960 | 0.979 / 0.944 |
| Druid | Guardian | 0.965 / 0.965 | 0.907 / 0.900 | 0.829 / 0.813 |
| Hunter | Beast Mastery Turret | 0.796 / 0.796 | 0.987 / 0.987 | 0.985 / 0.985 |
| Hunter | Marksmanship Turret | 1.000 / 1.000 | 0.997 / 0.997 | 0.998 / 0.998 |
| Hunter | Survival | 0.964 / 0.964 | 0.983 / 0.981 | 0.986 / 0.986 |
| Hunter | Survival Melee | 1.000 / 1.000 | 0.992 / 0.992 | 0.993 / 0.993 |
| Hunter | Survival Turret | 1.000 / 1.000 | 0.999 / 0.999 | 0.997 / 0.997 |
| Mage | Arcane | 0.984 / 0.688 | 0.985 / 0.549 | 0.988 / 0.549 |
| Mage | Fire | 0.963 / 0.778 | 0.980 / 0.745 | 0.980 / 0.747 |
| Mage | Frost | 0.982 / 0.982 | 0.995 / 0.926 | 0.997 / 0.953 |
| Mage | Frostfire | 1.000 / 0.909 | 0.891 / 0.818 | 0.882 / 0.795 |
| Paladin | Holy Shock | 0.985 / 0.985 | 0.991 / 0.991 | 0.987 / 0.987 |
| Paladin | Protection | 0.907 / 0.907 | 1.000 / 1.000 | 1.000 / 1.000 |
| Paladin | Retribution | 0.970 / 0.864 | 0.990 / 0.990 | 0.993 / 0.988 |
| Paladin | Retribution Seal of Fury | 0.955 / 0.910 | 0.995 / 0.986 | 0.993 / 0.983 |
| Priest | Shadow | 1.000 / 1.000 | 0.997 / 0.997 | 0.997 / 0.998 |
| Rogue | Assassination | 0.990 / 0.990 | 0.991 / 0.991 | 0.996 / 0.996 |
| Rogue | Combat | 0.982 / 0.982 | 0.995 / 0.995 | 0.995 / 0.994 |
| Rogue | Subtlety | 0.990 / 0.990 | 0.994 / 0.979 | 0.995 / 0.982 |
| Shaman | Elemental | 0.990 / 0.981 | 0.996 / 0.920 | 0.995 / 0.934 |
| Shaman | Enhancement | 1.000 / 0.840 | 0.971 / 0.173 | 0.967 / 0.176 |
| Warlock | Affliction | 0.897 / 0.824 | 0.994 / 0.809 | 0.972 / 0.820 |
| Warlock | Demonology | 0.991 / 0.940 | 0.996 / 0.996 | 0.987 / 0.987 |
| Warlock | Destruction | 0.964 / 0.964 | 0.996 / 0.996 | 0.982 / 0.982 |
| Warlock | SM Ruin | 0.894 / 0.872 | 0.996 / 0.981 | 0.979 / 0.963 |
| Warlock | Shadow Brand | 0.835 / 0.825 | 0.998 / 0.998 | 0.981 / 0.981 |
| Warrior | Arms | 0.916 / 0.916 | 0.961 / 0.961 | 0.875 / 0.875 |
| Warrior | Fury | 0.922 / 0.922 | 0.905 / 0.911 | 0.846 / 0.863 |
| Warrior | Fury 2H | 0.935 / 0.935 | 0.963 / 0.963 | 0.907 / 0.907 |
| Warrior | Fury (level 24) | n/a | 0.928 / 0.928 | 0.863 / 0.863 |
| Warrior | Protection | 0.972 / 0.981 | 0.852 / 0.852 | 0.799 / 0.799 |

n/a: wowsims has no fight log for this case.
<!-- /GENERATED -->

## Lowest values

- **Matches wowsims, full information:** Beast Mastery Turret (0.796) and Shadow Brand (0.835) are the lowest. Every other priority is at 0.89 or above.
- **Hidden values, full information:** the two tanks are the lowest: Warrior Protection (0.852 solo, 0.799 crowded target) and Guardian (0.907 solo, 0.829 crowded target). Both spend rage gained from hits they take, which the game hides.
- **Live-like:** the largest drops are for priorities that depend on the player's own buffs: Enhancement (0.173 solo), Arcane (0.549 solo, 0.688 matches wowsims), Fire (0.745 solo) and Affliction (0.809 solo). Priorities that test none of their own buffs do not change.

## What the numbers do not show

- Live play. The tests have no boss mechanics, no movement and a single target.
- Damage. The numbers count matching decisions, not damage done.
- Priorities that are not in the table. The measurements come from the version named in the facts table above; a priority added after it has no row until the next measurement.

## See also

- [What Hekili Forever can and cannot know](What-Hekili-Forever-Can-And-Cannot-Know)
- [wowsims priorities explained](APL-wowsims-Packs-Explained)
