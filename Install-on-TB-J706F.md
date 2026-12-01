<!--
SPDX-FileCopyrightText: The PerleOS Project
SPDX-License-Identifier: CC-BY-4.0
-->

# Install PerleOS on the Lenovo Tab P11 Pro (TB-J706F)

PerleOS is based on LineageOS 24 (Android 17). It is not affiliated with Lenovo or LineageOS.

> **Read the whole page before you start.** Installing PerleOS erases all data on the tablet. A wrong command on this device can leave it in a state that only Qualcomm's emergency download mode (EDL) can repair, and some partitions it holds (calibration, keys, serial number) cannot be restored from any package.

## 1. Supported device

Only the **TB-J706F** (Wi-Fi, ROW firmware). Check the model on the label or in *Settings → About tablet*.

These models are **not** supported, and nothing from them may be flashed on a TB-J706F: TB-J706L (LTE), TB-J716F (Xiaoxin Pad Pro 2021, SM8250), TB-132FU (Tab P11 Pro Gen 2), TB-J606F (Tab P11), TB-Q706F (Tab P12 Pro), YT-J706F (Yoga Tab 11).

## 2. What you need

- **Stock firmware `TB-J706F_S620150_211226_ROW`** (Android 11) on **both slots** of the tablet. PerleOS uses the platform firmware of this release (bootloader, TrustZone, DSP and Wi-Fi firmware), its `dtbo` and its `vbmeta`, and installs to the slot that is *not* running.
  - Check the release under *Settings → About tablet → Build number* before unlocking.
  - Only a tablet written with the **full S620150 package** (QFIL; see §6, never tick "Erase all") is known to hold S620150 on both slots; that is the tested case.
  - A tablet that reached S620150 **over the air** still holds the previous Lenovo release on its other slot. PerleOS has not been tested on it.
  - A tablet on a **later release** (S630xxx): stop here. PerleOS does not support it, and does not recommend going back to S620150: nothing is known about Lenovo's anti-rollback on this model.
