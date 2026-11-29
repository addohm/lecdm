# Lecdm: CurseForge and Wago listing

Copy-paste material for the project pages. Placeholders are in [brackets]. Keep the feature list
in step with README.md.

---

## Basics

| Field | Value |
| --- | --- |
| Name | Lecdm |
| Slug | `lecdm` |
| Game version | WoW: Forever (Interface 16001) |
| Author | addohm |
| License | [choose: All Rights Reserved, MIT, GPLv3 ...] |
| Source | [https://github.com/addohm/lecdm, if the repo is public] |
| Issues | [https://github.com/addohm/lecdm/issues, if public] |

**Images**
- Avatar: `art/lecdm-icon-400.png`
- Banner / header: `art/lecdm-banner.png` (1600x500)

**Categories**
- CurseForge: Combat (main), Buffs & Debuffs, Action Bars, Audio & Video
- Wago: Combat (main), Buffs & Debuffs

**Summary** (the one-liner under the name)

> Blizzard's Cooldown Manager, made better and simple: your cooldowns, buffs and target debuffs
> in bars you lay out, with sounds and glows that work in combat.

**Short tagline** (for images or a Discord post)

> Your cooldowns and buffs, your way.

---

## Description

*(Paste as Markdown. Both sites accept it.)*

### Lecdm

**Blizzard's Cooldown Manager, made better and simpler to manage, for WoW: Forever.**

Blizzard's Cooldown Manager knows things no addon can see in combat. Lecdm builds on what it
knows instead of fighting it: your cooldowns, your buffs from anyone, and your debuffs on the
target, laid out and styled your way from one window. No trips to Edit Mode, no forced reloads,
no reading what the game hides.

**This is an alpha.** It works, it's tested in the open world and in dungeons for its core, and
plenty is still to come. Reports of anything wrong or missing are very welcome.

#### Icon bars: your cooldowns

- As many icon bars as you like; two are made for you from Blizzard's own list for your class.
  Each shows its cooldowns as icons or as timer bars.
- Each icon: the cooldown swipe and countdown, grey on cooldown, a short GCD sweep (or none),
  dark while you can't use it, red while your target is out of range.
- Per spell: always shown, only when ready, only when ready and usable (Overpower, Execute), or
  only on cooldown, and the others close up; faded or glowing while on cooldown; only in a
  stance or form, or only with a talent.
- Drag icons into order in the window's preview; right-click one for its settings.
- Three samples of the spell picked (ready, on cooldown, proc), drawn with its look: right-click
  one for a menu of tick boxes.
- Add spells from a checklist: Blizzard's list, your spellbook, your trinkets and on-use gear,
  and potions, healthstones and other usable items in your bags (with the count); "best in
  your bags" (one icon for the best potion or healthstone you carry); or by ID;
  and empty spaces to group them.
- Spells with charges: the count, the recharge swipe, a glow at full charges.
- Each spell's own border, colour, glow colour and icon.
- A spell's own buff on its icon while it's up (Death Wish, Shield Block, Slice and Dice): its
  time, stacks and a glow, in combat too.
- Icon shapes: square, round, rounded, diamond, hexagon; a background behind a bar.
- Icons show pressed as you press their key.
- The swing timer on Heroic Strike, Cleave, Maul and Raptor Strike (icons and your action
  buttons), and a highlight while one is queued.
- Saved styles: save a look by name and give it to other bars or groups.
- Fonts and outlines for the text, where the count and keybind sit, a keybind badge.
- Anchor bars and buff groups to each other (or a bar to your cursor), so they move together.
- Rows going up or down, a second row's size, and overflow: past so many icons the rest go on
  to another bar.
- Per bar: icon size, spacing, grow from the centre or an edge, vertical, icons per row,
  border and colour, icon zoom, the swipe (reversed, coloured or none), countdown text size
  (red or with a decimal near the end), keybind text (from any bar addon),
  tooltips on hover (always, out of combat, or off).

#### Buffs: yours, everyone's, and your target's

- **Buff groups** show any buff on you, whoever cast it (another priest's Fortitude, world
  buffs, procs), while it's up, as **icons** or **timer bars**.
- Three samples of the buff picked (while up, fading, missing), drawn with its look: right-click
  one for a menu of tick boxes.
- **Keep up** buffs get a fixed place: a copy with a glow while you're missing it, in full
  colour, grey or dimmed red.
- Buffs can show **grey** or **faded** while they're up, so a missing one stands out; icons
  come back to full colour as the buff runs out, in combat too.
- **Only what you set up shows:** Blizzard's own icons and timer bars are hidden. If you want
  your debuffs on the target (only Blizzard can time them), Lecdm can take Blizzard's in, into
  its own places, following each target, and draw them in its own look and size.
- Lecdm's own list of buffs for every class, with every rank (group versions count too: Prayer
  of Fortitude is Fortitude), racials, world buffs, consumables, and weapon enchants (oils,
  sharpening stones, poisons).
- Stack bars: a buff's bar filled by its stacks (Sunder Armor to 5), with ticks and colours.
- Timer bars: texture, colour (class colour too), background, icon (left or right), name (its
  size, or your own) and time each on or off, a spark, a gradient, either direction.

#### Alerts

- Sounds when a spell is ready, when a buff is applied, as it runs out, and when it drops; from
  the game's sounds, all of Blizzard's Cooldown Manager's, or "Say it" (the spell's name,
  spoken); and the name on screen with them.
