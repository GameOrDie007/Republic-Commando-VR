# Star Wars Republic Commando VR

![Star Wars Republic Commando VR](docs/images/header.jpg)

The 2005 Star Wars Republic Commando in a PC VR headset, the whole campaign, by Game Or Die. You look out through Delta
Three-Eight's visor with the helmet HUD in stereo around you, and Delta Squad goes where you point. No headset on? The game
plays flat, as before.

## What you need

- Windows 10 or 11 and a PC VR headset.
- Your own copy of Star Wars Republic Commando for PC: Steam, GOG or the disc. It is not included.
- A 32-bit OpenXR runtime, because the game is 32-bit. Virtual Desktop, Steam Link / SteamVR and the Meta Quest Link app each
  set one up when you start them.

## Install

1. Download `Republic-Commando-VR-1.0.1-PCVR.zip` from the
   [latest release](https://github.com/GameOrDie007/Star-Wars-Republic-Commando-VR/releases/latest) and unzip it anywhere.
2. Double-click `Setup.bat`. It finds your game by itself (every Steam library, GOG, the usual folders). If it does not, drag
   the game's folder onto the window. The mod goes in first, then Setup downloads the HD textures (941 MB, once; 1.9 GB on the
   drive). The game plays without them too.
3. Start Virtual Desktop, Steam Link / SteamVR or Quest Link, then start the game from Steam. A GOG or disc copy starts as it
   always did, or from the desktop shortcut Setup offers.

The first menu asks how you want to play: **Modern** (aim with your gun hand; reload, strike and throw with your own hands) or
**Classic** (aim with your head, every action on a button).

Setup never touches your saves, and updating keeps your settings. To take the mod out, run `Uninstall.bat` in the VR folder
inside the game's folder.

## Playing in VR

- The left stick walks, the right stick turns and changes weapon. The right trigger fires, the left trigger throws a grenade.
  A jumps, B crouches, X reloads, the right grip uses things, the left grip strikes with the wrist blade.
- Hold Y and push the right stick for squad orders: up for Search and Destroy, down for Form Up, left for Secure Position,
  right for Recall.
- Hold the right stick's click for the weapon ring: the fight slows down while you reach for a gun. Tap it to zoom.
- Pull the magazine and push in a fresh one, swing the wrist blade, throw a grenade with your arm, raise the scope to your eye,
  steady the rifle with both hands.
- Your hands and your gun stop at walls, consoles and people. Shields and health are on your left wrist, ammo on your right.
- The Game Tome is the game's own manual as a book you leaf through, with the controls and pages for your own notes.
- GAME OR DIE OPTIONS, in the main menu and the pause menu, has the rest: left-handed play, snap turning, the comfort vignette,
  seated reach, the size of the HUD and every button.
- Hold both grips to recenter.

## FAQ

**Which headsets?** Played on a Meta Quest 3 over Virtual Desktop and Steam Link. Valve Index, HTC Vive and Windows Mixed
Reality controllers have their own button maps, but nobody here has held them yet. Pico and Pimax should work, not tested on
the headset.

**Is the multiplayer in VR?** No, only the campaign.

**The game starts flat with the headset on.** Start the VR runtime first, then the game. If your antivirus took
`GameData\System\d3d8.dll` away, restore it, exclude the game's folder and run Setup again.

**Something went wrong?** `Collect logs.bat` in the VR folder puts the logs in one zip on your desktop. Open an issue on this
page, attach it and say what happened.

Everything else, every control and every option page, is in the README inside the download.

## For tools and hubs

`Setup.bat -Quiet -Json [-Detect | -Uninstall | -Collect] [-NoShortcuts] [-NoHdTextures] [-GamePath "<game folder>"]`. Exit
codes: 0 done, 1 no game found, 2 error. The installed version is in `VR\version.txt` in the game's folder.

## Support

Mods are always free. If you'd like to support more ports: https://patreon.com/GameOrDie

## License

Free to play; all rights reserved by Game Or Die (see LICENSE). Star Wars Republic Commando and its names belong to their
owners. Other people's parts keep their own licenses, listed in the download's LICENSES folder.
