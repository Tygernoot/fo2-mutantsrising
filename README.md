# Mutants Rising
Mutants Rising: fan-made Fallout 2 mod 

"When mutants kill and destroy all that matters in your life ---What can you do? As the last hope of a dead town, will you seek justice for the dead and help for the survivors? Or will you lose your way in this big nasty world that's waiting for you? Can anyone, for that matter, good or evil, survive for long in a world where most problems are solved at the end of a knife or with a burst of gunfire?"

## About the mod

Mutants Rising is a free, game-sized total conversion mod for Fallout 2, picking up the saga of the Chosen One 20 years after the events of Fallout 2. The Protagonist, who is an orphan in Cassidy's care, must find a way to replace Cassidy's failing heart, find the Chosen One, who has gone missing several years ago, stop an army of hostile mutants and look for information about his or her real parents.

## Installation

Mutants Rising requires the Fallout 2 files `master.dat` and `critter.dat` from an existing Fallout 2 installation. The game can be bought on platforms such as GOG or Steam.

There are two supported ways to run the mod:

- **Windows:** Fallout 2 with the sfall patch
- **Windows, macOS, and Linux:** Fallout 2 Community Edition (F2:CE)

Mutants Rising was originally developed and tested with the first version.

F2:CE is a recent development and allows playing Fallout 2 on different platforms (Windows, MacOS, Linux, iOS...) with a lot of improvements. While F2:CE has been made compatible with Mutants Rising, it has not been thoroughly tested on this version yet.

