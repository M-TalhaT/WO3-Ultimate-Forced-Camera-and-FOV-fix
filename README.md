# Warriors Orochi 3 Ultimate – Camera Fixes (Cheat Engine table)

One Cheat Engine table that fixes three things about the battle camera in **Warriors Orochi 3 Ultimate** on PC (`WO3U.exe`, 64-bit):

- **No more camera snapping back.** Move the camera up or down and it stays there, whether you're standing still, walking or running.
- **Wider field of view (FOV) in battle,** without breaking cutscenes or the HUD.
- **Zoomed-out camera,** using the game's Gauntlet-mode camera distance in every mode.

File: `WO3U_FOV_Zoom_and_No_Pitch_Recenter.CT`

---

## What's in the table

| Entry | What it does |
|---|---|
| **Zoom Out Camera (Gauntlet camera in all modes)** → *Zoom Out 1* / *Zoom Out 2* | Uses the zoomed-out Gauntlet-mode camera settings in every game mode. Two variants: tick **only one at a time**. |
| **Battle Camera FOV (safe)** → *FOV in degrees* | Sets the battle camera's field of view. The game default is **35**. The script starts at **50**; pick another value from the dropdown or type your own (20–120). |
| **No Camera Pitch Re-center** | Remembers the up/down angle you set and keeps the camera there instead of drifting back to the default angle. |
| ↳ *Camera-reset button also restores the default angle* | Off by default. When On, the button that snaps the camera behind your character also resets the up/down angle. |
| ↳ *Save camera log to Desktop* | Only for troubleshooting. Each click saves the last ~20 seconds of camera data to `wo3cam_log.csv` on your Desktop. |

The two options under each main entry appear only after you tick that entry.

---

## Requirements

- Warriors Orochi 3 Ultimate, PC version (`WO3U.exe`)
- [Cheat Engine](https://www.cheatengine.org/) 7.4 or newer

## How to use

1. Start the game.
2. Open Cheat Engine, click the computer icon (top left) and select **WO3U.exe**.
3. **File → Open** and choose `WO3U_FOV_Zoom_and_No_Pitch_Recenter.CT`.
4. Tick the boxes next to the scripts you want. You can tick them in any order, in the menus or mid-battle.
5. To turn a script off, untick it. The game's original behaviour comes back straight away.

Nothing on disk is changed: the scripts only patch the running game in memory. Closing the game removes everything.

---

## Details

### No Camera Pitch Re-center
In the base game, the camera keeps easing back to a fixed up/down angle after you move it, and while you move it also tilts back toward your character. This script:

- Saves your angle and the camera's height above your character each time you move the camera (with the mouse or right stick).
- Puts the camera back at that angle and height every frame after the game's follow camera runs, so moving no longer pulls it back.
- Keeps the camera at least slightly above the ground, so it doesn't sink into the terrain.
- Remembers the angle separately for each camera mode and for each player in split-screen.
- Leaves scripted and cutscene cameras alone.

Left/right camera behaviour, distance, and wall collision are unchanged.

### Battle Camera FOV (safe)
Many FOV tweaks for this game change the value at `WO3U.exe+ADF63C`. That value isn't an FOV setting: it's the number the whole game uses to convert degrees to radians (0.0174533), and 167 instructions in 143 functions read it. Changing it widens **every** camera, so cutscenes show empty "void" past the edge of the set. It can also throw off anything else that converts an angle (HUD gauges acting up have been reported).

This script leaves that number alone. It replaces only the 35° FOV the battle camera sets each frame, so cutscenes and the HUD keep their normal values.

> If you used one of the older FOV edits in the same session, set that value back to `0.01745329238` or restart the game first.

### Zoom Out Camera
Swaps the camera preset the game uses for the Gauntlet-mode one, which sits further back. These two scripts use fixed memory addresses, so they only work on the same `WO3U.exe` build they were made for.

---

## Known limitations

- While your saved angle is active, the game's small automatic tilt on hills and slopes is overridden.
- Near walls or during very high jumps, your character can sit a little off-centre for a moment.
- Tick only one of *Zoom Out 1* / *Zoom Out 2*. Both patch the same spot.

## Troubleshooting

- **A script won't tick, or Cheat Engine says "Not all code is injectable":** make sure Cheat Engine is attached to `WO3U.exe`. If it still fails, your game version is probably different from the one these scripts were made for.
- **The camera still drifts or behaves oddly:** with the camera script ticked, reproduce the problem, then click *Save camera log to Desktop*. Attach `wo3cam_log.csv` when you report the issue.

---

## Credits

- **Camera pitch fix and safe FOV script:** made for this table.
- **Zoom Out scripts:** taken from an existing community table (`WO3U_FOV_and_Gauntlet_Zoom_Out_All_Modes.CT`). All credit for them goes to its original author.

## Disclaimer

Unofficial mod, not affiliated with Koei Tecmo. Use it at your own risk and only in single-player.