- A warning as you go into combat without a buff you keep up, and which ones in chat.
- Glows while a spell is ready, while the game highlights it (a proc), while a buff is up, as
  a buff runs out (timed by the game, in combat too), and while a keep-up buff is missing.
- A glow at a number of stacks (Sunder Armor at 5, Flurry at 3), in combat too.
- Eight glow styles (a solid fill among them) in eleven colours or your class colour; the
  pixel glow's dashes, thickness and speed; glows only in combat.
- Quiet when a mob dies with your debuffs on it.
- Defaults for everything, and each spell or buff can have its own.

#### The interrupt bar

- Your focus's (or target's) cast with its name and a shield when it can't be interrupted, your
  interrupt's cooldown next to it, and a sound as it starts casting. In combat too.

#### Button glows

- Glows on your own action buttons (any bar addon's), by rule: while a spell is ready and
  usable, while a buff is up or missing, at a number of stacks, while the target's health is
  under a mark (Execute under 20%), or late in a swing. In combat too.

#### When it shows

- Every icon bar, buff group and Blizzard place: always, only in combat, or in combat or with a
  target; its opacity; faded or hidden out of combat.
- Only when, or hide when: solo, in a party or raid, in an instance, a dungeon, a raid, a
  battleground, mounted, resting, in a vehicle, with an enemy target; all or any of them.

#### Profiles

- Every setting is in a profile, one per character by default ("First Last"); share one between
  characters, copy, rename, delete, reset, or switch by your talents or group role.
- A bar or buff group can be the same in all your profiles (trinkets and potions for everyone).
- Export a profile, an icon bar or a buff group as text, and import what others share.

#### Commands

| Command | |
| --- | --- |
| `/lecdm` | Open or close the options window |
| `/lecdm move` | Unlock everything to drag it; again to lock |
| `/lecdm bars`, `buffs`, `alerts`, `profiles` | Open that tab |
| `/lecdm buff fort keep` | A buff's place from chat (`keep`, `missing`, `up`, `out`) |
| `/lecdm status`, `check`, `log`, `soundlog` | Diagnostics |
| `/lecdm help` | All commands |

The minimap button and the game's addon menu by the minimap open the options too.

#### Good to know

- **Does it read what the game hides in combat?** No. Spells' cooldown state is never hidden,
  and the game draws the swipes; Blizzard's aura containers and Blizzard's Cooldown Manager do
  the knowing for buffs; Lecdm says what and where.
- **Which debuffs on the target**, and their order, are picked in Blizzard's Cooldown Manager
  (`/cdm`, its Buffs tab): only Blizzard can time them. Lecdm has a button to open it.
- **In-combat sounds for buffs** come from Blizzard's Cooldown Manager's announcements, so they
  need the buff tracked there too; out of combat Lecdm sees every buff on you.
- No libraries, no automation: display and sound only.

---

## Screenshots to take

1. Two icon bars in combat: a spell on cooldown (grey, swiping), one glowing ready, one red out
   of range, keybind text on.
2. A buff group as timer bars next to Blizzard's timer bars taken in (Sunder Armor, Thunder Clap
   on the target).
3. A keep-up buff missing: its copy and glow, next to a grey, faded one that's up.
4. The Icon bars tab with the "Add or remove spells" checklist open.
5. The Alerts tab, and a spell's ⚙ menu.
6. Everything unlocked (the blue shades) being moved.

---

## Release notes

### 0.9.1-alpha (2026-11-29)

After updating, fully restart the game (not just `/reload`): this version adds files.

- **Simpler to set up:** three samples of the spell or buff you pick (ready, on cooldown,
  proc; up, fading, missing), drawn with its look, and a right-click menu of tick boxes. Pages
  open with what's on the bar or group; the rest is behind "Show them".
- **Buffs:** grey and faded while up, back to full colour at your warning time (in combat
  too); a kept-up buff's place while missing in full colour, grey or dimmed red. Lecdm's own
  list of buffs for every class, with every rank and group version, world buffs, consumables
  and weapon enchants. Stack bars and glows at a number of stacks.
- **Sounds:** as a buff runs out, and going into combat without a buff you keep up; all of
  Blizzard's Cooldown Manager's sounds; the name on screen with them.
- **Icon bars:** timer bars, charges, "best in your bags", a spell's own buff on its icon,
  stance, form and talent conditions, shapes, fonts, rows and overflow, anchoring, the swing
  timer, a press highlight, tooltips.
- **New:** the interrupt bar; glows on your action buttons by rule; when to show (solo, party,
  raid, dungeon, mounted, resting...); saved styles; import and export; a bar or group the same
  in every profile.
- **Blizzard's icons and timer bars** are hidden by default. Taken in, the timer bars stack in
  one column, in Lecdm's look and size.
- Fixed: "Hide them" didn't keep Blizzard's icons hidden after logging in.

### 0.9.0-alpha (2026-11-21)

The first alpha: icon bars (spells, trinkets, on-use gear, bag items), buff groups (icons or
timer bars, keep-up buffs with a missing look), Blizzard's icons and timer bars taken in,
alerts (sounds, "Say it", glows), looks and visibility for all of them, profiles, and
diagnostics.
