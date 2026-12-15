<p align="center">
  <img src="assets/logo.webp" alt="DuarchOS logo" width="600">
</p>

# DuarchOS

**A fast, lightweight and reliable Linux distribution that keeps you in control of your system. It installs alongside Windows 11 from a single USB drive.**

> ⚠️ **Status: concept phase.** There is nothing to download or install yet. This repository holds the project's vision, design and, later, its source.

---

## What is DuarchOS?

DuarchOS combines the simplicity and flexibility of **Arch Linux** with the performance optimizations of **CachyOS**. It puts particular emphasis on:

- 🟩 **NVIDIA hardware**: working drivers out of the box, no manual setup
- 🎮 **Gaming**: Steam, Proton and low-latency defaults
- 💻 **Software development**: a clean base to build your own toolchain on
- 🛠️ **Unreal Engine**: a system tuned to build and run UE5 on Linux

The system stays **deliberately minimal**. It has no unnecessary preinstalled applications and no background processes you didn't ask for. You build your environment the way you want it.

## Defining feature: one USB, two operating systems

DuarchOS will include a **unified installer** that can install **both Windows 11 and Linux from a single USB drive**.

Many people prefer Linux for development and everyday computing but still need Windows for certain applications and games. Setting up a dual-boot machine is often fiddly: two installers, two USB sticks, fights over the bootloader and partition guesswork. DuarchOS aims to turn that into a single guided process.

> DuarchOS does **not** distribute Windows. You supply your own Windows 11 ISO, available free from Microsoft, and your own license. The installer only prepares the media and coordinates the installation.

## Philosophy

- **Remove complexity, not functionality.** Simple doesn't have to mean limited.
- **Performance by default.** Optimized kernels and packages make efficient use of modern hardware.
- **Minimal by design.** You start lean and add only what you need.
- **Freedom of choice.** You don't have to choose between Linux and Windows. Use both.
- **Compatibility matters.** The system should work on real-world hardware, especially NVIDIA.

## Planned foundations

| Area | Direction |
|---|---|
| Base | Arch Linux |
| Optimizations | CachyOS repositories and kernel (x86-64-v3/v4 optimized packages) |
| Live media | [archiso](https://gitlab.archlinux.org/archlinux/archiso) |
| Boot | UEFI only (required by Windows 11 anyway) |
| Graphics | NVIDIA open kernel modules with automatic hardware detection |
| Installer | Unified Windows 11 + DuarchOS installer on one USB |

These choices are not final. They will be documented and revisited as the project develops.

## Roadmap (high level)

1. **Concept**: vision, architecture and key technical decisions *(we are here)*
2. **Live ISO**: bootable minimal DuarchOS image built with archiso
3. **Linux installer**: guided, minimal installation with NVIDIA, gaming and dev profiles
4. **Unified USB**: one drive that boots both the DuarchOS installer and Windows 11 Setup
5. **Coordinated dual-boot install**: partitioning, a shared EFI partition and a bootloader that keeps both systems bootable
6. **Public alpha**

## How it is built

DuarchOS will be developed with **open-source technologies**, **human supervision** and **coordinated AI coding agents**. Agents write and test code. Humans set direction, review every change and own the final decisions.

## Contributing

The project is still taking shape. Ideas, feedback and discussion are welcome through [Issues](https://github.com/simon-gros/DuarchOS/issues).

## License

A license has not been chosen yet.

---

*DuarchOS is an independent project. It is not affiliated with Arch Linux, CachyOS, NVIDIA, Epic Games or Microsoft. All trademarks belong to their respective owners.*
