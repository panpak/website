+++
title = "Measured numbers"
description = "Updates measured with Panpak and Flatpak on the same virtual machine: bytes downloaded and written, CPU time, time and disk space, with the conditions."
+++

# Measured numbers

This page covers updates. The other measures are in the [README](https://github.com/panpak/panpak/blob/037f4b1020f0b2fa3847f19d96220b75fe68a103/README.md#measured-numbers).

## Updates with Panpak and Flatpak

Measured on 2 December 2026. Each cell gives the lowest and highest of three rounds, or one value when they round to the same figure. MB means 1,000,000 bytes.

### Kdenlive 26.08.2 to 26.08.3

| Measure | Panpak | Flatpak |
| --- | --- | --- |
| Downloaded | 46.2 to 46.3 MB | 75.2 to 75.4 MB |
| Written | 672 to 676 MB | 276 MB |
| CPU time, user | 1.6 to 1.7 s | 1.1 to 1.2 s |
| CPU time, system | 5.3 to 5.7 s | 0.9 to 1.0 s |
| Time | 6.9 to 8.3 s | 3.1 to 3.3 s |
| Disk change right after the update | +532.5 MB | −6.0 MB |

### ONLYOFFICE 9.4.0 to 10.0.0

| Measure | Panpak | Flatpak |
| --- | --- | --- |
| Downloaded | 64.8 MB | 137.0 to 137.4 MB |
| Written | 729 to 730 MB | 578 to 595 MB |
| CPU time, user | 1.4 to 1.5 s | 1.6 to 1.8 s |
| CPU time, system | 4.4 to 4.5 s | 1.9 to 2.1 s |
| Time | 7.5 to 7.8 s | 5.3 to 5.8 s |
| Disk change right after the update | +607.6 MB | −230.2 MB |

## The previous version stays for a while

The disk figures above are taken right after the update. At that point Panpak still keeps the previous version, on purpose: it keeps it until the new version has worked, so you can go back. You can also ask Panpak to always keep it, with `panpak keep-previous`. A version is proven after 3 good starts. A start is good when the app runs for 20 seconds or more and is not ended by a signal that you or the system sent. Flatpak removes the previous commit, so its repository shrinks. [Format, section 6.10](https://github.com/panpak/panpak/blob/037f4b1020f0b2fa3847f19d96220b75fe68a103/PANPAK-FORMAT.md#610-kept-versions-and-the-outcome-of-starts-normative-for-what-is-kept-and-when-a-person-is-asked-the-mechanism-is-informative)

## Conditions

- One Fedora Silverblue 45 virtual machine with 4 vCPU, kernel 7.3.4. Flatpak 1.18.4.
- Panpak at commit `5923f89`. Between it and `ba52df6`, the download, the patches, the apply and the collection of the store are the same. The way a new version finds its libraries changed for the libglvnd family. [Check](https://github.com/panpak/panpak/blob/037f4b1020f0b2fa3847f19d96220b75fe68a103/docs/bench-data/readme-2026-12-02/update-code-check.txt)
- Panpak and Flatpak alternated, three rounds each. Before each round the previous version was installed and the caches of the machine were dropped, on both sides. Flatpak used a new user installation with only the previous commit. Each update started with the load under 0.5 and was run by hand.
- Panpak packages were converted on 1 December 2026, with patches for the update, and served over HTTPS from the host of the virtual machine. Flatpak updated from Flathub. The two downloads did not take the same network path.
- Downloaded: bytes received by the network interface. Written and CPU time: the update command and its child processes.
- Disk change: the Panpak store, or the Flatpak repository.

[Summary in the README](https://github.com/panpak/panpak/blob/037f4b1020f0b2fa3847f19d96220b75fe68a103/README.md#measured-numbers) · [Scripts and raw data](https://github.com/panpak/panpak/tree/037f4b1020f0b2fa3847f19d96220b75fe68a103/docs/bench-data/updates-2026-12-02)
