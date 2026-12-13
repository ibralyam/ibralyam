# Hi..

I repack Android 15 and 16 AOSP ROMs for the Samsung Galaxy A50 (`a50dd`, Exynos 9610).
I also build custom recovery patches, flashable installers, a web tool and an Xposed module.
I study telecommunication access networks. Android is my hobby.

[![Telegram](https://img.shields.io/badge/Telegram-@ibralyam-26A5E4?logo=telegram&logoColor=white)](https://t.me/ibralyam)

## Projects

| Project | What it is | Status |
| --- | --- | --- |
| [TWRP-A50](https://github.com/ibralyam/TWRP-A50) | Hybrid TWRP 3.7.1_12 with a C installer | Boots and works on an A50 |
| [A50-ROM](https://github.com/ibralyam/A50-ROM) | All in one flashable ROM zips, one repo for every ROM | 10 ROMs listed |
| [A50-UDFPS-AOSP](https://github.com/ibralyam/A50-UDFPS-AOSP) | Fingerprint (FOD) research on AOSP ROMs | Enrollment still fails |
| [FPRG Builder](https://github.com/ibralyam/fprg-builder) | Simple AI for create, edit, and export Flowgorithm (.fprg) flowcharts with live previews | Working |
| [StatusBar Hider](https://github.com/Xposed-Modules-Repo/io.github.ibralyam.sbhider) | Xposed and LSPosed module, hides the status bar per app | Tested on AOSP and One UI |

### TWRP for Galaxy A50

[**TWRP-A50**](https://github.com/ibralyam/TWRP-A50) `3.7.1_12-0-UNOFFICIAL-@ibralyam`

A modern TWRP that still runs old TWRP v3 installers.
New TWRP builds dropped things that older zips expect. This build puts them back and keeps the new features.

**What it keeps from TWRP 3.7.1_12**

- EROFS support for system, vendor and product
- Modern decryption (Keymaster 4.x detected on boot)
- Built from the A50 `twrp-12.1` device tree
- Mint KernelSU kernel compatibility and the AVB `vbmeta.img`

**What I added**

- `/system_root` mount point, so AnyKernel3, MultiDisabler and other old installers find the system partition
- `xzcat`, `unxz` and `busybox` inside recovery, from one small static applet with a built-in LZMA decoder
  Installers no longer need to bring their own copy.
- SELinux permissive at early boot and a read-write `/tmp`
- A marker prop, `ro.ibralyam.twrp.hybrid=1`, so an installer can detect this build
- My own tag in the version string, `3.7.1_12-0-UNOFFICIAL-@ibralyam`, shown on the splash and home screen

**The installer: `twrp_flasher`**

The zip has no shell script. The installer is one static arm64 program written in C.

- Accepts only a50 and a50dd with model SM-A505. It rejects a50s and A507.
- Checks every file in the zip with CRC32 and a SHA-256 value built into the installer
- Decodes the image once before writing. It must be a valid boot image of 64 MiB or less.
- Backs up the current recovery, writes the new one, reads it back, and compares the hash
- Writes `vbmeta.img` only if the vbmeta partition exists

**Build and size**

- Built with GitHub Actions from source
- The build fails if the image is over 64 MB (67108864 bytes) or if a required tool, rc line, mount point or version string is missing
- 15 installer self tests run on every build
- The recovery image is 60.5 MiB. The zip is about 25 MB.

**Tested and not tested**

- Tested: boots and works on a real SM-A505F.
- Not tested yet: restore after a failed write on a real phone, the `/tmp` exec flag, the applet with every installer, and phones other than mine.

**Install**

1. Download `TWRP_hybrid_A50.zip` from Releases
2. Boot to your current TWRP and flash it
3. Reboot to recovery

Details, limits and the full build guide are in the repository.

### Flashable ROM zips

[**A50-ROM**](https://github.com/ibralyam/A50-ROM) is one repository for every ROM I repack.
Each ROM is one zip. You flash it once in TWRP. Each ROM version gets its own release.

The ROM teams made the ROMs. I repack them for the A50, build the installer, and test the zip.

| ROM | Version | Android | Google apps |
| --- | --- | --- | --- |
| LineageOS | 23.2 | 16 | Built in |
| RisingOS | 6.3 | 15 | BiTGApps Core |
| RestlessOS | 16.0 | 16 | None |
| AxionOS | 2.9 | 16 | BiTGApps Core |
| InfinityX | 3.12 | 16 | BiTGApps Core |
| crDroid | 12.12 | 16 | BiTGApps Core |
| PixelOS | 16.2 | 16 | Built in |
| DerpFest | 16.2 | 16 | Built in |
| Project Sakura | 16.3 | 16 | BiTGApps Core |
| Evolution X | 11.4 | 16 | Built in |

AlphaDroid 4.6 has an installer too. It is not in the A50-ROM table yet.

**What every zip does, in order**

1. Checks the payload and every image. Nothing is written yet.
2. Writes the vendor.
3. Runs MultiDisabler.
4. Writes the system (GSI).
5. Installs the Mint KernelSU kernel.
6. Copies the KernelSU Manager APK.
7. Runs the System Resizer.
8. Installs BiTGApps, only on zips that include it.

**Newer installers add**

- A kernel choice with the volume keys, when the zip holds both kernels:
  Volume Up is enforcing (default). Volume Down is permissive.
- A BiTGApps choice on zips that include it:
  Volume Up installs it (default). Volume Down keeps the ROM vanilla.
- No key for 30 seconds picks the default.
- Live progress while the images are read and written, for example `352 MB / 5.2 GB (6%)`, with a short message under it every 15 seconds
- A time summary for each step at the end
- If `dd` fails, the write is retried with busybox `dd`, then `cat`
- If `SwiftBackup.apk` is in the zip, it is copied to `Download` next to `KernelSU.apk`

Everything runs in TWRP. Back up your data first. You flash at your own risk.

### Fingerprint research

[**A50-UDFPS-AOSP**](https://github.com/ibralyam/A50-UDFPS-AOSP)

Research on the in-display fingerprint (Egis ET713) of the A50 on AOSP ROMs.

- The FOD screen can be shown with an overlay.
- Enrollment does not work. The Trusted App returns error `38`.
- One lead is open: PROCA and FIVE in the kernel. It is not tested.
- The repository has a test matrix, the full report, filtered logs and the overlay APK. Test reports from other ROMs are welcome.

### FPRG Builder

[**FPRG Builder**](https://github.com/ibralyam/fprg-builder) runs at [fprg-builder.my.id](https://fprg-builder.my.id/).

A browser chat app that makes and edits Flowgorithm (`.fprg`) flowcharts with live previews.
Give it a prompt, a photo, a PDF or a code file. Download the result as `.fprg`, `.svg` or `.png`.
No backend. It talks to Gemini with your own API key, and your chats stay in your browser.

### Xposed and LSPosed modules

[**StatusBar Hider**](https://github.com/Xposed-Modules-Repo/io.github.ibralyam.sbhider)
Hides the status bar per app on Android 12 to 16. It helps reduce OLED burn-in.
The bar shows briefly when you swipe from the top edge, then hides again after 3 seconds.
I tested it only on an AOSP ROM and a One UI ROM.

## Known issues on A50 AOSP ROMs

These do not work on AOSP ROMs for this phone:

- Fingerprint (FOD). See the research above.
- Vibration
- Ultrawide camera
- Macro camera

## Contact

Telegram: [t.me/ibralyam](https://t.me/ibralyam)
