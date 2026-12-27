# Mutants Rising

Mutants Rising: a fan-made Fallout 2 mod

"When mutants kill and destroy all that matters in your life—what can you do? As the last hope of a dead town, will you seek justice for the dead and help the survivors? Or will you lose your way in this big, nasty world that's waiting for you? Can anyone, for that matter, good or evil, survive for long in a world where most problems are solved at the end of a knife or with a burst of gunfire?"

## About the mod

Mutants Rising is a free, game-sized total conversion mod for Fallout 2 that continues the saga of the Chosen One 20 years after the events of Fallout 2. The protagonist, an orphan in Cassidy's care, must find a way to replace Cassidy's failing heart, find the Chosen One, who disappeared several years ago, stop an army of hostile mutants and learn the truth about their real parents.

## Installation

Mutants Rising requires a Fallout 2 installation. The game can be bought on platforms such as GOG or Steam.

There are two supported ways to run the mod:

- **Windows:** Fallout 2 with the sfall patch
- **Windows, macOS, Linux, iOS, Android:** Fallout 2 Community Edition (F2:CE)

Mutants Rising was originally developed and tested with the original Fallout 2 executable and sfall.

F2:CE is a recent, open-source implementation of the Fallout 2 engine and allows the game to run on multiple platforms, including Windows, macOS, Linux, iOS and Android. While F2:CE is compatible with Mutants Rising, it has not been thoroughly tested on this version yet.