We recommend running the game with F2:CE as it is a modern implementation of the engine and is under continuous development. Should you encounter any issues, see the [bug reporting](#bug-reporting) section to report them.

### Windows: Fallout 2 with the sfall patch

1. Download the [latest Mutants Rising release](https://github.com/Tygernoot/fo2-mutantsrising/releases/latest).
2. Extract the downloaded archive to a location of your choice, e.g. C:\Games\MutantsRising
3. Locate `master.dat` and `critter.dat` in an existing Fallout 2 installation and copy both files into the MutantsRising folder.

The folder structure should look as follows:
```
C:\Games\
└── MutantsRising\
    ├── Mods
    ├── fallout2.exe
    ├── master.dat
    ├── critter.dat
    ├── f2_res.ini
    ├── ddraw.ini
    └── <other files>
```

4. Edit f2_res.ini

sfall comes with a built-in high resolution patch, as the original game was only available in 640x480.

You can configure the resolution settings in the f2_res.ini.

The most notable settings are:

```
; Set SCALE_2X=1 to scale the game x2.
; Note: This will increase the minimum resolution to from 640x480 to 1280x960.
SCALE_2X=1

; Set the Fullscreen resolution here.
SCR_WIDTH=1280
SCR_HEIGHT=960

; Set WINDOWED=1 to enable windowed mode.
WINDOWED=1

; Set WINDOWED_FULLSCREEN=1 to play Fallout in a borderless fullscreen top level window (requires WINDOWED=1).
WINDOWED_FULLSCREEN=1
```

You can also use f2_res_Config.exe to configure the f2_res.ini, which comes with a GUI. Note that this tool says "The Hi-Res Patch is Disabled." This is normal, as sfall now has a built-in high-res patch and there is normally no need to use the separate patch. However, should you be facing issues with the built-in patch, you can disable it in ddraw.ini (set HiResMode=0) and enable the Hi-Res Patch.

5. (Optionally) Edit ddraw.ini

This file contains mostly sfall-specific settings and is already preconfigured for Mutants Rising.

You should not have to change anything here, but you can look through the file should you wish to change specific behaviour in the game.


### Windows: Fallout 2 Community Edition

1. Download the [latest Mutants Rising release](https://github.com/Tygernoot/fo2-mutantsrising/releases/latest).
2. Extract the downloaded archive to a location of your choice, e.g. C:\Games\MutantsRising
3. Locate `master.dat` and `critter.dat` in an existing Fallout 2 installation and copy both files into the MutantsRising folder.
3. Download the latest fallout2-ce-windows-x64.zip release of [Fallout 2 Community Edition](https://github.com/fallout2-ce/fallout2-ce/releases/latest).
4. Extract the files (CE.dat and fallout2-ce.exe) from the zip into the MutantsRising folder.
5. Open the MutantsRising folder and edit `fallout2.cfg`.

Set the resolution under the `[screen]` section:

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

7. Launch the game using fallout2-ce.exe



### macOS: Fallout 2 Community Edition

1. Download the [latest Mutants Rising release](https://github.com/Tygernoot/fo2-mutantsrising/releases/latest).
2. Extract the downloaded archive to a location of your choice, e.g. /Applications/MutantsRising
3. Download the latest macOS DMG release of [Fallout 2 Community Edition](https://github.com/fallout2-ce/fallout2-ce/releases/latest).
4. Open the DMG file and copy the Fallout II Community Edition.app to the MutantsRising folder.

The structure should look as follows:
```
Applications/
└── MutantsRising/
    ├── Fallout II Community Edition.app
    ├── master.dat
    ├── critter.dat
    ├── fallout2.cfg
    └── <other files>
```

5. Open the MutantsRising folder and edit `fallout2.cfg`.

Set the resolution under the `[screen]` section:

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

fallout2.cfg also contains additional options for F2:CE that improve the quality of life.

We have included default settings for F2:CE. Should you wish to customize further, the [F2:CE configuration page](https://github.com/fallout2-ce/fallout2-ce#configuration) contains more information.

6. Launch Fallout II Community Edition.app from the MutantsRising folder.



<!-- ## Installation

The mod requires files from an installation of Fallout 2. The game can be bought on GOG.com or Steam.

There are two ways of running Mutants Rising:
- Using the vanilla Fallout2 executable, extended by [sfall](https://github.com/sfall-team/sfall).
- Using Fallout 2: Community Engine ([F2:CE](https://github.com/fallout2-ce)), an open-source re-implementation of the engine.

Mutants Rising was originally developed and tested with the first version.

F2:CE is a recent development and allows playing Fallout 2 on different platforms (Windows, MacOS, Linux, iOS...) with a lot of improvements. While F2:CE has been made compatible with Mutants Rising, it has not been thoroughly tested on this version yet.

### Common instructions

1. Download the [latest version](https://github.com/Tygernoot/fo2-mutantsrising/releases/latest/) of the mod.
2. The mod comes as a zip file which contains a MutantsRising folder. Extract the contents of this zip file to a location of choice.
3. Copy master.dat and critter.dat from your existing Fallout 2 installation folder into the MutantsRising folder.

### Vanilla executable

4. Perform configuration (see below)
5. Launch fallout2.exe

### Fallout CE executable

4. Download the latest ([F2:CE](https://github.com/fallout2-ce)) version.
5. Place the contents (fallout2-ce.exe and ce.dat) in the MutantsRising folder.
6. Perform configuration (see below)
7. Launch fallout2-ce.exe

For installation instructions for other platforms, please follow the instructions on the F2:CE website.

## Configuration

There are 3 main configuration files:
- ddraw.ini (sfall configuration)
- f2_res.ini (vanilla resolution settings)
- fallout2.cfg (Fallout2 configuration + F2:CE resolution and quality of life settings)

### Resolution

For the best experience, it is usually recommended to take your monitor's resolution and enable scaling. Don't pick a very high resolution without scaling, it will make the game look very small (zoomed out). Preferably test and pick something that allows you to see the details (and pixels).

Caution: Not all resolutions may work! If the game crashes at startup, it likely means it could not initialize that resolution.

#### Vanilla:

sfall comes with a built-in high resolution patch, as the original game was only available in 640x480.

You can configure the resolution settings in the f2_res.ini.

The most notable settings are:

```
; Set SCALE_2X=1 to scale the game x2.
; Note: This will increase the minimum resolution to from 640x480 to 1280x960.
SCALE_2X=1

; Set the Fullscreen resolution here.
SCR_WIDTH=1280
SCR_HEIGHT=960

; Set WINDOWED=1 to enable windowed mode.
WINDOWED=1

; Set WINDOWED_FULLSCREEN=1 to play Fallout in a borderless fullscreen top level window (requires WINDOWED=1).
WINDOWED_FULLSCREEN=1
```

You can also use f2_res_Config.exe to configure the f2_res.ini, which comes with a GUI. Note that this tool says "The Hi-Res Patch is Disabled." This is normal, as sfall now has a built-in high-res patch and there is normally no need to use the separate patch. However, should you be facing issues with the built-in patch, you can disable it in ddraw.ini (set HiResMode=0) and enable the Hi-Res Patch.

#### Fallout2:CE

The resolution for F2:CE is configured in fallout2.cfg

The most notable settings are:

```
[screen]
mouse_lock=0
resolution_x=1920  ; actual game window size (screen resolution), in pixels
resolution_y=1080
scale=2 ; 1 = original scale, 2 = 2x scale, etc.
windowed=0  ; 0 = fullscreen
```

Please refer to the [F2:CE configuration page](https://github.com/fallout2-ce/fallout2-ce#configuration) for more information.


### ddraw.ini

This file contains mostly sfall-specific settings and is preconfigured for Mutants Rising.

You should not have to change anything here, but you can look through the file should you wish to change specific behaviour in the game.

### fallout2.cfg

fallout2.cfg also contains additional options for F2:CE that improve the quality of life.

We have included default settings for F2:CE. Should you wish to customize further, the [F2:CE configuration page](https://github.com/fallout2-ce/fallout2-ce#configuration) contains more information. -->

## Upgrading

When upgrading, download the latest version of the mod and overwrite the contents in your mod folder.

Note: Beware not to overwrite your f2_res.ini, ddraw.ini and fallout2.cfg files once you have customized these, or you will lose your changes.

We try to keep the changes backwards compatible, but there is always the risk of breaking something when upgrading to a newer version.


## Useful things to know

- Press Shift to highlight objects
- Savegames are stored in MutantsRising/data/SAVEGAME
- For the best experience, it is usually recommended to take your monitor's resolution and enable scaling. Don't pick a very high resolution without scaling, it will make the game look very small (zoomed out). Preferably test and pick something that allows you to see the details (and pixels). Caution: Not all resolutions may work! If the game crashes at startup, it likely means it could not initialize that resolution.
- Yes, we will release the full scripts and allow community participation in due time when the game is considered stable.

## Known Issues

One or two...

- In vanilla/sfall Fallout, some elevators do not always show the correct floor you are on or can display corrupted graphics.
- Dumb characters (intelligence <= 3) have different dialogue and quest lines. When creating your character, beware that when playing as 'dumb' some quests or dialogue might be incomplete. We focused on the 'normal' experience first and foremost, and tend to fix any problems with the dumb characters later. You should still be able to complete the game.



## Fallout-CE compatibility

## AI usage

Almost everything in the game is handcrafted: the scripts, the dialogue, the maps, the artwork, the scenery, the talking heads, the music, the movies...

A lot of the talking heads were recorded a long time ago, which meant dialogue for those characters was locked in. For several talking heads that needed revised dialogue, or those that hadn't been recorded yet, we opted to use computer-generated voices. Some of the original voice actors are no longer around, and it is very difficult to find suitable voice actors. All the other talking heads have actual recorded dialogue.

Once we can find suitable volunteers that fit the role to record the lines, we can replace them.

## Bug reporting

- Link to Discord
- Report issues on GitHub
- Report issues on NMA
