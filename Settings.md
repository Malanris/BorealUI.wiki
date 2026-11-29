# BorealUI Settings

Type `/cfg` to open the settings. If **Apply** becomes available after a change, click it to reload the UI.

## Cursor tooltips

Under **Tooltip**, enable **Tooltip above cursor** to move standard tooltips next to the pointer.

Enable **Follow the cursor only while holding Shift** to keep tooltips in their usual location until you hold Shift. Releasing Shift returns the tooltip to its original position.

**Show tooltip when Shift is pushed** controls visibility. Leave it off if you want to see tooltips without holding Shift.

Map tooltips with embedded widgets keep their Blizzard placement.

## Chat and action bars

- **Emotes.** Click the button to the left of the **General** chat tab to open Blizzard’s chat menu, which includes emotes and voice emotes.
- **Action bar pages.** Use the arrows to the left of the first action bar to switch pages. The number between the arrows shows the current page.

## Automation

Scroll the right-hand side of the **Automation** panel to reach all settings.

### Druid Flight Form button

On a druid, enable **Druid: Flight Form button (middle mouse button)**. The **M3** button appears near the extra action area when you are in ground Travel Form, out of combat, and in an area where flying is available.

Press the middle mouse button or left-click the on-screen button. It cancels ground Travel Form and casts **Travel Form** again, letting WoW choose the appropriate form. The temporary mouse binding is active while the button is visible.

### Automatic loot rolls

Automatic loot rolls apply only at maximum character level. Under **Automation**, scroll to **Automatic loot rolls (max level)**.

**Item binding** controls which drops are eligible:

- **BoE only** — items that bind on equip. This is the default.
- **BoP only** — items that bind on pickup.
- **BoE and BoP** — items of either binding type.

Items that never bind remain manual. Green, blue, and purple items each have their own setting:

| Mode | What BorealUI does |
| --- | --- |
| Off | Leaves the roll to you |
| Greed | Selects Greed when available |
| Disenchant if available | Selects Disenchant, or Greed if Disenchant is unavailable and Greed is offered |

All three qualities are off by default. If an existing profile had the old automatic roll checkbox enabled, the green-item setting migrates to **Greed**.

### Keyword invites

Enable **Auto invite when whisper keyword** and enter keywords separated by spaces. A whisper triggers an invite only if its entire message matches one keyword. For example, with `inv +` configured, `inv` matches and `hi, inv` does not.

[Back to the wiki home](https://github.com/Malanris/BorealUI/wiki/Home#english) · [Commands](https://github.com/Malanris/BorealUI/wiki/Commands)