+++
title = "How an app finds its libraries"
description = "How Panpak chooses between the libraries in a package and those of your system, and why the libglvnd graphics family always comes from one side."
+++

# How an app finds its libraries

Panpak resolves the libraries: those in the package first, and the graphics drivers from the system. A package built from source also carries a C library and Wayland libraries, used only where the system’s are too old. The OpenGL dispatchers (libglvnd) come all from the system when it has the complete set, otherwise all from the package. A missing or incoherent set is an error, never a guess.

## The libglvnd family

libglvnd is a small set of graphics libraries. They pass an app’s OpenGL, OpenGL ES and EGL calls to your graphics driver. Panpak treats them as one family:

- If your system has the core of the family (`libGLdispatch`) and every part that the package carries or asks for, all of them come from your system.
- Otherwise, all of them come from the package.
- They are never mixed. Parts from two different releases may not work together.

If neither side has all the parts, the app does not start. The message names a part that neither side has, or says that the family is incomplete on both sides. A part that only a plug-in asks for does not stop the app. A package can also ask to take the whole family from your system: then a missing part stops the start. A package that always uses its own C library (such as a converted AppImage that carries all of glibc) also uses its own copy of the family, when that copy has all the parts.

A family taken from the package can still work with your system’s graphics driver. This was tested with Mesa.

[Exact rules: PANPAK-FORMAT.md, section 7](https://github.com/panpak/panpak/blob/037f4b1020f0b2fa3847f19d96220b75fe68a103/PANPAK-FORMAT.md#7-abi-resolution-abi-normative) · [Test data](https://github.com/panpak/panpak/tree/037f4b1020f0b2fa3847f19d96220b75fe68a103/docs/bench-data/glvnd)

## What a package built from source needs

- **bubblewrap**, for the isolated view. On Ubuntu 24.04 you also have to turn on its AppArmor profile once, for now; `panpak doctor` gives the commands.
- **glibc 2.39 or later** (Ubuntu 24.04 has it). If the app needs a newer C library than yours, the package brings it. An older system works only when its own C library is new enough for the app.

[Source: requirements](https://github.com/panpak/panpak/blob/3a2f5bf96d0f2978b05424bd649fa7db06cb8581/docs/REQUIREMENTS.md)

## GLib

GLib is one family too. All of it comes from your system when your system’s copy has everything the package’s copy has. When the package’s copy is newer, all of it comes from the package. So on Fedora an app built on Debian can use your system’s GVfs: in a test on Fedora 45 on 7 December 2026, it could list the trash. [Test data](https://github.com/panpak/panpak/blob/3a2f5bf96d0f2978b05424bd649fa7db06cb8581/docs/COMPATIBILITY.md#gio-modules-of-the-system-and-the-glib-of-the-package-measured-2026-12-07)

**Known limits.** When the package’s GLib is used, an app built on Debian does not find the system’s GLib modules on distributions such as Fedora or AlmaLinux. When neither copy has everything the other has, a newer system module can still stop the app.

## Spell checking

The spell-checking library, Enchant, comes from your system, with your dictionaries, when your system’s copy has everything the app asks of it. Otherwise the package’s copy is used and, in the isolated view, the app has no spell check. In a test on Ubuntu 24.04 on 7 and 8 December 2026, GNOME Text Editor 51 crashed at every start without this rule (0 out of 5) and started 5 times out of 5 with it. [Test data](https://github.com/panpak/panpak/blob/3a2f5bf96d0f2978b05424bd649fa7db06cb8581/docs/COMPATIBILITY.md#enchant-of-the-system-and-of-the-package-measured-2026-12-07-and-2026-12-08)

[Exact rules for these families: PANPAK-FORMAT.md, section 7.7](https://github.com/panpak/panpak/blob/3a2f5bf96d0f2978b05424bd649fa7db06cb8581/PANPAK-FORMAT.md#77-the-glibc-wayland-glib-and-enchant-families-normative)