- **An unlocked bootloader** (§3).
- **A computer** with a current [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (`adb` and `fastboot`), and a USB cable that carries data. Windows may need Google's USB driver for fastboot.
- **The stock `vbmeta.img` of S620150**: the file `vbmeta.img` at the top of the S620150 package (a zip of about 2.9 GB, 5.7 GB unpacked, from the [firmware mirror](https://mirrors-obs-1.lolinet.com/firmware/lenowow/2020/Tab_P11_Pro/TB-J706F/), which publishes no hashes; PerleOS does not redistribute it). The expected file is 8,192 bytes with SHA-256 `50d03757424461512adb73817f67bb841903086bdd234d8379566d85aa8c4088`.
- **The PerleOS release files** for the TB-J706F, with their `SHA256SUMS`, from the [package list](https://gitlab.com/ThePackrats/perleos-builds/-/packages) (one package per release):
  - `perleos-<version>-<date>-UNOFFICIAL-j706f-recovery.img`, for example `perleos-1.0-20261201-UNOFFICIAL-j706f-recovery.img`
  - `perleos-<version>-<date>-UNOFFICIAL-j706f.zip`, the install package
- **Battery above 80%.** Keep the cable plugged in for the whole install.
- **A backup** of everything you want to keep. The install formats `userdata`.

Check the downloads before you go on, in the folder that holds them:

```
sha256sum -c SHA256SUMS
echo "50d03757424461512adb73817f67bb841903086bdd234d8379566d85aa8c4088  vbmeta.img" | sha256sum -c
```

On macOS use `shasum -a 256 <file>`, on Windows `Get-FileHash <file>` in PowerShell, and compare with the values above.

## 3. Unlock the bootloader

PerleOS has not verified an unlock method on this model: the tablet used to develop PerleOS was already unlocked. Unlocking erases all data. Before any method:

1. Turn on Developer options: tap *Settings → About tablet → Build number* seven times.
2. In *Developer options* (on stock Android 11: *Settings → System → Advanced → Developer options*), turn on **OEM unlocking**.

Two methods are published:

- `fastboot flashing unlock` from the bootloader, then confirm on the tablet's screen: steps 2 to 4 of [loonsies' guide](https://github.com/loonsies/Lenovo-P11-Pro-TB-J706F-March-2022-bootloader-twrp-root-debloat/blob/main/README.md) (2022). Follow **only those steps**: the rest of that guide flashes S620150 with QFIL (its step 5; see §6, never tick "Erase all") and then updates over the air to S630229 (its step 8), which PerleOS does not support (§2). Its step 3 uses `adb reboot bootloader`, which needs USB debugging; the key combination of §4 step 1 does not.
- A per-device `sn.img` from Lenovo's unlock service, flashed as that service describes, followed by `fastboot oem unlock-go` (described on several sites for this model; not confirmed for ROW units).

**Never relock the bootloader** while PerleOS or any modified image is installed. PerleOS is not signed with a key the bootloader trusts, and a locked bootloader refuses to start it.

## 4. Install

The commands below are run on the computer. `<x>` is the slot the tablet is running, read in step 2; `<y>` is the other one. PerleOS is installed to slot `<y>`; slot `<x>` keeps stock Android until the first PerleOS update.

1. **Start the bootloader.** Power the tablet off, then hold **Power + Volume down** until the fastboot screen appears. Connect the cable. (From a running system with USB debugging on, `adb reboot bootloader` does the same.)

2. **Check the device and read the current slot.**

   ```
   fastboot devices
   fastboot getvar unlocked
   fastboot getvar current-slot
   ```

   `fastboot devices` must list one device, and `unlocked` must be `yes`. Note the slot (`a` or `b`).

3. **Disable verified boot on both slots**, with the stock `vbmeta.img`:

   ```
   fastboot --disable-verity --disable-verification flash vbmeta_a vbmeta.img
   fastboot --disable-verity --disable-verification flash vbmeta_b vbmeta.img
   ```

   Both slots need it: the package in step 7 installs to the other slot, and later updates alternate between the two. Use the stock S620150 `vbmeta.img` only: PerleOS keeps the stock `vbmeta` and `dtbo`, and a `vbmeta` from another build or model may not boot.

4. **Flash the PerleOS recovery** to the current slot:

   ```
   fastboot flash recovery_<x> perleos-<version>-<date>-UNOFFICIAL-j706f-recovery.img
   ```

   Flash it to `recovery_<x>` only. The install package writes the recovery of the other slot itself.

5. **Start the recovery.** On the tablet, select **Recovery mode** with the volume keys and confirm with Power. The PerleOS recovery (LineageOS recovery) appears.

6. **Format data.** Choose *Factory reset → Format data/factory reset* and confirm. This erases the data of the stock system, which PerleOS cannot read.

7. **Install PerleOS.** Choose *Apply update → Apply from ADB*, then on the computer:

   ```
   adb sideload perleos-<version>-<date>-UNOFFICIAL-j706f.zip
   ```

   The recovery checks the package signature against the PerleOS release key, writes `boot`, `recovery`, `system`, `system_ext`, `product` and `vendor` of slot `<y>`, and makes slot `<y>` active once everything is written. On the computer, `adb` may stop before 100% (on the development tablet: at 94%, with `Total xfer: 2.00x`); this is normal. Wait for the recovery to say the install is complete.

8. **Reboot.** Go back with the arrow at the top and choose *Reboot system now*. The first boot takes a few minutes.

microG and F-Droid are part of PerleOS; there is nothing else to install. Google apps packages (GApps) are not supported.

### If the install fails

- **The recovery refuses the package** (signature or device check): it writes nothing. Check the download against `SHA256SUMS` and try again.
- **The install stops with an error:** start the recovery again (step 5) and repeat step 7.
- **Slot `<y>` does not boot:** after several failed boots the bootloader may fall back to slot `<x>`, which still holds stock Android, on data PerleOS has formatted; that has not been tested, and stock may need a factory reset from its own recovery. A sideload always writes the slot that is **not** current, so before installing again run `fastboot getvar current-slot` from the bootloader: if it says `<y>`, a new sideload would overwrite slot `<x>` instead. Installing the same package again does not fix a build that does not boot; report it ([issue tracker](https://github.com/PerleOS/issues/issues)), and if the tablet must work again, go back to stock (§6).

### Which steps were tested

All steps of this section were run in this order with PerleOS 1.0 on one tablet on 2026-12-01, starting from a PerleOS test build, not from stock:

| Step | Tested |
|---|---|
| 1-2, bootloader and `getvar` | Yes; the bootloader was entered with `adb reboot bootloader` (the key combination works too, from earlier tests) |
| 3, stock `vbmeta` with verification disabled, from the bootloader | Yes, both slots |
| 4, recovery from the bootloader | Yes |
| 5, Recovery mode from the bootloader menu | Yes |
| 6, Format data in the PerleOS recovery | Yes |
| 7, sideload of the 1.0 package | Yes: accepted, installed to slot B, which became active (adb stopped at 94%) |
| 8, first boot, setup wizard, Wi-Fi, sound, camera, pen, Bluetooth, fingerprint, updates check | Yes |
| Whole sequence from stock S620150 | **Not tested** |

## 5. Updates

PerleOS updates are full A/B packages: each one installs to the slot that is not running, and the tablet switches slot on the next boot. Data is kept. What changed in each release: [release notes](https://github.com/PerleOS/updates/blob/lineage-24.0/j706f_changelog.md).

- **Over the air:** *Settings → System → System updates* checks the PerleOS update feed, downloads a new release and installs it to the other slot; restart when it asks.
- **By hand:** start the recovery (bootloader menu, or *Restart… → Recovery* in the power menu while the tablet is unlocked, once *Advanced restart* is on in *Settings → System → Buttons → Power menu*), choose *Apply update → Apply from ADB*, and `adb sideload` the new package. Do **not** format data.
- **A new Android version** is not installed through *System updates*: its release notes say how to install it by hand.

**Not tested yet** (1.0 is the first release): an install through *System updates*, and an update that writes slot A.

If an update does not boot, go back to the slot that ran the previous PerleOS build. The bootloader is expected to do this by itself after several failed boots (not tested on this tablet). Without waiting, switch slot from the recovery's fastboot mode (*Recovery mode → Advanced → Enter fastboot*), which is the tested way:

```
fastboot getvar current-slot
fastboot set_active <the other slot>
fastboot reboot
```

From the bootloader's fastboot screen the same commands are expected to work, but that has not been tested. Going back to the previous slot is only safe while the new build has not finished a boot: once it has, it may have upgraded data the previous build cannot read.

This applies to updates only. After the first install, the other slot still holds stock Android 11 (§4).

## 6. Going back to stock

The PerleOS system images do not boot on the stock kernel, and the PerleOS `vendor` carries modules built for the PerleOS kernel, so a return to stock writes the whole stock software: `boot`, `dtbo`, `vbmeta`, `vbmeta_system`, `recovery` and all of `super`, followed by a factory reset. The complete way is the full S620150 package with Qualcomm's QFIL tool.

The full Lenovo package rewrites, with its own content, the partition table, the platform firmware of both slots (`xbl`, `abl` and the others) and Lenovo's partitions (`lenovocust`, `lenovoraw`): that is its purpose, unlike the single writes §7 forbids. It leaves out the partitions that hold data unique to your unit.

**In QFIL, never tick "Erase all before download".** It erases partitions that hold the calibration, keys and serial number of your unit (`persist`, `modemst1/2`, `fsg`, `fpinfo` and others), and no package restores them.

PerleOS has not tested a return to stock from a LineageOS 24 based build.

## 7. Never

- Relock the bootloader.
- Flash a stock file from another model (§1) or from another release than S620150.
- Flash every `*.img` of a folder in a loop, or guess a partition from a file name.
- Write or erase, one by one with `fastboot` or `edl`, `persist`, `modemst1`, `modemst2`, `fsg`, `fsc`, `fpinfo`, `devinfo`, `keystore`, `secdata`, `ddr`, `cdt`, `lenovoraw`, `lenovocust`, `frp`, `abl`, `xbl*`, the partition table, or any partition this page does not name.
- Delete the `product` logical partition, as some GSI guides do: the fstab mounts it with no fallback.
- Use the `provision*.xml` files of a stock package: UFS provisioning is done once at the factory.

## 8. Known limitations

- **Play Integrity:** apps that require device integrity (some banking and payment apps) may refuse to run: the bootloader is unlocked and the system is not Google-certified.
- **Vendor security patch level 2021-12-05:** each PerleOS release carries the LineageOS security patches of its date (1.0: 2026-11-01), but the vendor part (Lenovo and Qualcomm drivers, firmware and HALs) comes from Lenovo's S620150 (December 2021), the release PerleOS is built on; later Lenovo releases are not supported (§2). The kernel is built from source by PerleOS.
- **Not tested by PerleOS:** the bootloader unlock (§3), the install from stock (§4), an update through *System updates* or to slot A (§5), the bootloader's automatic fallback, a return to stock (§6), voice calls over Bluetooth, the Sony DualSense controller, braille displays.

Bug reports: [PerleOS issue tracker](https://github.com/PerleOS/issues/issues).
