+++
title = "How an app finds its libraries"
description = "How Panpak chooses between the libraries in a package and those of your system, and why the libglvnd graphics family always comes from one side."
+++

# How an app finds its libraries

A library is a piece of code that an app shares with other programs. A `.panpak` package carries libraries of its own, and some can come from your system. When the package does not carry its own C library, a library in the package comes from the package and a missing one comes from the system. There are a few exceptions.

## The libglvnd family

libglvnd is a small set of graphics libraries. They pass an app’s OpenGL, OpenGL ES and EGL calls to your graphics driver. Panpak treats them as one family:

- If your system has the core of the family (`libGLdispatch`) and every part that the package carries or asks for, all of them come from your system.
- Otherwise, all of them come from the package.
- They are never mixed. Parts from two different releases may not work together.

If neither side has all the parts, the app does not start. The message names a part that neither side has, or says that the family is incomplete on both sides. A part that only a plug-in asks for does not stop the app. A package can also ask to take the whole family from your system: then a missing part stops the start. A package that carries its own C library uses its own copy of the family when that copy has all the parts.

A family taken from the package can still work with your system’s graphics driver. This was tested with Mesa.

[Exact rules: PANPAK-FORMAT.md, section 7](https://github.com/panpak/panpak/blob/037f4b1020f0b2fa3847f19d96220b75fe68a103/PANPAK-FORMAT.md#7-abi-resolution-abi-normative) · [Test data](https://github.com/panpak/panpak/tree/037f4b1020f0b2fa3847f19d96220b75fe68a103/docs/bench-data/glvnd)
