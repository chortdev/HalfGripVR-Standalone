# Half Grip VR

A native **Meta Quest 3** version of **Half Grip Demo**, the driving roguelike
by Half Games. You sit in the car and do everything by hand: turn the wheel,
shift gears, reload, and shoot at other drivers while racing.

It runs on the headset itself. No PC is needed while playing.

Unofficial fan project, not affiliated with or endorsed by Half Games.
Half Grip belongs to its owners. The original game is on
[Steam](https://store.steampowered.com/app/4163360/).

**You need your own copy of Half Grip Demo from Steam** (it is free). Download
`HalfGripVR.apk` from the [Releases page](../../releases). This repository is only
for releases and does not contain source code.

## What you need

- A Meta Quest 3 with
  [developer mode](https://developers.meta.com/horizon/documentation/native/android/mobile-device-setup/)
  turned on.
- Half Grip Demo installed from Steam on a PC. The app accepts the files of the
  December 2026 demo and checks them. It was made with the Linux version; other
  versions may be refused.
- A USB cable, and about 2 GB of free space on the headset.

## Install

1. Install **`HalfGripVR.apk`** with [SideQuest](https://sidequestvr.com/) or any
   other tool that installs APK files.
2. Connect the headset to the PC and copy the whole **`Half Grip Demo`** folder to
   it, for example into `Download`.

   To find the folder in Steam: right-click the game, then
   **Manage > Browse local files**.
3. In the headset open **Library > Unknown Sources > Half Grip VR**. If the game
   files are missing, a window asks for them. Press **Choose the game folder**,
   open `Half Grip Demo`, press **Use this folder** and allow access.
4. Keep the headset on while the files are checked and prepared. The game then
   starts by itself. Next time the app opens the game directly.

### Updating

Install the new APK over the old one. Do not uninstall the old app first, because
that deletes your saves. Keep the `Half Grip Demo` folder on the headset: a new
version prepares the files again and finds the folder by itself. If you deleted
it, copy it again.

### If something goes wrong

- **"There is no HalfGrip_Data folder in it":** choose the `Half Grip Demo` folder
  itself.
- **"Unsupported or damaged file", "Wrong size" or "Missing":** in Steam, check the
  files with **Properties > Installed Files > Verify**, then copy the folder again.
- **"Can't use this folder":** Android does not allow the whole `Download` folder.
  Open `Half Grip Demo` inside it.

## Controls

![Meta Quest 3 controls: the left controller drives, the right controller is your hand](controls.png)

These are for right-handed play. To swap the hands, open the wrist menu and
press **Hand**.

### Right controller: your hand

| Input | Action |
|---|---|
| **Grip** (hold) | Grab the wheel, gear knob, levers, guns or ammo |
| **Trigger** | Fire the gun you are holding, or select in menus |
| **Trigger** while holding a part | Lock or unlock the wheel or handbrake, lock a gun slide open, spin a revolver cylinder |
| **Trigger** with an empty hand | Show the middle finger |
| **A** (hold about 1 second) | Put the car back on the track |
| **B** | Switch the HUD between minimal and full |
| **Stick click** | Open the wrist menu |

### Left controller: your feet

| Input | Action |
|---|---|
| **Trigger** | Throttle |
| **Grip** | Brake |
| **X** | Horn |
| **Y** | Open the wrist menu |
| **Stick click** | Recenter the view |
| **Menu button** | Pause |

### How things work

- **Steering and gears:** touch the wheel or gear knob, hold the grip and move
  your hand. Let go to grab something else.
- **Guns:** grab the gun to raise it. It follows your hand and points where the
  controller points.
- **Reloading:** grab the ammo and bring it close to the gun.
- **Menus:** point the beam from your controller and press the trigger or A/X.
- **Recenter:** look straight ahead and click the left stick, or hold the Meta
  button. The wrist menu also has a recenter button, which waits one second so
  you can look ahead first.

## Settings

Open the wrist menu and choose **Settings**. The most useful ones:

- **Grab mode:** hold the grip, or press once to grab and again to let go.
- **Grab snap:** how close your hand must be to grab something.
- **Auto shift** and **Stick steer:** easier driving.
- **Steady horizon, Vignette, Camera shake:** for motion sickness.
- **Render scale** and **Quality:** lower them if the game stutters.
