[![Version](https://img.shields.io/github/v/tag/CloverHackyColor/VoodooHDA?style=flat&label=Downloads)](https://github.com/CloverHackyColor/VoodooHDA/releases)

VoodooHDA
========

VoodooHDA is an open source audio driver for macOS based on the FreeBSD snd_hda driver.
A replacement for AppleHDA.kext on Hackintosh machines — analog and HDMI audio.

### In this fork: the volume control works when the headphone jack isn't at sequence 15

This is CloverHackyColor's VoodooHDA with one fix in tranc/Parser.cpp.

**Do you have this problem?** Sound plays, but the volume slider hardly does anything: it is loud down to the lowest step and only 0 % is silent. It happens when the speakers and the headphones share one output inside the codec and the BIOS (or a pin override) puts the headphones at a sequence other than 15, which is common on laptops.

**What was wrong.** VoodooHDA keeps the volume control of a shared output only if it finds the jack. It looked for the jack at sequence 15, although it had already worked out where the jack really is. Now it uses that place. Codecs with the jack at 15 behave as before.

**Tested on:** Acer Aspire 5920G (Realtek ALC888S), Mac OS X 10.4.10 Tiger. There the jack was moved to sequence 15 in VoodooHDA 3.2.0, which takes the same path through the code: the lowest volume went from -21.5 dB to -46 dB and the slider works.

**Not tested yet:** the source change itself on a real machine. It builds with Xcode 16.4 (`tranc/VoodooHDA_BL.xcodeproj`), and it has the same effect in the code, but nobody has run this exact version. Codecs with other shared outputs may gain a volume control they didn't have.

To use it, build it as described below and install it as usual. No setting is needed.

If you try it, please open an [issue](../../issues) and say which laptop and which macOS version it worked on, or didn't. The fix was written with the help of Claude (an AI). License and credits are those of the project.

### Compilation.
If you are using systems up to Catalina then open project 
tranc/VoodooHDA.xcodeproj

For systems BigSur and up you have to download the project VoodooHDA
also download MacKernelSDK

    git clone https://github.com/joevt/MacKernelSDK.git

(this is tested version)
and make a symlink into project

    cd /path_to/VoodooHDA/
    ln -s /path_to/MacKernelSDK MacKernelSDK

open project
tranc/VoodooHDA_BS.xcodeproj
and compile

download VoodooHDA.prefPane
1. go to the Release302 of my Release
2. download VoodooHDA.prefPane.zip
3. after downloading, extract it

---

## NEW in VoodooHDA  — Bootloader injection without any workaround

Apple's complete IOAudioFamily source code (v740.1) is now compiled directly INTO
VoodooHDA.kext (see the IOAudioFamily/ folder — APSL 1.1 license notice included).

The original VoodooHDA depended on the external IOAudioFamily.kext — which is NOT in
the boot kernel collection since macOS Big Sur (11). That is why bootloader injection
failed since 2020 with:

    OC, Clover: Prelinked injection VoodooHDA.kext () - Invalid Parameter

With the family embedded, VoodooHDA's only dependencies are kernel KPIs + IOPCIFamily
(which always exist at boot) — exactly like AppleALC.

Result: ONE kext, injected directly from the bootloader, on macOS 11 to 26.

### What changed vs the original

- Added: IOAudioFamily/ — Apple's IOAudioFamily 740.1 sources compiled into the target
- Changed: OSBundleLibraries reduced to IOPCIFamily + kernel KPIs
  (IOAudioFamily and IOGraphicsFamily dependencies removed)
- Changed: VoodooHDA personality IOProbeScore = 99000 (deterministic HDEF claim)
- Fixed: 10+ family source files — compat macros restored
  (IOMallocType / IOFreeType / require — removed from modern SDK headers)
- Removed: IOGraphicsFamily dependency (framebuffer notifier call neutralized —
  HDMI pipe auto-activation feature is not in V-3.7.0x )

### V-3.7.0x — Installation (OpenCore / Clover)

1. Exclude other Audio kexts (AppleALC, etc.)
2. Copy VoodooHDA.kext to EFI/OC/Kexts/ (or EFI/CLOVER/kexts/Other/)
3. OpenCore: config.plist -> Kernel -> Add -> one entry:

       BundlePath:     VoodooHDA.kext
       PlistPath:      Contents/Info.plist
       ExecutablePath: Contents/MacOS/VoodooHDA
       Enabled:        YES

4. No other steps. No SIP changes — works with SIP fully enabled
   (verified: macOS Tahoe 26.7.1, OpenCore 1.0.7, csr-active-config = 00000000).
5. Reboot.


### V-3.7.0x — Known limits

- Audio output still depends on codec support — the same per-machine lottery
  as every VoodooHDA version (some codecs work, some don't)
- HDMI pipe auto-activation (IOGraphicsFamily feature) is not present in 3.7.0x
- The prefPane settings apply as usual (e.g. VoodooHDAEnableVolumeChangeFix)

---

## Installation (classic — /Library/Extensions, all macOS versions)

1. Exclude other Audio kexts
2. Set SIP disable kext or just 

    sudo nvram csr-active-config=0xA85

3. Reboot
4.

    sudo cp -R /path_to/VoodooHDA.kext /Library/Extensions/
    sudo cp -R /path_to/VoodooHDA.prefPane /Library/PreferencePanes/

5. Wait while the system saids that the kext must be approved
6. Go to System Settings and approve the kext.
7. Reboot.
8. Enjoy your favorite music.

---

## Which method to choose?

| Method | macOS | Steps | SIP |
|---|---|---|---|
| V-3.7.0x — Bootloader injection | 11 - 26 | Copy kext + one OC entry | Full SIP works |
| Classic — /Library/Extensions | all | Copy + approve | Lowered (0xA85) |

---

### Fix for Mic is showing but not getting any input (AMD/Intel)

1. Go to the System Settings>VoodooHDA.
2. Then select your microphone.
3. Set the IMix & Speaker slider to maximum.
Mic should work.

## Credits

- Slice, Zenith432, AutumnRain — developer
- chris1111 — Bootloader injection
