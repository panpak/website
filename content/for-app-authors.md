+++
title = "For app authors"
description = "Prepare the Panpak tools, convert an AppImage or build a signed Linux app package from a source recipe."
+++

# For app authors

{{ header_image(name="speed", alt="The Panpak robot riding a package across a network of Linux computers") }}

**Pre-beta.** Use trusted inputs and disposable test data. Please hold off on publishing packages while the format and review process are still in development.

## Prepare the tools

From a checkout of the [Panpak source](https://github.com/panpak/panpak), build the command and its companion stub. On the documented x86-64 build path, run the following in the same shell. Create your personal signing key once and keep the recovery phrase on paper.

```sh
./build.sh
export PATH="$PWD/target/x86_64-unknown-linux-musl/release:$PATH"
panpak key new
```

To update Panpak later, run `git pull` and then `./build.sh` in the same folder. The background jobs use the new copy too.

## From an AppImage

Substitute your local AppImage filename and app ID. Conversion packs and signs the result with your key. Inspect it to see its permissions. The recorded origin identifies the input AppImage, and the signature identifies you as the converter.

```sh
panpak convert Etcher.AppImage --id io.example.app -o app.panpak
panpak inspect app.panpak
```

A converted LibreOffice 26.8 opens its window at the first start. Its AppImage names a program that exits at the first start with the code 81 (“start me again”). So `convert` uses the start script that LibreOffice’s authors put next to it, which starts the program again. Checked on Ubuntu 24.04: the first start opens Writer, with no warning. [Source: changelog](https://github.com/panpak/panpak/blob/dea264a11e4fcc6cf8c260adc3e636bf3403580d/CHANGELOG.md)

If you already have an unpacked tree and manifest, the quick start builds an example directory called `hello` with a separate key called `hello.key`. After preparing those inputs, pack it directly.

```sh
panpak pack hello --stub ./target/x86_64-unknown-linux-musl/release/panpak-stub --secret-file hello.key -o hello.panpak
panpak inspect hello.panpak
```

[Quick start, including the tree and manifest](https://github.com/panpak/panpak/blob/main/QUICKSTART.md)

## From source

Use the GNOME Text Editor recipe in the [project README](https://github.com/panpak/panpak#simple-for-developers). Save it as `panpak.toml` in a recipe directory and run the following from that directory. The first build needs network access for the build environment and sources.

```sh
panpak build . -o editor.panpak
panpak inspect editor.panpak
```

The source-build notes describe the recipes tested for GNOME Text Editor, qBittorrent and Ghostty, including how the builds collect libraries and plug-ins. [Source-build notes](https://github.com/panpak/panpak/blob/main/docs/SOURCE-BUILD.md)

An app built from source follows the language of your session: the build puts the translations that its programs use into the package.

A built package also carries the C library of its build image, and the Wayland libraries when the app uses Wayland. They are used only where the system’s are too old. For this, the build points the app’s programs to a loader at `/t/.farm/loader`. Character conversion still uses the system’s modules. In tests on 6 December 2026, a package built on Debian 14 ran on Ubuntu 24.04 and AlmaLinux 10. [Test notes](https://github.com/panpak/panpak/blob/3a2f5bf96d0f2978b05424bd649fa7db06cb8581/docs/SOURCE-BUILD.md?plain=1#L257-L260) · [Exact rules](https://github.com/panpak/panpak/blob/3a2f5bf96d0f2978b05424bd649fa7db06cb8581/PANPAK-FORMAT.md#77-the-glibc-wayland-glib-and-enchant-families-normative)
