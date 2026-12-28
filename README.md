# Radar Clock

The radar clock, in UTC.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Radar-Clock/releases/latest) · [Manual in PDF](manual/Radar-Clock-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Radar-Clock/total?label=downloads)

![Radar Clock](images/radar-clock.png)

## Install and use, in short

1. Download [`Radar-Clock-Quick.exe`](https://github.com/pmlgdfp/Radar-Clock/releases/latest/download/Radar-Clock-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRCLOCK` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **Radar Clock** shows the UTC time in a small window.

### What it is for

- Always see the time.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Radar-Clock/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Radar-Clock-Quick.exe`](https://github.com/pmlgdfp/Radar-Clock/releases/latest/download/Radar-Clock-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Radar-Clock-Setup.exe`](https://github.com/pmlgdfp/Radar-Clock/releases/latest/download/Radar-Clock-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Radar-Clock.zip`](https://github.com/pmlgdfp/Radar-Clock/releases/latest/download/Radar-Clock.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Radar-Clock.dll`](https://github.com/pmlgdfp/Radar-Clock/releases/latest/download/Radar-Clock.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Radar-Clock-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Radar Clock** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Radar-Clock-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Radar-Clock-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Radar-Clock.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Lines of the settings

Only by hand. The quick way and the installer already add them.

This way the clock of TopSky stays closed, and you do not have two.

| File | Where | What to type |
|---|---|---|
| `TopSkySettingsLocal.txt` (TopSky folder) | At the top | `Window_Clock=0` |

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Radar-Clock.dll**.
3. Click **Radar Clock** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Radar-Clock-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Radar-Clock-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Radar Clock**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The Clock Window

![The Clock Window](images/radar-clock-numbered.png)

| No. | What it is |
|---|---|
| **1** | Title bar: drag it to move the window. The square on the right closes it. |
| **2** | UTC time, with hours and minutes. |

## Step by step

### Opening and closing

1. Type `.LFRCLOCK` and press <kbd>Enter</kbd>. The window appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

## Commands

| Command | What it does |
|---|---|
| `.LFRCLOCK` | Opens or closes the clock. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Radar-Clock/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Radar-Clock
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
