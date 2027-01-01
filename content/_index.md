---
description: "MOPAC landing page"
---

{{< alert "cc_flask_logo" >}}
[Join us in our efforts to create, expand, and maintain projects like MOPAC!](https://computationalcatalyst.org)
{{< /alert >}}

<br>

{{< alert "circle-info" >}}
**New in version 23.3.0:** MOZYME is much faster and handles far larger systems. MOPAC now uses one thread unless you ask for more.
[See what has changed](https://github.com/openmopac/mopac/releases/tag/v23.3.0).
{{< /alert >}}

![MOPAC logo](images/logo.png)

# **M**olecular **O**rbital **PAC**kage

Enabling simple, low-cost quantum chemistry calculations since 1983.

- Semiempirical models such as AM1, PM6, and PM7
- COSMO model for implicit solvation
- MOZYME solver for fast closed-shell calculations
- Large systems such as proteins in water with MOZYME: 10,000 atoms on a laptop, 100,000 or more on a server
- Multi-threaded for large systems: add the keyword [`THREADS=n`](https://openmopac.net/Manual/threads.html) to use `n` processor cores, or `THREADS=AUTO` to let MOPAC choose
- Gamma-point treatment of periodic systems in 1D, 2D, and 3D
