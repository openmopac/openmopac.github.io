---
title: "Download"
description: "Download and installation instructions for MOPAC"
---

The latest version of MOPAC can be downloaded as either a graphical installer or a compressed archive for Linux, Mac, or Windows.

**latest version:** 23.3.0 (December 29, 2026)

| Linux | Mac (Apple silicon) | Mac (Intel) | Windows |
|:-:|:-:|:-:|:-:|
| {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-linux.run" >}} installer {{< /button >}} | {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-mac-arm64.pkg" >}} installer {{< /button >}} | {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-mac.pkg" >}} installer {{< /button >}} | {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-win.exe" >}} installer {{< /button >}} |
| {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-linux.tar.gz" >}} archive {{< /button >}} | {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-mac-arm64.zip" >}} archive {{< /button >}} | {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-mac.zip" >}} archive {{< /button >}} | {{< button href="https://github.com/openmopac/mopac/releases/download/v23.3.0/mopac-23.3.0-win.zip" >}} archive {{< /button >}} |

**Changed in this version:** MOPAC now uses one thread unless you ask for more. For large systems, particularly with MOZYME, add the keyword
[`THREADS=n`](https://openmopac.net/Manual/threads.html) to use `n` processor cores. Some heats of formation also change.
See the [release notes](https://github.com/openmopac/mopac/releases/tag/v23.3.0) before you upgrade.

This version of MOPAC is distributed under the open-source [Apache 2.0 license](https://github.com/openmopac/mopac/blob/main/LICENSE),
and the source code of MOPAC can be downloaded from its GitHub [repository](https://github.com/openmopac/mopac).
MOPAC can also be obtained through several other distribution channels. See below for links to more information on how
to download and install MOPAC.

Please cite its open-source release paper in the Journal of Open-Source Software at
[https://doi.org/10.21105/joss.08025](https://doi.org/10.21105/joss.08025) when using MOPAC in scientific publications.
