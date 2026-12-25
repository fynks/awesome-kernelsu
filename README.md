<div align="center">

<img src="./media/kernelsu-logo.svg" alt="KernelSU Logo" width="128"/>

# Awesome KernelSU

**A curated list of KernelSU resources: official documentation, variants, metamodules, tools, and device kernels.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/fynks/awesome-kernelsu?style=flat-square&logo=github)](https://github.com/fynks/awesome-kernelsu)
[![License](https://img.shields.io/github/license/fynks/awesome-kernelsu?style=flat-square)](LICENSE)

</div>

## Contents

- [What is KernelSU?](#what-is-kernelsu)
- [Getting Started](#getting-started)
- [Installation Modes](#installation-modes)
- [Metamodules](#metamodules)
- [KernelSU Variants](#kernelsu-variants)
- [Modules & Tools](#modules--tools)
- [Device Kernels](#device-kernels)
- [Building from Source](#building-from-source)
- [Documentation](#documentation)
- [Community](#community)
- [Troubleshooting](#troubleshooting)
- [FAQs](#faqs)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## What is KernelSU?

**KernelSU** is a kernel-based root solution for Android. The `su` binary, the root allowlist, and the permission checks live in the Linux kernel, so nothing in the system partition has to be modified to grant root.

### Key Features

- **Root access control**: root is granted per UID/package. Apps without a grant never see `su`.
- **Kernel-level isolation**: the manager talks to the kernel over a small IOCTL interface, so a userspace app cannot rewrite the rules it is judged by.
- **Metamodule system**: module mounting is delegated to a pluggable metamodule instead of living in the core.
- **App Profile**: per-app UID, GID, supplementary groups, Linux capabilities, SELinux domain, and mount namespace.
- **Module configuration store**: modules read and write persistent or per-boot key-value settings through `ksud module config`.
- **Late-load mode**: the kernel module can be loaded after boot instead of at init, for use cases that need the stock boot path.
- **Native module blacklist**: other kernel modules can be blocked at boot from the Manager.
- **ADB root**: an `adb root` shell, optionally limited to live adb sessions via `shell_su_adb_only`.
- **SELinux hide**: optional kernel-side hiding of the SELinux mode and attribute state.
- **Magica jailbreak mode**: root escalation on a boot that comes up with permissive SELinux.
- **x86_64 support**: LKM builds for x86_64 cover emulators, WSA, Waydroid, and ChromeOS containers.

> [!NOTE]
> Official KernelSU targets Android **GKI 2.0** devices (kernel 5.10+). Compatibility ultimately depends on the device's **KMI**, not just the kernel version. See the [installation guide](https://kernelsu.org/guide/installation.html).

<br>

> **Read next:** [KernelSU rooting guide](https://awesome-android-root.xyz/rooting-guides/kernelsu-guide) · [Official documentation](https://kernelsu.org/) · [Official module registry](https://modules.kernelsu.org)

## Getting Started

### Prerequisites

- **Unlocked bootloader**: required for every installation method.
- **Stock boot image backup**: your only way out of a bootloop.
- **ADB and fastboot** on your computer.
- **A compatible device**: check with the Manager before anything else.

> [!TIP]
> Bootloader unlocking is device-specific and often gated. [Awesome Android Root](https://awesome-android-root.xyz/rooting-guides/how-to-unlock-bootloader) walks through the process.

### Steps

1. **Check compatibility.** Install the [KernelSU Manager](https://github.com/tiann/KernelSU/releases/latest) and open it:
   - `Not installed` → the device is officially supported.
   - `Unsupported` → you need to build the kernel yourself. See [Device Kernels](#device-kernels) and the [non-GKI integration guide](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html).
2. **Choose an installation mode**: [LKM](#lkm-loadable-kernel-module) or [GKI](#gki-generic-kernel-image).
3. **Install KernelSU** following the [installation guide](https://kernelsu.org/guide/installation.html).
4. **Install a metamodule** if you use modules that ship a `system/` directory. See [Metamodules](#metamodules).
5. **Verify** that the Manager reports an installed kernel with a matching version.

## Installation Modes

Official recommendation: **LKM for phones, GKI for emulators, WSA, and Waydroid.**

### LKM (Loadable Kernel Module)

Loads KernelSU as a kernel module instead of replacing the kernel.

- Keeps the stock kernel and vendor tuning.
- Upgrades in the Manager, including "install to inactive slot" after an OTA.
- Patches the ramdisk, not the boot image, so AVB is not tripped.
- Can be removed temporarily and re-enabled on the next reboot.
- On Android 13+ the patched partition is **`init_boot`**, not `boot`.

### GKI (Generic Kernel Image)

Replaces the device kernel with a generic image.

- Works on any device with a matching KMI, with or without official firmware.
- The only route on Knox-locked Samsung devices, where LKM cannot run.

> [!NOTE]
> Since the 3.0 line, official KernelSU no longer publishes GKI images. The build guide is archival and [Ylarod/ddk](https://github.com/Ylarod/ddk) is the recommended way to produce an LKM. Forks (KernelSU-Next, SukiSU Nova, BakaSU) and community builders still ship GKI images.

<details>
<summary>Quick comparison</summary>

| GKI mode | LKM mode |
| --- | --- |
| Universal GKI compatibility | Preserves the original kernel and tuning |
| Works on Knox-locked devices | In-app updates, OTA-friendly |
| Independent of firmware updates | No AVB or dm-verity issues |
| Better on heavily modified devices | Can be disabled without a reboot |
| Loses manufacturer kernel tuning | Needs matching official firmware |
| Requires manual fastboot flashing | May not work on modified firmware |
| Must be reflashed after major updates | |

</details><br>

> [!TIP]
> Full instructions, KMI matching, and security-patch-level rules: [official installation guide](https://kernelsu.org/guide/installation.html).

## Metamodules

A **metamodule** provides the module *mounting* infrastructure. Since the 3.0 line, official KernelSU does not mount modules itself: it runs the active metamodule's `metamount.sh` and leaves the rest to the metamodule.

> [!IMPORTANT]
> A metamodule is required only for modules that ship a `system/` directory. Script-only, `sepolicy.rule`, and `system.prop` modules work without one. Only one metamodule can be active at a time.

Official KernelSU, KernelSU-Next, SukiSU Nova (formerly SukiSU Ultra), BakaSU, YukiSU, and FinaSU all run the same `metainstall.sh` / `metamount.sh` / `metauninstall.sh` scripts, so a metamodule ZIP works across them. What differs is what each fork adds: SukiSU Nova and FinaSU bundle a mount engine of their own, while KernelSU-Next stays metamodule-first and adds SUSFS loading and preinit around it. KazeSU accepts a metamodule as one provider inside its built-in KazeMount engine.

<img src="./media/metamodule-flow.svg" alt="A module's system directory is read by the metamodule at boot, which routes it to OverlayFS, Magic Mount, or VFS injection, then applies it to the live filesystem" width="760">

*How a module's `system/` directory reaches the live filesystem.*

### Available metamodules

| Metamodule | Mounting | Requirements | Notes |
|---|---|---|---|
| [**meta-hybrid_mount**](https://github.com/Hybrid-Mount/meta-hybrid_mount) | OverlayFS + Magic Mount | OverlayFS-capable kernel; an ext4 staging partition is used | Listed in the [official registry](https://modules.kernelsu.org/). Picks the engine per module and per path, with automatic fallback. |
| [**Kagami Mount Lab**](https://github.com/tr1ckyv2/Kagami-mount-lab) | Kasumi VFS + OverlayFS + Magic Mount | ARM64 GKI; Kasumi VFS needs a compatible kernel or LKM, with OverlayFS and Magic Mount as fallbacks | Kagami fork built on the Kasumi VFS engine, with built-in hosts blocking, configuration checkpoints and rollback, diagnostics, and a WebUI. Young project; read its docs and release notes before replacing a working setup. |
| [**meta-magic_mount-rs**](https://github.com/Tools-cx-app/meta-magic_mount-rs) | Magic Mount | None beyond a supported KernelSU build | Rust rewrite of the Magic Mount metamodule, based on MKSU. |
| [**NoMount**](https://github.com/maxsteeel/nomount) | VFS injection | Kernel must allow inode-operation interception; the bundled LKM covers most GKI kernels without a custom kernel | Mountless: paths are redirected in the VFS instead of mounted, so nothing reaches the mount table. Works with KernelSU and APatch, ships a WebUI and an `nm` CLI. |
| [**NoMount Suite**](https://github.com/Bouteillepleine/NoMount-Suite) | VFS injection | Engine built into the kernel (`CONFIG_NOMOUNT=y`), or the bundled LKM on stock GKI android12-5.10 to android17-6.18 | Mountless rewrite of NoMount: nothing reaches the mount table. Works with KernelSU forks and Magisk, with a WebUI, built-in detection checks and a bootloop guard. |
| [**Meta-Overlayfsx**](https://github.com/RipperHybrid/Meta-Overlayfsx) | OverlayFS | OverlayFS-capable kernel; slow storage adds I/O overhead | Continuation of the original `meta-overlayfs` with a WebUI and a live mount inspector. |
| [**MyOverlayFs**](https://github.com/MySU-org/meta-overlayfs) | OverlayFS | OverlayFS-capable kernel; writes to an ext4 image, with a repair pass on boot | Another continuation of the original `meta-overlayfs`. |

The original `mountify` and `meta-magic_mount` repositories were deleted upstream, so neither is listed here. `meta-magic_mount-rs` above is the maintained Magic Mount metamodule.

> [!WARNING]
> `NoMount` and `meta-hybrid_mount` both hijack inode operations and register different key types, so they cannot coexist on one kernel: `hybrid_mount` refuses to install into a tree that already integrates NoMount. Pick one.

> [!TIP]
> Which engine? NoMount avoids OverlayFS I/O overhead entirely; Magic Mount matches modules ported from Magisk; `meta-hybrid_mount` picks per module and falls back on its own.

### Installing a metamodule

1. Download the metamodule ZIP from its GitHub releases.
2. Open the Manager → **Modules**.
3. Tap the plus button and pick the ZIP.
4. Reboot.

The active metamodule is marked in the module list.

> [!TIP]
> The full list of metamodules and modules: [modules.kernelsu.org](https://modules.kernelsu.org/). Details on switching: [metamodule guide](https://kernelsu.org/guide/metamodule.html).

## KernelSU Variants

> [!WARNING]
> Everything below official KernelSU is a community fork. Features do not carry over between them, and a fork can add detection vectors or stop being maintained.

### Picking a variant

Start from your situation:

| Situation | Pick |
|---|---|
| Stock-ish GKI phone, firmware updates matter | Official KernelSU, LKM mode |
| Kernel outside 5.10–6.18, or you want SUSFS without rebuilding | KernelSU-Next |
| You need KPM modules, a selectable mount engine, or a kernel below 4.14 | SukiSU Nova or KazeSU |
| You want the official Manager on a non-upstream kernel, or manual hooks down to 3.4 | BakaSU |
| You want Zygisk bundled with the Manager | SukiSU Nova, KazeSU, YukiSU, or FinaSU |
| You maintain kernels down to 3.x and need arm32 too | RKSU or RexxSU |
| Samsung phone where RKP or DEFEX blocks the stock LKM | Samsung KernelSU (diabl0w) |
| Knox-locked Samsung, or an emulator image | GKI mode, from a fork or a community builder |

Then compare the details:

| Variant | Kernel support | Mounting | KPM | Multi-manager | Manager highlights | Best for |
|---|---|---|---|---|---|---|
| **Official KernelSU** | GKI 2.0 (5.10+), LKM to Android 17 / 6.18 | Metamodule | No | No | App profiles, module config, `adb root`, Magica, SELinux hide, preinit runner | Stability and OTA survival |
| **KernelSU-Next** | Non-GKI 4.4–5.4, GKI 5.10+, LKM to 6.18 | Metamodule | No | No | Module/allowlist backup, prebuilt SUSFS LKM, module preinit, risk checks | Wide kernel range without compiling |
| **SukiSU Nova** | Non-GKI 4.14+ (3.x with backports), GKI 5.10+ | Built-in | Yes | Yes, dynamic managers | SUSFS controls, NyaZygisk, theme store, kernel extension center | KPM and legacy devices |
| **KazeSU** | GKI 5.10+, 4.14+ self-built (3.4+ with backports) | Built-in KazeMount, selectable providers incl. metamodule | Yes | Compat mode on other kernels | KazeZygisk, KPM, SUSFS controls, KazeGuard audit, KazeTune, theme store | KPM with mount engine choice in one Manager |
| **BakaSU** | GKI 2.0, 3.4+ manual | Metamodule | No | Yes | Minimal hooks, built-in SUSFS management | Old kernels and a second Manager |
| **YukiSU** | ARM64 GKI 2.0 only, LKM only | Metamodule, with built-in Kagami and external backends | No | Yes, dynamic managers | Built-in YukiZygisk, C++ userspace, SuperKey, Kasumi rules, UTS spoofing, Lua plugins | A self-contained Zygisk |
| **FinaSU** | GKI 5.10+, 4.14+ manual | Built-in Folk-Mount, plus NoMount | No | No | FolkZygisk, Sui (Shizuku API), theme store | Customization |
| **KOWSU** | GKI 2.0, 4.14+ manual | Metamodule | No | Yes | Material theming, many translations | Upstream look with a different theme |
| **RKSU** | 4.4–6.18; 3.x only through community backports | Magic Mount | No | Yes | Spoofed Manager builds, arm32 target | Legacy non-GKI kernels |
| **RexxSU** | 3.0–5.4+ upstream-compliant driver | Metamodule | No | No | arm64 and arm32, per-topic staging branches, upstream rebases | Maintaining an old kernel tree |
| **MKSU** (`5ec1cff`) | Follows the branch you build | Magic Mount | No | No | Where the Magic Mount API and the no-mount / no-tmpfs options came from | Reference for mount-avoidance work |
| **SakiSU** | GKI 2.0 LKM, vendor_boot cleanup | Metamodule | No | Yes, dynamic manager | Runtime vermagic adaptation, vendor_boot module removal | vivo/iQOO devices |
| **Samsung KernelSU (diabl0w)** | GKI 5.10–6.18 per KMI, LKM | Metamodule | No | No | Samsung DEFEX, RKP, and KDP handling in the kernel compat layer | Samsung kernels where the stock LKM is blocked |
| **XECKernel Ultra** | GKI 5.10–6.18 per KMI | KernelPatch route below 5.10 | No | No | Built-in TEE engine, health score, module backup | An all-in-one manager |
| **Wild KSU** | Archived | N/A | N/A | N/A | N/A | Historic reference only |

> [!NOTE]
> SUSFS is a separate kernel-side project ([susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu)), not part of KernelSU. "Built-in management" means the Manager can drive SUSFS on a SUSFS-capable kernel; the patches or the LKM loader are still required.

> [!NOTE]
> KPM came to KernelSU through SukiSU (now Nova). [KPatch-Next](https://github.com/KernelSU-Next/KPatch-Next) ports it to Magisk and KernelSU, so a KPM module can be used on a plain KernelSU build.

### Official KernelSU

[![GitHub](https://img.shields.io/badge/GitHub-tiann%2FKernelSU-blue?logo=github&style=flat-square)](https://github.com/tiann/KernelSU)
[![Release](https://img.shields.io/github/v/release/tiann/KernelSU?style=flat-square)](https://github.com/tiann/KernelSU/releases)
[![Stars](https://img.shields.io/github/stars/tiann/KernelSU?style=flat-square)](https://github.com/tiann/KernelSU)
[![Docs](https://img.shields.io/badge/Docs-kernelsu.org-green?style=flat-square)](https://kernelsu.org/)
[![Telegram](https://img.shields.io/badge/Telegram-KernelSU-blue?style=flat-square&logo=telegram)](https://t.me/KernelSU)

> The original implementation, and the reference for everything else.

<details open>
<summary><b>View details</b></summary>

- **Target:** GKI 2.0 (kernel 5.10+), including WSA, ChromeOS, and container-based Android.
- **Architectures:** `arm64-v8a` and `x86_64` LMKs; `riscv64` `ksud`/`ksuinit` artifacts, with riscv64 hook support under LKM.
- **Kernel coverage in releases:** Android 12 / 5.10 through Android 17 / 6.18.
- **Mounting:** metamodule-based.
- **Boot:** a small preinit runner executes module `preinit.conf` files from `/metadata` before SELinux policy loads, with a size cap and a bootloop guard. `ksuinit` also tolerates a vermagic mismatch.
- **Manager:** Material 3 and MIUI-style themes, app profiles, module config, `adb root`, Magica jailbreak mode, optional SELinux hiding, native module blacklist, late-load mode, `boot-patch-v2`, and a kernel-side `sulog` view.
- **Not supported:** non-GKI kernels were dropped after the 1.0 line; the [integration guide](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html) is archival.

**Resources:** [Manager APK](https://github.com/tiann/KernelSU/releases/latest) · [Documentation](https://kernelsu.org/) · [Module registry](https://modules.kernelsu.org/) · [Telegram channel](https://t.me/KernelSU) · [Issue tracker](https://github.com/tiann/KernelSU/issues)

</details>

### KernelSU-Next

[![GitHub](https://img.shields.io/badge/GitHub-KernelSU--Next-blue?logo=github&style=flat-square)](https://github.com/KernelSU-Next/KernelSU-Next)
[![Release](https://img.shields.io/github/v/release/KernelSU-Next/KernelSU-Next?style=flat-square)](https://github.com/KernelSU-Next/KernelSU-Next/releases)
[![Stars](https://img.shields.io/github/stars/KernelSU-Next/KernelSU-Next?style=flat-square)](https://github.com/KernelSU-Next/KernelSU-Next)
[![Docs](https://img.shields.io/badge/Docs-kernelsu--next.github.io-green?style=flat-square)](https://kernelsu-next.github.io/webpage/)
[![Telegram](https://img.shields.io/badge/Telegram-KernelSU--Next-blue?style=flat-square&logo=telegram)](https://t.me/ksunext)

> Wide kernel coverage, module backup, and prebuilt SUSFS loaders.

<details>
<summary><b>View details</b></summary>

- **Kernel support:** 4.4 in LTS mode, 4.19–5.4 with the driver built in, and GKI 5.10 upward; released LKM artifacts cover Android 12 / 5.10 through Android 17 / 6.18.
- **Mounting:** metamodule-based, like upstream; this fork adds prebuilt SUSFS `.ko` files and a module preinit runner at boot.
- **SUSFS:** ships `susfs_guard_lkm.ko` per KMI, with KPROBES hiding controls in the Manager.
- **Manager:** module backup and restore, SU allowlist backup, bulk install, auto-updates, hide-hosts via app-profile unmount, spoofed-package Manager builds, native kernel-module blocking, `shell_su_adb_only`.
- **Architectures:** `arm64-v8a` and `x86_64`.
- **Preinit:** an opt-in runner executes a module's `preinit.conf` from `/metadata` before SELinux policy loads, with a bootloop guard that gives up after repeated failures.
- **Device list:** [unofficially supported devices](https://kernelsu-next.github.io/webpage/pages/devices.html).

**Resources:** [Manager APK](https://github.com/KernelSU-Next/KernelSU-Next/releases) · [Website](https://kernelsu-next.github.io/webpage/) · [Telegram group](https://t.me/ksunext) · [CI channel](https://t.me/ksunext_ci) · [Issue tracker](https://github.com/KernelSU-Next/KernelSU-Next/issues)

</details>

### SukiSU Nova

[![GitHub](https://img.shields.io/badge/GitHub-SukiSU--Nova-blue?logo=github&style=flat-square)](https://github.com/SukiSU-Nova/SukiSU-Nova)
[![Release](https://img.shields.io/github/v/release/SukiSU-Nova/SukiSU-Nova?style=flat-square)](https://github.com/SukiSU-Nova/SukiSU-Nova/releases)
[![Stars](https://img.shields.io/github/stars/SukiSU-Nova/SukiSU-Nova?style=flat-square)](https://github.com/SukiSU-Nova/SukiSU-Nova)
[![Docs](https://img.shields.io/badge/Docs-sukisu.org-green?style=flat-square)](https://sukisu.org/)
[![Telegram](https://img.shields.io/badge/Telegram-SukiKSU-blue?style=flat-square&logo=telegram)](https://t.me/Sukiksu)

> Renamed from **SukiSU Ultra** by the same maintainers. Ships KPM, a bundled mount engine, and the deepest legacy device coverage.

<details>
<summary><b>View details</b></summary>

- **Kernel support:** non-GKI 4.14 and up (3.4–3.18 with extra backports), plus GKI 5.10 upward, through LKM, GKI, or built-in integration.
- **Mounting:** its own mount engine; the metamodule hooks are still present, so a metamodule can be installed for what the built-in engine does not cover.
- **KPM:** KernelPatch-derived kernel modules with inline and syscall-table hooks, gated on `CONFIG_KPM=y`.
- **Manager:** SUSFS controls in a dedicated kernel extension centre, NyaZygisk built in, a theme store, Magica jailbreak mode, WebUI support, Miuix and Material 3 themes, and decentralised manager authorisation instead of a fixed package name.
- **Architectures:** `arm64-v8a`, `armeabi-v7a` (bare), `x86_64`, `riscv64`.

> [!NOTE]
> Pre-rename releases are no longer on GitHub, so a build older than the rename has to come from the project's own channels. The old `SukiSU-Ultra` URLs redirect to the new repository.

**Resources:** [Manager APK](https://github.com/SukiSU-Nova/SukiSU-Nova/releases) · [Website](https://sukisu.org/) · [Installation guide](https://sukisu.org/guide/installation) · [KPM patch source](https://github.com/SukiSU-Nova/SukiSU_KernelPatch_patch) · [Telegram](https://t.me/Sukiksu)

</details>

### KazeSU

[![GitHub](https://img.shields.io/badge/GitHub-KazeSU-blue?logo=github&style=flat-square)](https://github.com/KazeSU/KazeSU)
[![Release](https://img.shields.io/github/v/release/KazeSU/KazeSU?style=flat-square)](https://github.com/KazeSU/KazeSU/releases)
[![Stars](https://img.shields.io/github/stars/KazeSU/KazeSU?style=flat-square)](https://github.com/KazeSU/KazeSU)
[![Docs](https://img.shields.io/badge/Docs-kazesu.github.io-green?style=flat-square)](https://kazesu.github.io/)
[![Telegram](https://img.shields.io/badge/Telegram-KazeKSU-blue?style=flat-square&logo=telegram)](https://t.me/KazeKSU)

> A SukiSU Nova downstream with KPM, a built-in Zygisk, and a selectable mount engine in one Manager.

<details>
<summary><b>View details</b></summary>

- **Lineage:** built on SukiSU Nova, so it follows the KernelSU to SukiSU-Ultra line and then evolves independently. Compatibility is based on its own testing, not the official KernelSU support scope.
- **Kernel support:** GKI 2.0 (5.10+) out of the box in LKM mode; manual-hook builds for non-GKI 5.10+; 4.14 and up needs a self-built kernel, with 3.4 to 3.18 covered through backports.
- **KPM:** supported with `CONFIG_KPM=y`, on the KernelPatch foundation.
- **Mounting:** KazeMount is the single mount engine, with the provider chosen in the Manager: overlay, bind, kagami, a metamodule (such as Hybrid Mount), ZeroMount, NoMount, or off. Changes apply at the next boot, or immediately with Run Now.
- **Zygisk and hiding:** KazeZygisk is built in and SUSFS management is included. The kernel extension centre covers CPU and vvar spoofing, AVC log spoofing, version spoofing, and mount view hiding, and a stealth mode toggle quiets the Manager footprint.
- **Manager:** theme store, dual Miuix and Material 3 Expressive interfaces, KazeGuard pre-install audit for module ZIPs (known malware signatures and destructive commands; extreme findings block the install, audit failures fail open), bootloop protection that disables modules after repeated incomplete boots, KazeTune kernel tuning, and hot install.
- **Compat mode:** the Manager can run on a third-party KernelSU or SukiSU kernel when granted root there. Kernel-side features need a KazeSU kernel.
- **Architectures:** `arm64-v8a`, `armeabi-v7a`, `x86_64`, `riscv64`.
- **Signing:** only the `-release.apk` from the releases page authenticates. Debug, PR, and CI builds use a different certificate and are rejected as unofficial by the kernel.

**Resources:** [Manager APK](https://github.com/KazeSU/KazeSU/releases) · [Website](https://kazesu.github.io/) · [Documentation](https://kazesu.github.io/guide/install.html) · [Old kernel guide](https://github.com/KazeSU/KazeSU/blob/main/docs/old-kernels.md) · [Telegram](https://t.me/KazeKSU)

</details>

### BakaSU

[![GitHub](https://img.shields.io/badge/GitHub-Baka--SU%2FBakaSU-blue?logo=github&style=flat-square)](https://github.com/Baka-SU/BakaSU)
[![Release](https://img.shields.io/github/v/release/Baka-SU/BakaSU?style=flat-square)](https://github.com/Baka-SU/BakaSU/releases)
[![Stars](https://img.shields.io/github/stars/Baka-SU/BakaSU?style=flat-square)](https://github.com/Baka-SU/BakaSU)
[![Docs](https://img.shields.io/badge/Docs-bakasu.org-green?style=flat-square)](https://bakasu.org/)
[![Telegram](https://img.shields.io/badge/Telegram-BakaSU-blue?style=flat-square&logo=telegram)](https://t.me/BAKASU_grp)

> Formerly **ReSukiSU**. A downstream of KernelSU through the SukiSU branch, with minimal hooks and multi-manager support.

<details>
<summary><b>View details</b></summary>

- **Mounting:** metamodule-based.
- **Multi-manager:** the official KernelSU Manager and the KOWSU Manager both work with a BakaSU kernel.
- **Hook modes:** tracepoint syscall redirect (GKI 2.0), manual hook (Linux 3.4 to 6.18), and SUSFS inline hook.
- **Kernel support:** GKI 2.0 (5.10+); older kernels down to 3.4 with a manual build.
- **SUSFS:** built-in management, with the SUSFS backport limited to kernel 4.3+.
- **Architectures:** `arm64-v8a`, `armeabi-v7a`, `x86_64`.

**Resources:** [Manager APK](https://github.com/Baka-SU/BakaSU/releases) · [Website](https://bakasu.org/) · [Telegram group](https://t.me/BAKASU_grp) · [Telegram channel](https://t.me/BakaSU_Grp)

</details>

### YukiSU

[![GitHub](https://img.shields.io/badge/GitHub-Rouyashiki%2FYukiSU-blue?logo=github&style=flat-square)](https://github.com/Rouyashiki/YukiSU)
[![Release](https://img.shields.io/github/v/release/Rouyashiki/YukiSU?style=flat-square)](https://github.com/Rouyashiki/YukiSU/releases)
[![Stars](https://img.shields.io/github/stars/Rouyashiki/YukiSU?style=flat-square)](https://github.com/Rouyashiki/YukiSU)
[![Docs](https://img.shields.io/badge/Docs-yukisu.rouyashiki.org-green?style=flat-square)](https://yukisu.rouyashiki.org/)
[![Telegram](https://img.shields.io/badge/Telegram-YukiSU-blue?style=flat-square&logo=telegram)](https://t.me/YukiSU)

> A KernelSU fork with a rewritten C++ userspace, its own kernel-level Zygisk, and dynamic manager support.

<details>
<summary><b>View details</b></summary>

- **Scope:** ARM64 GKI 2.0 in LKM mode only. The project deliberately dropped built-in `CONFIG_KSU=y` kernels and keeps the target narrow. The Manager needs Android 12+.
- **Userspace:** `ksud`, `ksuinit`, and `su` are rewritten in C++ rather than wrapping upstream binaries, so behaviour can differ from other forks.
- **Zygisk:** [YukiZygisk](https://github.com/Rouyashiki/YukiZygisk) is built in and managed from the Manager, and it also ships as a standalone module for other kernels.
- **Hiding:** Kasumi hide rules with a documented userspace API, configurable `su` paths, and `uname` spoofing done by editing `uts_ns` rather than rebuilding the kernel.
- **Extras:** Lua plugins with their own configuration and repositories, module preinit and hot-install support, `init.rc` injection, and an ImgPatch ramdisk editor.
- **Authentication:** the Manager authenticates by signature, with an APatch-style SuperKey for private deployments; trusted managers can be added beyond the built-in package name.
- **Mounting:** metamodule-based, with Kagami mounting built in and external metamodule backends selectable.

**Resources:** [Manager APK](https://github.com/Rouyashiki/YukiSU/releases) · [Website](https://yukisu.rouyashiki.org/) · [Telegram](https://t.me/YukiSU)

</details>

### FinaSU

[![GitHub](https://img.shields.io/badge/GitHub-LyraVoid%2FFinaSU-blue?logo=github&style=flat-square)](https://github.com/LyraVoid/FinaSU)
[![Release](https://img.shields.io/github/v/release/LyraVoid/FinaSU?style=flat-square)](https://github.com/LyraVoid/FinaSU/releases)
[![Stars](https://img.shields.io/github/stars/LyraVoid/FinaSU?style=flat-square)](https://github.com/LyraVoid/FinaSU)
[![Telegram](https://img.shields.io/badge/Telegram-FinaSU-blue?style=flat-square&logo=telegram)](https://t.me/FinaSU)

> A KernelSU fork with a built-in Zygisk engine, a Shizuku backend, mountless module loading, and a theme store.

<details>
<summary><b>View details</b></summary>

- **Zygisk:** the built-in FolkZygisk engine, with Manager controls; it steps aside automatically when an external Zygisk provider is installed.
- **Sui:** the built-in Shizuku API backend, so apps that talk to Shizuku reach a managed service instead of a separate installation.
- **Mounting:** Folk-Mount runs in auto, built-in, or metamodule mode, and a NoMount VFS backend is embedded per KMI. `/proc/mounts` stays clean without a separate metamodule or the `nm` binary.
- **Hiding:** mount hiding, SELinux hiding, AVC log spoofing, unmount policy, and SUSFS support gated on kernel capability and reported through the kernel ABI.
- **Manager:** `.fpt` themes with a theme store, multi-page wallpapers, module repository browsing, in-app language picker.
- **Kernel support:** GKI 5.10+; 4.14+ with a manual build. Installation by LKM, patched boot image, or AnyKernel3.
- **Architectures:** `arm64-v8a` first, with `x86_64` and `riscv64` hooks present.

**Resources:** [Manager APK](https://github.com/LyraVoid/FinaSU/releases) · [Telegram](https://t.me/FinaSU)

</details>

### KOWSU

[![GitHub](https://img.shields.io/badge/GitHub-KOWX712%2FKernelSU-blue?logo=github&style=flat-square)](https://github.com/KOWX712/KernelSU)
[![Last commit](https://img.shields.io/github/last-commit/KOWX712/KernelSU?style=flat-square)](https://github.com/KOWX712/KernelSU)
[![Stars](https://img.shields.io/github/stars/KOWX712/KernelSU?style=flat-square)](https://github.com/KOWX712/KernelSU)
[![Telegram](https://img.shields.io/badge/Telegram-KOWSU-blue?style=flat-square&logo=telegram)](https://t.me/kowsu_build)

> A personal upstream fork focused on Material theming and translation coverage.

No tagged releases. The Manager APK comes from the project's build channel. Kernel support follows upstream: GKI 2.0, with 4.14+ through manual integration. The channel also runs a [discussion group](https://t.me/kowchannelchat).

### RKSU

[![GitHub](https://img.shields.io/badge/GitHub-rksuorg%2FKernelSU-blue?logo=github&style=flat-square)](https://github.com/rksuorg/KernelSU)
[![Release](https://img.shields.io/github/v/release/rksuorg/KernelSU?style=flat-square)](https://github.com/rksuorg/KernelSU/releases)
[![Stars](https://img.shields.io/github/stars/rksuorg/KernelSU?style=flat-square)](https://github.com/rksuorg/KernelSU)

> An upstream fork that keeps non-GKI and GKI 1.0 support alive, with arm32 targets and its own kernel patch set.

<details>
<summary><b>View details</b></summary>

- **Kernel support:** 4.4 to 6.18. Kernels below 4.4 need the extra backports that downstream forks such as SakiSU carry, not the main tree.
- **Mounting:** Magic Mount, following the `5ec1cff` API.
- **Hook:** scope-minimised hook with a manual-hook path for old kernels.
- **Manager:** spoofed-package builds alongside the normal APK, and compatibility with several other managers' kernels.
- **Architectures:** `arm64-v8a`, `armeabi-v7a`, `x86_64`.
- **Pace:** releases carry `-legacy` tags and the trunk freezes periodically for rebases onto upstream. Watch the releases page and Telegram feed; the manager build number in the release name is the signal, not the commit date.
- **Extra:** a companion [kernel_patches](https://github.com/rksuorg/kernel_patches) repository with the recommended patches.

**Resources:** [Manager APK](https://github.com/rksuorg/KernelSU/releases) · [Update channel](https://t.me/rsukrnlsu)

</details>

### RexxSU (xxKSU continuation)

[![GitHub](https://img.shields.io/badge/GitHub-RexxSU%2FKernelSU-blue?logo=github&style=flat-square)](https://github.com/RexxSU/KernelSU)
[![Release](https://img.shields.io/github/v/release/RexxSU/KernelSU?style=flat-square)](https://github.com/RexxSU/KernelSU/releases)
[![Stars](https://img.shields.io/github/stars/RexxSU/KernelSU?style=flat-square)](https://github.com/RexxSU/KernelSU)

> The upstream-compliant old-kernel driver role that xxKSU filled, carried forward after the original repository was deleted.

<details>
<summary><b>View details</b></summary>

- **Status:** the original xxKSU repository (`backslashxx/KernelSU`) was deleted upstream, so its old links are dead. RexxSU continues the same driver line: rebased on upstream KernelSU releases, developed on per-topic `staging-*` branches, with only proven work merged.
- **Kernel support:** an upstream-compliant driver for Linux 3.0 to 5.4+, which is why so many non-GKI kernel trees pull from this line.
- **Architectures:** `arm64-v8a` and `armeabi-v7a`, including armv7 `ksud` builds in releases.
- **Releases:** rebased on upstream, with per-KMI LKM builds alongside the Manager. The release badge above tracks the current build.
- **Contribution upstream:** the xxKSU line upstreamed several kernel fixes to official KernelSU: syscall wiring, `throne_tracker` deadlocks, and the batched symbol resolver.
- **Backup:** [Najip/xxKSU](https://github.com/Najip/xxKSU) keeps an unmodified backup of the deleted xxKSU tree for reference. Treat it as an archive, not the maintained line.

**Resources:** [Manager APK](https://github.com/RexxSU/KernelSU/releases) · [Issue tracker](https://github.com/RexxSU/KernelSU/issues) · [xxKSU backup (Najip/xxKSU)](https://github.com/Najip/xxKSU)

</details>

### MKSU

[![GitHub](https://img.shields.io/badge/GitHub-5ec1cff%2FKernelSU-blue?logo=github&style=flat-square)](https://github.com/5ec1cff/KernelSU)
[![Release](https://img.shields.io/github/v/release/5ec1cff/KernelSU?style=flat-square)](https://github.com/5ec1cff/KernelSU/releases)
[![Stars](https://img.shields.io/github/stars/5ec1cff/KernelSU?style=flat-square)](https://github.com/5ec1cff/KernelSU)

> The personal branch of a KernelSU maintainer, and the origin of the Magic Mount API that most forks build on.

<details>
<summary><b>View details</b></summary>

- **Significance:** the `mksu`, `magica`, `lkm`, `nomount`, `notmpfs`, and `syscallhook` branches are where Magic Mount and the mount-avoidance options were worked out before landing elsewhere.
- **Mounting:** Magic Mount, with options to skip tmpfs and skip mounts entirely for apps that inspect the mount table.
- **Release identity:** the build number is a placeholder, not a version you can compare against other forks. Treat it as a research build: read the commits and the branch you are building, not the tag.
- **Pace:** development pauses and resumes; the repository is a working branch, not a product line.

**Resources:** [Releases](https://github.com/5ec1cff/KernelSU/releases) · [Commit history](https://github.com/5ec1cff/KernelSU/commits/main)

</details>

### SakiSU

[![GitHub](https://img.shields.io/badge/GitHub-XingChenRS%2FSakiSU-blue?logo=github&style=flat-square)](https://github.com/XingChenRS/SakiSU)
[![Release](https://img.shields.io/github/v/release/XingChenRS/SakiSU?style=flat-square)](https://github.com/XingChenRS/SakiSU/releases)
[![Stars](https://img.shields.io/github/stars/XingChenRS/SakiSU?style=flat-square)](https://github.com/XingChenRS/SakiSU)

> An independent downstream of the ReSukiSU line, aimed at vivo/iQOO devices with vendor module complications.

<details>
<summary><b>View details</b></summary>

- **Vermagic handling:** a single generic LKM is adapted at runtime by `ksuinit` during `init_module`, instead of shipping one module per build.
- **vendor_boot handling:** selecting a `vendor_boot` image runs a separate removal pass that walks every ramdisk fragment and deletes the pre-installed `vr.ko` / `vklp.ko` references, with a SHA-1-named backup written to `/data/adb/ksu/` first.
- **Signing:** the production certificate is defined in one place and re-checked against the built APK, so a manager either authenticates or reports itself as unofficial.
- **Upstream:** no promise of automatic sync. Changes from ReSukiSU are audited before being pulled in.
- **Upgrade path:** releases carry a `-sakisu` suffix. Earlier CI-signed builds used a different certificate, so they cannot be upgraded in place. The Manager has to be reinstalled and re-trusted first.

**Resources:** [Releases](https://github.com/XingChenRS/SakiSU/releases) · [Project site](https://resukisu.org/)

</details>

### Samsung KernelSU (diabl0w)

[![GitHub](https://img.shields.io/badge/GitHub-diabl0w%2FKernelSU-blue?logo=github&style=flat-square)](https://github.com/diabl0w/KernelSU)
[![Release](https://img.shields.io/github/v/release/diabl0w/KernelSU?style=flat-square)](https://github.com/diabl0w/KernelSU/releases)
[![Stars](https://img.shields.io/github/stars/diabl0w/KernelSU?style=flat-square)](https://github.com/diabl0w/KernelSU)

> Upstream KernelSU with Samsung DEFEX, RKP, and KDP jailbreak handling in the kernel compat layer.

<details>
<summary><b>View details</b></summary>

- **Samsung handling:** `kernel/compat/` carries the jailbreak, KDP, RKP, and DEFEX work, including PAC and BTI instruction matching and RKP bulk write handling. This is the part stock LKM builds lack on protected Samsung kernels.
- **Kernel support:** GKI LKM builds per KMI, covering Android 12 / 5.10 through Android 17 / 6.18 in releases.
- **Mounting:** metamodule-based, following upstream. Releases ship the upstream Manager, `ksud`, and `ksuinit` alongside the per-KMI modules.
- **Docs:** the README follows upstream, so the Samsung specifics live in `kernel/compat/`, the commit history, and the release notes. Read those before using it on a daily driver.

**Resources:** [Releases](https://github.com/diabl0w/KernelSU/releases)

</details>

### XECKernel Ultra

[![GitHub](https://img.shields.io/badge/GitHub-byBOOK10086%2FXECKernelPro-blue?logo=github&style=flat-square)](https://github.com/byBOOK10086/XECKernelPro)
[![Release](https://img.shields.io/github/v/release/byBOOK10086/XECKernelPro?style=flat-square)](https://github.com/byBOOK10086/XECKernelPro/releases)

> A KernelSU fork with its own manager, a bundled TEE engine, and a device-health score.

<details>
<summary><b>View details</b></summary>

- **Kernel support:** GKI 5.10 through 6.18, one `kernelsu.ko` per KMI; below 5.10 it uses the KernelPatch route.
- **Manager:** a "root / SELinux / SUSFS / TEE / daemon / LKM / UAPI" checklist condensed into one score with per-item evidence, a radial quick menu, colour and glass themes, and module backup to a tar that restores into `modules_update`, so a bad restore can be undone without a reboot.
- **TEE:** a built-in Tricky Store–style engine with one-tap keybox refresh.
- **Caveat:** young project, small user base, and a Manager that departs from upstream. Read its issue tracker before trusting it with a daily driver.

**Resources:** [Releases](https://github.com/byBOOK10086/XECKernelPro/releases)

</details>

### Wild KSU (archived)

> [!NOTE]
> [Wild KSU](https://github.com/WildKernels/Wild_KSU) is archived and no longer maintained as a root variant. The **WildKernels** organisation still publishes KernelSU and SUSFS device kernels. See [Device Kernels](#device-kernels).

## Modules & Tools

Module and tool listings now live in [Awesome Android Root](https://awesome-android-root.xyz/apps-and-modules/), the sibling list that covers apps and modules for Magisk, KernelSU, APatch, and LSPosed by use case.

The [official registry](https://modules.kernelsu.org/) remains the source for reviewed KernelSU modules, and [developers.kernelsu.org](https://developers.kernelsu.org/docs/) hosts the module development docs.

### Root hiding and attestation

Coverage moved to [Root hiding and Play Integrity](https://github.com/awesome-android-root/awesome-android-root/blob/main/docs/apps-and-modules/root-management.md#root-hiding--play-integrity).

### Kernel-side tooling

- [**KPatch-Next**](https://github.com/KernelSU-Next/KPatch-Next): standalone KPM implementation for Magisk and KernelSU, with an installer module in [KPatch-Next-Module](https://github.com/KernelSU-Next/KPatch-Next-Module). This is what makes KPM usable outside SukiSU Nova.
- [**KernelPatch**](https://github.com/bmax121/KernelPatch): the patching and hooking layer underneath APatch and the KPM implementation SukiSU Nova carries.
- [**KernelFlasher**](https://github.com/fatalcoder524/KernelFlasher): the maintained fork of the archived Kernel Flasher app, for flashing, backing up, and restoring kernels on device.
- [**KSUPatcher**](https://github.com/AkuaTech/ksupatcher): on-device boot image patching for KernelSU and KernelSU-Next, including inactive-slot installs for OTA survival.
- [**Ylarod/ddk**](https://github.com/Ylarod/ddk): kernel driver development kit, the recommended way to build an LKM for a custom kernel.
- [**susfs4ksu-for-lkm**](https://github.com/inforcqb/susfs4ksu-for-lkm): SUSFS ported to a loadable kernel module for GKI devices, loaded through `ksud` or as a KernelSU module ZIP that picks the `.ko` matching the device kernel. Gives stock GKI kernels SUSFS without rebuilding the kernel.
- [**AnyKernel3**](https://github.com/osm0sis/AnyKernel3): packaging and flashing for kernel ZIPs.
- [**kernel_build_action**](https://github.com/dabao1955/kernel_build_action): GitHub Actions workflow that builds a kernel with KernelSU in CI.
- [**KernelSU_Action**](https://github.com/xiaoleGun/KernelSU_Action): another CI action for integrating KernelSU into a kernel tree.
- [**Kernel-Builder-GKI-Susfs**](https://github.com/shoey63/Kernel-Builder-GKI-Susfs): a GKI-only CI builder that resolves the manifest, pulls the latest root environment, and emits one kernel plus the matching Manager.
- [**gki_ksu_workflow**](https://github.com/midori01/gki_ksu_workflow): a GKI builder that runs plain `make` instead of Kleaf/Bazel, with multi-variant KernelSU and SUSFS output.
- [**nix-kernelsu-builder**](https://github.com/xddxdd/nix-kernelsu-builder): Nix derivations that produce a boot image and an AnyKernel ZIP from a given kernel source tree.
- [**KernelSU_General_porting_guide**](https://github.com/dabao1955/KernelSU_General_porting_guide): Chinese-language guide to porting KernelSU to a non-GKI kernel.
- [**kernelsu-coccinelle**](https://github.com/devnoname120/kernelsu-coccinelle): automatic KernelSU patches for non-GKI kernels using Coccinelle.
- [**KernelSU-Style-UI-Kit**](https://github.com/chenaizhang/KernelSU-Style-UI-Kit): UI templates extracted from the KernelSU Manager, for building a custom manager.

## Device Kernels

Prebuilt kernels save you from compiling. **Verify the exact model, Android version, kernel version, and security-patch level before flashing.**

> For anything not listed here, check the maintained community list of [KernelSU-Next unofficially supported devices](https://kernelsu-next.github.io/webpage/pages/devices.html), the [XDA KSU tag](https://xdaforums.com/tags/ksu/), or GitHub topic search.

| Project | Devices | Notes | Release |
|---|---|---|---|
| [WildKernels GKI](https://github.com/WildKernels/GKI_KernelSU_SUSFS) | GKI 2.0 (5.10+) | KernelSU + SUSFS | [![Release](https://img.shields.io/github/v/release/WildKernels/GKI_KernelSU_SUSFS?style=flat-square)](https://github.com/WildKernels/GKI_KernelSU_SUSFS/releases) |
| [WildKernels OnePlus](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS) | OnePlus | KernelSU + SUSFS | [![Release](https://img.shields.io/github/v/release/WildKernels/OnePlus_KernelSU_SUSFS?style=flat-square)](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS/releases) |
| [WildKernels Samsung](https://github.com/WildKernels/Samsung_KernelSU_SUSFS) | Samsung | KernelSU + SUSFS | [![Release](https://img.shields.io/github/v/release/WildKernels/Samsung_KernelSU_SUSFS?style=flat-square)](https://github.com/WildKernels/Samsung_KernelSU_SUSFS/releases) |
| [WildKernels Sultan](https://github.com/WildKernels/Sultan_KernelSU_SUSFS) | Google Pixel | Sultan base + SUSFS | [![Release](https://img.shields.io/github/v/release/WildKernels/Sultan_KernelSU_SUSFS?style=flat-square)](https://github.com/WildKernels/Sultan_KernelSU_SUSFS/releases) |
| [zzh20188/GKI_KernelSU_SUSFS](https://github.com/zzh20188/GKI_KernelSU_SUSFS) | Any GKI 2.0 device | CI-built GKI kernels with a choice of KernelSU variants plus SUSFS, optional NoMount kernel integration, and network enhancements | [![Pre-release](https://img.shields.io/github/v/pre-release/zzh20188/GKI_KernelSU_SUSFS?style=flat-square)](https://github.com/zzh20188/GKI_KernelSU_SUSFS/releases) |
| [Action-Build](https://github.com/Numbersf/Action-Build) | OnePlus, QCOM and MTK | CI builds for SukiSU Nova, KernelSU, KernelSU-Next, BakaSU, and FinaSU | [![Release](https://img.shields.io/github/v/release/Numbersf/Action-Build?style=flat-square)](https://github.com/Numbersf/Action-Build/releases) |
| [NonGKI_Kernel_Build_2nd](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) | Non-GKI devices | Non-GKI kernels with KSU and SUSFS | [![Release](https://img.shields.io/github/v/release/JackA1ltman/NonGKI_Kernel_Build_2nd?style=flat-square)](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd/releases) |
| [GKID-Kernels](https://github.com/ahmed-alnassif/GKID-Kernels) | GKI 2.0 | KernelSU or BakaSU + SUSFS, with a baseband guard | [![Release](https://img.shields.io/github/v/release/ahmed-alnassif/GKID-Kernels?style=flat-square)](https://github.com/ahmed-alnassif/GKID-Kernels/releases) |
| [YuzakiKokuban](https://github.com/YuzakiKokuban) | Galaxy S23 / S24 / S25, Tab S10, Xiaomi | Samsung kernel sources built from Samsung's open source, with KernelSU + hybrid mount + SUSFS | [![Last commit](https://img.shields.io/github/last-commit/YuzakiKokuban/android_kernel_samsung_sm8750?style=flat-square)](https://github.com/YuzakiKokuban/android_kernel_samsung_sm8750) |
| [OnePlus-Actions](https://github.com/Xiaomichael/OnePlus-Actions) | OnePlus, OPPO, realme (kernel 5.10–6.6) | CI builds for KernelSU, KernelSU-Next, SukiSU Nova, and the ReSukiSU line, plus a rootless optimised option | [![Last commit](https://img.shields.io/github/last-commit/Xiaomichael/OnePlus-Actions?style=flat-square)](https://github.com/Xiaomichael/OnePlus-Actions) |
| [OnePlus_KernelSU_SUSFS](https://github.com/LingLuo17/OnePlus_KernelSU_SUSFS) | OnePlus | SukiSU Nova, BakaSU, and FinaSU variants with SUSFS | [![Release](https://img.shields.io/github/v/release/LingLuo17/OnePlus_KernelSU_SUSFS?style=flat-square)](https://github.com/LingLuo17/OnePlus_KernelSU_SUSFS/releases) |
| [OnePlus NMS kernels](https://github.com/Bouteillepleine/OnePlus-KsuNext_NMS) | OnePlus (5.10–6.12) | KernelSU Next + SUSFS, BORE, ADIOS, BBRv3, critical CVE backports, NoMount built in. Also as [SukiSU Nova](https://github.com/Bouteillepleine/OnePlus-SukiSu_NMS) and [BakaSU](https://github.com/Bouteillepleine/OnePlus-BakaSu_NMS) builds | [![Release](https://img.shields.io/github/v/release/Bouteillepleine/OnePlus-KsuNext_NMS?style=flat-square)](https://github.com/Bouteillepleine/OnePlus-KsuNext_NMS/releases) |
| [KernelSU_on_Huawei](https://github.com/xixiaobei-bei/KernelSU_on_Huawei) | Huawei (EMUI / HarmonyOS-era devices) | KernelSU builds for Huawei, where unlocking and kernel access work differently from the rest of the scene | [![Release](https://img.shields.io/github/v/release/xixiaobei-bei/KernelSU_on_Huawei?style=flat-square)](https://github.com/xixiaobei-bei/KernelSU_on_Huawei/releases) |
| [Kernel-Builder-GKI-Susfs](https://github.com/shoey63/Kernel-Builder-GKI-Susfs) | Any GKI 2.0 device | Build your own kernel with the root environment of your choice rather than waiting for a maintainer | [![Last commit](https://img.shields.io/github/last-commit/shoey63/Kernel-Builder-GKI-Susfs?style=flat-square)](https://github.com/shoey63/Kernel-Builder-GKI-Susfs) |
| [KernelSU_LKM_For_Oneplus12](https://github.com/snowwolf725/KernelSU_LKM_For_Oneplus12) | OnePlus 12 | LKM for OxygenOS/ColorOS | [![Release](https://img.shields.io/github/v/release/snowwolf725/KernelSU_LKM_For_Oneplus12?style=flat-square)](https://github.com/snowwolf725/KernelSU_LKM_For_Oneplus12/releases) |
| [s10plus-snapdragon-droidspaces-kernel](https://github.com/tingao/s10plus-snapdragon-droidspaces-kernel) | Galaxy S10+ Snapdragon (SM-G9750) | Non-GKI 4.14 with KernelSU-Next built in (manual hooks) and Droidspaces container support | [![Release](https://img.shields.io/github/v/release/tingao/s10plus-snapdragon-droidspaces-kernel?style=flat-square)](https://github.com/tingao/s10plus-snapdragon-droidspaces-kernel/releases) |
| [saipan-droidspaces-kernel](https://github.com/tingao/saipan-droidspaces-kernel) | moto g(50) 5G (XT2149-1) | Non-GKI 4.14 with KernelSU-Next (legacy branch), vendor-module CRC tolerance, and Droidspaces container support | [![Release](https://img.shields.io/github/v/release/tingao/saipan-droidspaces-kernel?style=flat-square)](https://github.com/tingao/saipan-droidspaces-kernel/releases) |
| [galaxy-s21-kernel-droidspaces](https://github.com/tingao/galaxy-s21-kernel-droidspaces) | Galaxy S21 5G (SM-G9910) | Non-GKI 5.4 with KernelSU-Next (legacy branch) and Droidspaces container support | [![Last commit](https://img.shields.io/github/last-commit/tingao/galaxy-s21-kernel-droidspaces?style=flat-square)](https://github.com/tingao/galaxy-s21-kernel-droidspaces) |

**Kernel selection checklist:** exact device match · matching Android and kernel version · security-patch level (anti-rollback can brick on an older patch) · active maintenance · a copy of your stock `boot.img` for recovery.

## Building from Source

- **Official KernelSU:** build an LKM with [Ylarod/ddk](https://github.com/Ylarod/ddk). The GKI and non-GKI build guides are archival: [How to build](https://kernelsu.org/guide/how-to-build.html) · [Integrate for non-GKI](https://kernelsu.org/guide/how-to-integrate-for-non-gki.html).
- **Forks** (KernelSU-Next, SukiSU Nova, KazeSU, BakaSU, RKSU, RexxSU) still support direct kernel integration. See each repository's `kernel/setup.sh`.
- **Packaging and CI:** [AnyKernel3](https://github.com/osm0sis/AnyKernel3) · [kernel_build_action](https://github.com/dabao1955/kernel_build_action) · [KernelSU_Action](https://github.com/xiaoleGun/KernelSU_Action).
- **Vendor kernel sources:** [Google](https://android.googlesource.com/kernel/) · [Xiaomi](https://github.com/MiCode/Xiaomi_Kernel_OpenSource) · [OnePlus](https://github.com/OnePlusOSS) · [Motorola](https://github.com/MotorolaMobilityLLC) · [Samsung](https://opensource.samsung.com).
- **Writing a module:** [Module guide](https://kernelsu.org/guide/module.html) · [WebUI](https://kernelsu.org/guide/module-webui.html) · [configuration API](https://kernelsu.org/guide/module-config.html) · [Difference with Magisk](https://kernelsu.org/guide/difference-with-magisk.html).

## Documentation

- [What is KernelSU?](https://kernelsu.org/guide/what-is-kernelsu.html)
- [Installation](https://kernelsu.org/guide/installation.html)
- [Metamodules](https://kernelsu.org/guide/metamodule.html)
- [Module guide](https://kernelsu.org/guide/module.html) · [Module WebUI](https://kernelsu.org/guide/module-webui.html) · [Module configuration](https://kernelsu.org/guide/module-config.html)
- [App Profile](https://kernelsu.org/guide/app-profile.html)
- [Difference with Magisk](https://kernelsu.org/guide/difference-with-magisk.html)
- [Unofficially supported devices](https://kernelsu.org/guide/unofficially-support-devices.html)
- [FAQ](https://kernelsu.org/guide/faq.html) · [Rescue from bootloop](https://kernelsu.org/guide/rescue-from-bootloop.html)
- [KernelSU Modules developer docs](https://developers.kernelsu.org/docs/)
- [Awesome Android Root guides](https://awesome-android-root.xyz/rooting-guides/): the sibling site's rooting guides, including [KernelSU](https://awesome-android-root.xyz/rooting-guides/kernelsu-guide), [SUSFS](https://awesome-android-root.xyz/rooting-guides/susfs-guide), and [root framework comparison](https://awesome-android-root.xyz/rooting-guides/root-framework-comparison)

## Community

**Telegram**

- [@KernelSU](https://t.me/KernelSU): official announcements channel.
- [@KernelSU_group](https://t.me/KernelSU_group): official community group.
- [@Sukiksu](https://t.me/Sukiksu): SukiSU Nova channel.
- [@KazeKSU](https://t.me/KazeKSU): KazeSU group.
- [@BAKASU_grp](https://t.me/BAKASU_grp): BakaSU group (the former ReSukiSU group).
- [@YukiSU](https://t.me/YukiSU): YukiSU contact channel.
- [@ksunext](https://t.me/ksunext): KernelSU-Next community group.
- [@ksunext_ci](https://t.me/ksunext_ci): KernelSU-Next CI and build announcements channel.
- [@rsukrnlsu](https://t.me/rsukrnlsu): RKSU build feed, useful because its GitHub trunk goes quiet during rebases.
- [@FinaSU](https://t.me/FinaSU): FinaSU group.

> [!NOTE]
> KOWSU publishes through GitHub and its own build channel rather than a Telegram group. XDA threads are where device-specific kernel builds and KSU Next + SUSFS rooting walkthroughs usually appear first.

**Other**

- [GitHub Discussions](https://github.com/tiann/KernelSU/discussions) · [Issue tracker](https://github.com/tiann/KernelSU/issues)
- [r/KernelSU](https://www.reddit.com/r/KernelSU/) on Reddit
- [XDA Developers: KernelSU tag](https://xdaforums.com/tags/ksu/)

## Troubleshooting

> [!NOTE]
> Keep a stock boot image backup before you start. It is the only reliable way back from a bootloop.

### Common issues

| Issue | Likely cause | Fix |
|---|---|---|
| **Bootloop** | Incompatible kernel or module | Flash the stock `boot.img`; disable modules through safe mode |
| **App crashes** | SELinux policy conflict | Adjust the app profile's SELinux rules |
| **Module not working** | No metamodule installed on a 3.0+ install | Install a metamodule and reboot |
| **Root not detected** | Manager not installed, or version mismatch | Reinstall the Manager, check the reported kernel version |
| **Play Integrity failing** | Root detected | SUSFS plus a hiding module, and verify the verdict with a tester |
| **Update failed** | Storage space or a corrupt download | Clear the cache and re-download |
| **Banking app broken** | Root detected | Tighten the app profile and configure hiding |
| **System unstable** | Conflicting modules | Disable modules one at a time |

### Emergency recovery

> [!WARNING]
> If the device is in a bootloop, restore it immediately.

<details>
<summary><b>Bootloop recovery</b></summary>

```bash
# 1. Enter fastboot (Power + Volume Down), then connect the device
# 2. Flash the stock boot image
fastboot flash boot stock_boot.img

# 3. If needed, clear the cache
fastboot erase cache

# 4. Reboot
fastboot reboot
```

**From recovery:** boot TWRP or another custom recovery, flash the stock boot image, wipe cache and Dalvik, reboot.

**KernelSU's own safe mode:** press Volume Down three times (press-release, press-release, press-release) after the first boot screen. All modules are disabled, and you can still uninstall them from the Manager.

**From ADB, with a root shell:**

```bash
ksud module list
ksud module disable <id>
ksud module uninstall <id>
reboot
```

**If nothing boots:** boot a recovery, mount `data`, remove `/data/adb/ksud`, and remove `/metadata/ksu/modules.rc` and `/metadata/watchdog/ksu/modules.rc`. KernelSU then loads no modules at all.

**Prevention:** always keep the stock boot image, test with `fastboot boot test_boot.img` first, and make a TWRP backup before large changes.

</details>

### Debugging commands

<details>
<summary><b>Diagnostics</b></summary>

```bash
# KernelSU status
cat /proc/version | grep -i kernelsu
su -c "ksud --version"

# Kernel and SELinux
uname -r
getenforce
cat /proc/filesystems | grep overlay

# Module state
su -c "ksud module list"
ls -la /data/adb/modules/
cat /data/adb/modules/*/module.prop
cat /data/adb/modules/*/install.log

# Mount points
mount | grep overlay
mount | grep -E "/system|/product"

# Logs
dmesg > /sdcard/dmesg.log
logcat -s KernelSU > /sdcard/kernelsu.log
cat /proc/last_kmsg > /sdcard/last_kmsg.log

# Verify root
su -c "id"
```

</details>

### Device-specific notes

<details>
<summary><b>Samsung</b></summary>

- Unlocking the bootloader trips the Knox warranty bit permanently.
- LKM cannot run on Knox-locked devices. GKI mode is the only route.
- Some kernels are incompatible with Samsung's encryption; keep the stock image close.
- OEM unlocking must be enabled in Developer Options.

</details>

<details>
<summary><b>OnePlus</b></summary>

- Unlock with `fastboot oem unlock`.
- OnePlus devices generally do not boot generic GKI images. Use a device-specific kernel.
- Anti-rollback makes older security-patch kernels a brick risk.
- A/B slot devices need deliberate slot handling, especially with OTA updates.

</details>

<details>
<summary><b>Xiaomi</b></summary>

- Mi Unlock requires an account and a waiting period.
- HyperOS/MIUI features sometimes conflict with KernelSU.
- Downgrading MIUI versions risks a brick.
- The vendor version must match the kernel you flash.

</details>

<details>
<summary><b>Google Pixel</b></summary>

- Titan M and hardware attestation make root hiding harder on recent Pixels.
- An orange verified-boot state after flashing is expected.
- KernelSU re-roots cleanly after an OTA with LKM.

</details>

### Performance and app compatibility

<details>
<summary><b>Performance</b></summary>

**System feels slow**

1. Disable modules one at a time to find the culprit.
2. Check thermal throttling and CPU frequency scaling.
3. OverlayFS on slow storage adds I/O overhead; a mountless metamodule avoids it.
4. Read `dmesg` and `logcat` for kernel errors.

```bash
top -m 10
iostat -x 1 10
cat /sys/class/thermal/thermal_zone*/temp
dmesg | grep -i error
```

**Random reboots**

1. Read `dmesg` and `/proc/last_kmsg`.
2. Look for the OOM killer in the logs.
3. Stress-test the hardware without KernelSU loaded.
4. Test with no modules installed.

</details>

<details>
<summary><b>Banking and gaming</b></summary>

**Banking and payment apps**

1. Restrict root per app with app profiles.
2. Install a hiding stack: SUSFS (LKM or patched kernel) plus Zygisk Assistant.
3. Check the verdict with a Play Integrity tester rather than assuming.
4. Hardware attestation cannot be spoofed by any module.

```bash
# 1. Install the hiding modules
# 2. Configure the app profile to deny root
# 3. Reboot and test
```

**Games with anti-cheat**

- Some titles detect root and ban accounts.
- Deny root to the game through its app profile, and keep the game out of any hiding exceptions.
- Use a separate profile or a non-rooted device for competitive play.

</details>

### Getting help

<details>
<summary><b>What to include in a report</b></summary>

1. **Device**: model, Android version, kernel version.
2. **Variant and version**: which fork, and which release.
3. **Installation method**: LKM or GKI, and which partition was patched.
4. **Metamodule**: which one is installed.
5. **Reproduction**: exact steps.
6. **Logs**: `dmesg`, `logcat`, and module install logs.
7. **Module list**: every installed module with its version.

```bash
#!/system/bin/sh
# Collect logs for a bug report

LOGDIR="/sdcard/ksu_logs_$(date +%Y%m%d_%H%M%S)"
mkdir -p "$LOGDIR"

getprop > "$LOGDIR/system_props.txt"
uname -a > "$LOGDIR/kernel_info.txt"
cat /proc/version > "$LOGDIR/kernel_version.txt"

su -c "ksud --version" > "$LOGDIR/ksud_version.txt" 2>&1

dmesg > "$LOGDIR/dmesg.log"
logcat -d > "$LOGDIR/logcat.log"
cat /proc/last_kmsg > "$LOGDIR/last_kmsg.log" 2>/dev/null

ls -laR /data/adb/modules > "$LOGDIR/modules_list.txt"
cat /data/adb/modules/*/module.prop > "$LOGDIR/modules_props.txt" 2>/dev/null

mount > "$LOGDIR/mount_points.txt"
df -h > "$LOGDIR/disk_usage.txt"

echo "Logs collected in: $LOGDIR"
```

</details>

#### Where to ask

1. [kernelsu.org FAQ](https://kernelsu.org/guide/faq.html) and the official docs.
2. GitHub Discussions and the issue tracker of your variant.
3. The Telegram group for your variant.
4. [XDA forums](https://xdaforums.com/tags/ksu/) for device-specific threads.
5. [r/KernelSU](https://www.reddit.com/r/KernelSU/) for general questions.
6. [Awesome Android Root](https://awesome-android-root.xyz/) if the question is about rooting in general rather than KernelSU specifically.

<div align="right">
<a href="#awesome-kernelsu">Back to Top</a>
</div><br>

---

## FAQs

### General

<details open>
<summary><b>What is a metamodule and why do I need one?</b></summary>

Since the 3.0 line, the built-in mounting system was removed; a metamodule provides it instead.

**Why the change**

- **Less to detect**: KernelSU itself performs no mounts, so it exposes fewer signatures.
- **Choice**: the mounting strategy becomes a swappable module.
- **Stability**: the core stays stable while mount implementations evolve.

**Quick start**

1. Download a metamodule ZIP. `meta-hybrid_mount` is in the [official registry](https://modules.kernelsu.org/); the OverlayFS forks are linked above.
2. Install it from the Manager → Modules.
3. Reboot.

See [Metamodules](#metamodules).

</details>

<details>
<summary><b>How does KernelSU differ from Magisk?</b></summary>

| Aspect | KernelSU | Magisk |
|---|---|---|
| **Architecture** | Kernel-level | Userspace, ramdisk-based |
| **Root control** | Per-app profiles with UID, GID, capabilities, SELinux domain | DenyList |
| **Module system** | Metamodule-based (3.0+) | Built in |
| **Installation** | LKM or GKI | Boot image patching |
| **Compatibility** | Needs a matching kernel | Broad |
| **Zygisk** | External implementation required | Built in |

</details>

<details>
<summary><b>LKM or GKI?</b></summary>

**LKM**: keeps the stock kernel, upgrades in the app, survives OTA, touches only the ramdisk. Use it on phones.

**GKI**: universal across GKI devices, works on Knox-locked Samsung, independent of firmware. Use it on emulators, WSA, and Waydroid, or when a device-specific GKI image exists.

Official releases no longer ship GKI images, so a GKI install comes from a fork or a community builder.

</details>

<details>
<summary><b>Which variant should I use?</b></summary>

- **GKI device, modern phone, stability first** → official KernelSU
- **Kernel outside 5.10–6.18, or you want SUSFS without rebuilding** → KernelSU-Next
- **KPM modules, a selectable mount engine, or a very old kernel** → SukiSU Nova or KazeSU
- **Manual hooks down to 3.4, or a second Manager** → BakaSU
- **Kernel down to 3.x with arm32 targets** → RKSU or RexxSU
- **Samsung RKP or DEFEX blocks the stock LKM** → Samsung KernelSU (diabl0w)
- **Bundled Zygisk** → SukiSU Nova, KazeSU, YukiSU, or FinaSU

See [KernelSU Variants](#kernelsu-variants).

</details>

<details>
<summary><b>Is KernelSU safer than Magisk?</b></summary>

In several respects, yes:

- Root checks run in the kernel, so a userspace app cannot rewrite them.
- The app profile system grants partial root instead of all-or-nothing.
- The system partition stays untouched.
- seccomp and ioctl hooks shrink the detection surface.
- The metamodule architecture keeps mounting out of the core.

Both are safe when configured properly. Neither is invisible to a determined detector.

</details>

<details>
<summary><b>Can I use Magisk modules with KernelSU?</b></summary>

| Module type | Compatibility |
|---|---|
| **Simple modules** | Usually work unchanged, once a metamodule is installed |
| **Complex modules** | May need adaptation for the metamodule system |
| **Zygisk modules** | Need ZygiskNext, ReZygisk, or a similar implementation |
| **Hardware-specific** | Usually work |

KernelSU does not support Magisk's `.replace` mechanism. Delete a file with `mknod filename c 0 0` instead, or use the `REMOVE` and `REPLACE` variables. The `KSU=true` environment variable distinguishes the two environments in module scripts.

</details>

<details>
<summary><b>Will KernelSU break OTA updates?</b></summary>

Usually not. The system partition stays untouched, and in LKM mode the Manager can install to the inactive slot before you reboot. A major Android upgrade may need a re-patch, so keep a backup of the patched image.

</details>

### Installation and setup

<details>
<summary><b>What changed in the 3.0 line?</b></summary>

1. **Module mounting left the core**: fresh installs need a metamodule, and existing installs have to reinstall their modules after upgrading.
2. **Official GKI image builds were dropped**: build an LKM with [Ylarod/ddk](https://github.com/Ylarod/ddk) instead. The GKI build guide is archival; forks still publish GKI images.
3. **An official module registry**: reviewed modules at [modules.kernelsu.org](https://modules.kernelsu.org/), now backed by the KernelSU Modules API.
4. **Magica jailbreak mode**: optional root escalation on a permissive-SELinux boot.
5. **More hiding**: SELinux hiding, a native kernel-module blacklist, and `shell_su_adb_only` for ADB-only shell root.

</details>

<details>
<summary><b>How do I check whether my device is supported?</b></summary>

```bash
adb shell uname -r
```

Then read the KMI out of the kernel string. `5.10.101-android12-9-...` means KMI `5.10-android12-9`; the sublevel is not part of the KMI. The Manager also tells you directly: `Not installed` means supported, `Unsupported` means you need to build the kernel.

</details>

<details>
<summary><b>Do I have to uninstall Magisk first?</b></summary>

Yes. Remove every Magisk module, uninstall Magisk, flash the stock boot image, then install KernelSU. The two patch the boot process differently and conflict.

</details>

<details>
<summary><b>What should I back up?</b></summary>

1. A full TWRP backup, if your device has a recovery.
2. The stock `boot.img` (and `init_boot.img` on Android 13+).
3. The list of your current modules.
4. App data, exported to local storage.

</details>

### Modules and features

<details>
<summary><b>Where do I find modules?</b></summary>

- [**Official registry**](https://modules.kernelsu.org/): reviewed, and the one the Manager reads.
- [**Awesome Android Root**](https://awesome-android-root.xyz/apps-and-modules/): apps and modules across the whole root scene.

Fresh 3.0+ installs need a metamodule before any of them mount.

</details>

<details>
<summary><b>My modules stopped working after updating to 3.0+</b></summary>

Install a metamodule. The 3.0 release notes call this out: reinstall your modules once one is present. See [Metamodules](#metamodules).

</details>

<details>
<summary><b>Can I switch metamodules?</b></summary>

Yes, one at a time:

1. Uninstall the regular modules.
2. Uninstall the current metamodule.
3. Reboot.
4. Install the new metamodule.
5. Reboot again.
6. Reinstall the regular modules.

</details>

<details>
<summary><b>What are app profiles?</b></summary>

App profiles define the root policy for a single app:

- Custom UID and GID, and supplementary groups
- Capability restrictions
- SELinux context and rules
- Mount namespace and unmount behaviour
- Reusable templates

Configure them per app in the Manager. Full details: [App Profile](https://kernelsu.org/guide/app-profile.html).

</details>

<details>
<summary><b>What is KPM?</b></summary>

KPM (Kernel Patch Module) runs code in kernel space with inline hooks and syscall-table hooks. It started in APatch and was ported to KernelSU by SukiSU, now Nova. It is no longer exclusive to that fork: [KPatch-Next](https://github.com/KernelSU-Next/KPatch-Next) provides a standalone implementation for Magisk and KernelSU.

</details>

<details>
<summary><b>Do I need to keep the kernel and Manager versions in sync?</b></summary>

Yes. The kernel and the Manager share an interface version; a mismatched pair produces warnings and unstable behaviour. Take the Manager from the same release as your kernel.

</details>

### Troubleshooting

<details>
<summary><b>My device is in a bootloop</b></summary>

```bash
# 1. Enter fastboot (Power + Volume Down) and connect the device
# 2. Flash the stock boot image
fastboot flash boot stock_boot.img

# 3. Reboot
fastboot reboot
```

This is why the stock `boot.img` backup is not optional. Full procedures: [Rescue from bootloop](https://kernelsu.org/guide/rescue-from-bootloop.html).

</details>

<details>
<summary><b>Banking apps do not work</b></summary>

1. Install the hiding stack: SUSFS (LKM or patched kernel) and Zygisk Assistant.
2. Deny root to the banking app in its app profile.
3. Hide the Manager app.
4. Verify with a Play Integrity tester.

No module guarantees a passing verdict on hardware-attested devices.

</details>

<details>
<summary><b>How do I confirm KernelSU is working?</b></summary>

```bash
# Check the kernel
cat /proc/version | grep -i kernelsu

# Test root
su -c "id"
```

The Manager should also report an installed kernel and a matching version.

</details>

---

## Contributing

Contributions are welcome: new tools, maintained device kernels, and documentation fixes. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclaimer

Rooting and kernel modification can void warranties, brick devices, and expose security vulnerabilities. This list is provided for **educational and informational purposes only**. You assume all risks.

### Legal and safety information

**Educational purpose only.** Users are responsible for complying with local law, device warranty terms, and the consequences of modifying a device.

**No warranty or liability.** Contributors and maintainers are **not liable** for device damage or bricking, data loss or corruption, warranty violations, legal consequences, or security vulnerabilities.

### Safety best practices

<details>
<summary><b>Guidelines</b></summary>

**Always do**

| Action | Why it matters |
|---|---|
| **Back up first** | The stock image is your only way back |
| **Read before you act** | Know what a step changes |
| **Test on a replaceable device** | Never risk the daily driver |
| **Keep stock firmware** | Recovery when nothing else works |
| **Check device-specific notes** | Every device has its own traps |
| **Know the security trade-off** | Root changes your threat model |

**Never do**

| Action | Risk |
|---|---|
| **Skip backups** | Data loss you cannot undo |
| **Root untrusted apps** | Full system access for them |
| **Install unknown modules** | Malware or instability |
| **Ignore security warnings** | Known holes left open |
| **Change what you do not understand** | A bricked device |

</details><br>

> [!IMPORTANT]
> KernelSU and its derivatives are **independent, community-driven projects**. They are not affiliated with, endorsed by, or connected to Google, Android, device manufacturers, or any other commercial entity.

---

## License

[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

**This project is licensed under the [MIT License](LICENSE).**

---

## Acknowledgments

Thanks to everyone who made KernelSU possible.

**Project creators**

- [**tiann**](https://github.com/tiann): creator of KernelSU.
- [**topjohnwu**](https://github.com/topjohnwu): Magisk creator, whose systemless model KernelSU inherits.

**Derivative maintainers**

- **KernelSU-Next**: wider kernel coverage, module backup, prebuilt SUSFS loaders.
- **SukiSU Nova**: KPM integration, legacy device support, and the deepest Manager feature set.
- **KazeSU**: SukiSU Nova lineage fork with KPM, built-in Zygisk, and selectable mount backends.
- **RKSU, RexxSU, and MKSU**: the non-GKI work and the Magic Mount API that the other forks build on. RexxSU carries the driver line that xxKSU maintained before its repository was deleted.
- **BakaSU**: minimal hooks and multi-manager support.
- **YukiSU and FinaSU**: bundled Zygisk engines and a different Manager direction.
- **KOWSU**: Material theming and translation coverage on top of upstream.
- **Samsung KernelSU (diabl0w)**: Samsung DEFEX, RKP, and KDP handling on an upstream base.
- **WildKernels**: the device kernel projects that continue after Wild KSU was archived.

**Community contributors**

- Module developers building the modules, metamodules, and hiding tools in the registry.
- Kernel maintainers shipping device-specific builds.
- Documentation translators and writers.
- Community moderators and support staff.
- Everyone who shares knowledge.

---

<sub>Maintained by [Fynks](https://github.com/fynks)</sub>

<br>

**[Back to Top](#awesome-kernelsu)**

</div>