The savegames between the two versions are compatible, meaning you can switch between one and the other. We can recommend running the game with F2:CE as it is a modern implementation of the engine and is under continuous development. However, should you encounter any issues, please see the [bug reporting](#bug-reporting) section on how to report them.

### Download the mod

- **Download** the [latest Mutants Rising release](https://github.com/Tygernoot/fo2-mutantsrising/releases/latest).
- **Extract** the downloaded archive into your existing Fallout 2 installation

For example, if you have installed the game in `C:\GOG Games\Fallout 2\`, the folder structure should look as follows:

```
C:\GOG Games
└── Fallout 2
   ├── MutantsRising
   │  ├── data/
   │  ├── mods/
   │  ├── fallout2.exe
   │  ├── fallout2-ce.exe
   │  ├── f2_res.ini
   │  ├── ddraw.ini
   │  └── <other files>
   ├── master.dat
   └── critter.dat
```

To launch the mod on Windows, run `fallout2.exe` or `fallout2-ce.exe` from the `MutantsRising` folder.

For **macOS**:

GoG used to provide a macOS installer for Fallout 2, until the game was replaced with an updated version when Bethesda re-released it.

If you own "Fallout 2 Classic", you can follow the instructions below:

- Install the macOS version from GoG
- Go into your Applications folder, control-click or right-click the Fallout 2 application and click "Show Package Contents"
- Navigate to Contents/drive_c/GOG Games/Fallout 2/
- Extract the MutantsRising folder in there
- Download the latest [Fallout II Community Edition.dmg](https://github.com/fallout2-ce/fallout2-ce/releases)
- Open the `Fallout II Community Edition.dmg` and copy the `Fallout II Community Edition.app` into the Contents/drive_c/GOG Games/Fallout 2/MutantsRising folder
- Launch Fallout II Community Edition.app (you may want to keep it in your Dock or create an alias to it)

If you own "Fallout 2" on GoG or any other platform that only provides a Windows version, we recommend the following steps:

- Install Fallout 2 on any Windows machine
- Create a folder on macOS (e.g. `/Applications/Fallout2`)
- Extract the MutantsRising archive into this folder. You should now have `/Applications/Fallout2/MutantsRising`.
- Copy the master.dat and critters.dat into the `/Applications/Fallout2` folder.
- Download the latest [Fallout II Community Edition.dmg](https://github.com/fallout2-ce/fallout2-ce/releases)
- Open the `Fallout II Community Edition.dmg` and copy the `Fallout II Community Edition.app` into `/Applications/Fallout2/MutantsRising`
- Launch Fallout II Community Edition.app

Alternatively, you can extract the files from the Windows GoG installer with a tool such as [innoextract](https://github.com/dscharrer/innoextract).

### HOTFIX

There are two fixes available:

1. An issue crept into release v1.0.0 where a traveler in a random encounter could point you towards old Fallout 2 locations. This fix now points you towards the correct locations.
2. The elevator in Groom Lake did not teleport you to the correct floor, but an empty map. This has been resolved.

To install the hotfix:

- Download [hotfix_v1.0.0.zip](https://raw.githubusercontent.com/Tygernoot/fo2-mutantsrising/main/hotfix/hotfix_v1.0.0.zip)
- Extract `ECTRVLR.int` into `../MutantsRising/mods/mr/scripts` and overwrite the existing file
- Extract `GROOMS3.int` into `../MutantsRising/mods/mr/scripts` and overwrite the existing file
- Extract `elevator.ini` into `../MutantsRising` and overwrite the existing file

### Configure resolution

**Fallout 2 with sfall patch**

- Edit `f2_res.ini`

sfall comes with a built-in high resolution patch, as the original game was only available in 640x480.

You can configure the resolution settings in `f2_res.ini`.

The most notable settings are:

```
; Set SCALE_2X=1 to scale the game x2.
; Note: This will increase the minimum resolution from 640x480 to 1280x960.
SCALE_2X=1

; Set the Fullscreen resolution here.
SCR_WIDTH=1280
SCR_HEIGHT=960

; Set WINDOWED=1 to enable windowed mode.
WINDOWED=0

; Set WINDOWED_FULLSCREEN=1 to play Fallout in a borderless fullscreen top level window (requires WINDOWED=1).
WINDOWED_FULLSCREEN=0
```

You can also use `f2_res_Config.exe` to configure `f2_res.ini`. It has a friendly user interface. Note that this tool says "The Hi-Res Patch is Disabled." This is normal, as sfall now has a built-in high-resolution patch and there is normally no need to use the separate patch. However, if you encounter issues with the built-in patch, you can disable it in `ddraw.ini` (set `HiResMode=0`) and enable the Hi-Res Patch through `f2_res_Config.exe`.

**Fallout 2 Community Edition**

- MutantsRising is bundled with Fallout 2 Community Edition. If you want to make sure you have the latest version, you can download the [latest Mutants Rising release](https://github.com/Tygernoot/fo2-mutantsrising/releases/latest) and extract the files (ce.dat and fallout2-ce.exe) from the zip into the MutantsRising folder.
- Open the MutantsRising folder and edit `fallout2.cfg`.
- Set the resolution under the `[screen]` section:

```ini
[screen]
resolution_x=1920
resolution_y=1080
scale=2
windowed=0
mouse_lock=0
```
- resolution_x and resolution_y define the display resolution.
- scale controls how much the game is enlarged relative to its original size.
- Set windowed=1 to run in a window or windowed=0 for fullscreen.


### (Optionally) Edit mod settings

You can edit `ddraw.ini` (sfall), `fallout2.cfg` (F2:CE) if you want to change the settings for Mutants Rising.

The files are already preconfigured, and you should not have to change anything here. However, you can look through them if you wish to change specific behavior in the game.

Should you wish to customize further, please refer to the [sfall ddraw.ini](https://github.com/sfall-team/sfall/blob/master/artifacts/ddraw.ini) or [F2:CE configuration page](https://github.com/fallout2-ce/fallout2-ce#configuration).


## Mod Updates

When updating, download the latest release and extract it somewhere outside your existing `MutantsRising` folder. Copy over the new files, except `f2_res.ini`, `ddraw.ini` and `fallout2.cfg` to avoid overwriting your own configuration changes. Back up your savegames before updating.

We try to keep changes backward compatible to avoid the risk of breaking something. Please refer to the release notes [on the release page](https://github.com/Tygernoot/fo2-mutantsrising/releases/latest) to see what has changed.


## Useful things to know

- Press Shift to highlight objects
- Savegames are stored in `MutantsRising/data/SAVEGAME`
- For the best experience, it is usually recommended to take your monitor's resolution and enable scaling. Don't pick a very high resolution without scaling, it will make the game look very small (zoomed out). Preferably test and pick something that allows you to see the details (and pixels). Caution: Not all resolutions may work! Some resolutions might cause the game to crash at startup if it cannot initialize that resolution.
- Yes, we will release the full scripts and allow community participation in due time when the game is considered stable.
- Dumb characters (intelligence <= 3) have different dialogue and quest lines. When creating your character, beware that when playing as 'dumb' some quests or dialogue might be incomplete. We focused on the 'normal' experience first and foremost, and tend to fix any problems with the dumb characters later. You should still be able to complete the game.


## Bug reporting

We have a substantial list of known issues or things we would like to improve. Should you encounter any issues, please report them through GitHub:

- Report issues on [GitHub](https://github.com/Tygernoot/fo2-mutantsrising/issues)

Alternatively, join the discussion through Discord or the NMA forum:
- [Discord](https://discord.gg/mcaqxFmy8v)
- [No Mutants Allowed](https://www.nma-fallout.com/threads/mutants-rising.220268/)
