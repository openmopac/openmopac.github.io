---
draft: false
title: "Installation"
description: "further information about stand-alone installer"
summary: "how to install MOPAC using the stand-alone installers"
weight: 1
---

The graphical installer for Linux (`.run`) and Windows (`.exe`) is created using the [Qt Installer Framework](https://doc.qt.io/qtinstallerframework/).
It prompts the user for an installation directory and adds the MOPAC executable to the system path.
Macs have a standard installer package (`.pkg`), which also adds MOPAC to the path.

The compressed archive (`.tar.gz` or `.zip`) contains the MOPAC executable in the `/bin` directory, which depends on shared libraries
contained in the `/lib` directory on Linux/Mac or the `/bin` directory on Windows.
The Linux/Mac MOPAC executable will look for the shared library at the relative path `../lib`, so the relative locations of `/bin` and `/lib` must be preserved.
If you want the MOPAC executable or library to be in your path, then you have to add them yourself using environment or registry variables.

The open-source version of MOPAC does not require a password to activate, unlike the previous commercial versions of MOPAC.

MOPAC installation should be straightforward with a few OS-specific caveats.

## Linux

The Qt Installer Framework may not be compatible with all Linux distributions. While it is primarily meant to be used on a graphical desktop,
the installer can also be run from a Linux command prompt using the syntax:
```
./mopac-x.y.z-linux.run install --accept-licenses --confirm-command --root type_installation_directory_here
```
The minimum glibc version required for the precompiled version of MOPAC on Linux is currently 2.17, but that may increase for future MOPAC versions.

The pre-built MOPAC executables use the RPATH system on Linux to connect with its shared libraries, including the `libiomp5` Intel OpenMP redistributable library.
The `libiomp5` library is not properly versioned, and the recent version used by MOPAC is not compatible with older versions that might also exist on a user's machine.
If a directory containing an old version of `libiomp5` is in the shared library path (`LD_LIBRARY_PATH`), this will override the RPATH system, 
link MOPAC to the wrong library, and cause an error in MOPAC execution. The use of `LD_LIBRARY_PATH` is generally discouraged, and there is no simple workaround 
available. The newer version of `libiomp5` is backwards compatible, so replacing the offending version with the version used by MOPAC should preserve the functionality
of other software that depends on the library.

## MacOS

There are two versions of MOPAC for Macs. Use the Apple silicon version (`mac-arm64`) on Macs with an M1 or later processor; it needs macOS 15 or later.
Use the Intel version (`mac`) on Macs with an Intel processor; it needs macOS 11 or later.

The installer lets you choose who can use MOPAC:

- **Only you:** MOPAC is installed in `~/opt/mopac`. No administrator password is needed.
- **All users of the Mac:** MOPAC is installed in `/opt/mopac`. This needs an administrator password.

If MOPAC 23.2.6 or earlier is installed in `/opt/mopac`, uninstall it first. After installing, open a new Terminal window so that the `mopac` command is found.

To uninstall MOPAC, run `~/opt/mopac/uninstall-mopac.sh` or `/opt/mopac/uninstall-mopac.sh` in Terminal.

The installers and programs are signed, with Paul Saxe as the publisher, and have been checked (notarized) by Apple.

Like Linux, the Intel version can have `libiomp5` compatibility problems if an old library version is in the shared library path (`DYLD_LIBRARY_PATH`).
However, this problem can be fixed on MacOS by moving the offending directories to the failsafe shared library path, `DYLD_FALLBACK_LIBRARY_PATH`,
which has a lower priority than the RPATH.

## Windows

The installer and programs are signed. When you start the installer, Windows asks whether to allow it to make changes, and should show "Verified publisher: Paul Saxe".
If Windows Defender still stops a new version from running, click "more info", check that the publisher is Paul Saxe, and click "run anyway".

The uninstaller is not signed, so Windows shows "Unknown publisher" when you uninstall MOPAC. This is expected.
