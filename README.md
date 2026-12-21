# WonderBoyZero

A lightweight, dedicated retro-emulation build running **AcidBottle's Amiga 1200 port of Wonder Boy** on a **Raspberry Pi Zero 2 W** using **Recalbox 10.1.2** and legally licensed **Cloanto Kickstart 3.1** firmware.

---

## Hardware Bill of Materials

* **Board.** Raspberry Pi Zero 2 W.
* **Storage.** 16 GB+ microSD card.
* **Power Supply.** 5V 2.5A micro-USB power supply.
* **Display.** HDMI monitor + mini-HDMI to HDMI cable *(connect to the mini-HDMI port closest to the `PWR IN` port)*.
* **Input.** Standard USB keyboard + micro-USB OTG adapter *(connect to the middle micro-USB data port)*.

---

## Software & Assets

* **Operating System.** [Recalbox](https://recalbox.com) (v10.1.2 for Raspberry Pi Zero 2).
* **Emulator Core.** `libretro/uae4arm` (Amiga AGA / Amiga 1200).
* **Game Disk Image.** [Wonderboy by AcidBottle](https://itch.io) (`wonderboy_final_v1_2_1.adf` — built with Scorpion Engine Gold Edition).
* **System Firmware.** Cloanto Amiga 1200 Kickstart v3.1 (rev 40.068, 512 KB) + `rom.key`.

> **Copyright Note:** This repository contains documentation and setup notes only. Do not commit copyrighted Kickstart ROMs (`kick40068.A1200`), decryption keys (`rom.key`), or third-party `.adf` game files.

---

## Legally Obtaining Kickstart 3.1 on Windows (Without an Android Phone)

Cloanto's **Amiga Forever Essentials** (~\$1.99 on Google Play) provides a legal, low-cost license for the standard 512 KB Kickstart 3.1 (A1200) `.rom` file. If you are setting up from a Windows laptop without an Android device:

1. **Install BlueStacks 5:** Download and install standard [BlueStacks 5](https://bluestacks.com) (avoid the stripped-down BlueStacks Desktop Android 16 Beta client, which lacks Multi-Instance Manager).
2. **Create a Nougat 32-bit Instance:**
   * Open **BlueStacks Multi-Instance Manager** from the sidebar or Windows Start Menu.
   * Click **+ Instance** > **Fresh instance** > select **Nougat 32-bit (Android 7)** with 2 CPU cores and 2 GB RAM, then start the instance. *(Google Play blocks Amiga Forever Essentials on Android 11+ due to legacy target SDK rules.)*
3. **Purchase & Grant Storage Permission:**
   * Sign into your Google account in the Play Store inside the Nougat 32-bit instance, search for **Amiga Forever Essentials**, and complete the purchase.
   * Before launching, open **System Apps > Settings > Apps > Amiga Forever Essentials > Permissions** and toggle **Storage** **ON**.
   * Open **Amiga Forever Essentials** from the Play Store and tap **YES, COPY THEM** to extract the ROMs onto virtual storage.
4. **Export to Windows:**
   * Open **System Apps > Media Manager > Explore > Android > data > com.cloanto.amigaforever.essentials > files > rom**.
   * Export **`amiga-os-310-a1200.rom`** (512 KB) and **`rom.key`** to your Windows Desktop.

---

## microSD Card File Structure

Insert the flashed Recalbox microSD card into your Windows PC (`SHARE` partition, e.g., `E:\`) and place the files in the exact paths below:

```text
E:\
├── bios\
│   └── amiga\
│       └── bios\
│           ├── kick40068.A1200   <-- Renamed from amiga-os-310-a1200.rom (remove .rom extension)
│           └── rom.key           <-- Required if the exported ROM is Cloanto-encrypted
└── roms\
    └── amiga1200\
        └── wonderboy_final_v1_2_1.adf
```

* **Critical Naming Detail.** Ensure Windows File Explorer does not leave a hidden `.rom` extension on `kick40068.A1200`.
* **Why `rom.key` is included.** `libretro/uae4arm` may display a startup warning pop-up because its hash check expects an unencrypted dump, but having `rom.key` in the same folder allows `uae4arm` to decrypt and boot the ROM on the fly.

---

## Controls & Keyboard Mapping (Recalbox 10.1)

In Recalbox 10.1 on a keyboard-only setup, menu navigation keys differ from in-game RetroArch bindings:

### Recalbox Menu Controls
* **Navigate Carousel / Lists.** `Arrow Keys`.
* **Select / Confirm.** `A`.
* **Back.** `S`.
* **Open Main Menu (`START`).** `Enter`.

### In-Game Controls (`libretro/uae4arm`)
* **Start Game / Throw Stone Axe / Sprint (hold).** `Z` *(mapped to RetroPad `B` = Amiga Port 2 Joystick Fire 1)*.
* **Move Left / Right.** `Left Arrow` / `Right Arrow`.
* **Jump.** `Up Arrow` *(or `X`)*.
* **Open RetroArch Quick Menu.** `F12 + Z` *(or `F1`)*.
* **Exit Game to Recalbox.** `Esc` *(or `F12 + Enter`)*.

### Gameplay & Troubleshooting Notes
* **Starting Weapon.** Wonder Boy spawns unarmed at the beginning of Area 1-1 (`Z` only sprints). Crack open the first **giant spotted egg** by walking into or jumping on it to equip the **stone axe** before `Z` will throw projectiles.
* **Avoid `Enter` In-Game.** In `libretro/uae4arm`, pressing `Enter` toggles **Mouse Emulation Mode**, which temporarily disables directional joystick movement until toggled off again.
* **Emulator Core Selection.** `libretro/uae4arm` boots the `.adf` image in seconds and runs at full speed on the Raspberry Pi Zero 2 W. (`libretro/puae` works too, but defaults to cycle-accurate 1x floppy drive read speeds unless **Floppy Speed** is set to **Turbo** in Core Options.)

---

## Safe Shutdown Procedure

To prevent microSD card corruption, always shut down cleanly before disconnecting power:

1. Press **`Esc`** (or **`F12 + Enter`**) to exit the game back to Recalbox.
2. Press **`Enter`** (`START`) to open the Main Menu.
3. Select **QUIT > SHUTDOWN SYSTEM > YES**.
4. Wait 10–15 seconds until the monitor goes black and the Pi Zero 2 W's green ACT LED stops blinking before unplugging the 5V micro-USB power supply.

---

## Credits & Acknowledgments

* **Build & Documentation Author.** [Christina Austin](https://github.com/cnaustin) (`@cnaustin`).
* **Amiga Port Developer.** [AcidBottle](https://itch.io) — creator of the Amiga 1200 Wonder Boy port (`wonderboy_final_v1_2_1.adf`).
* **Game Engine.** [Scorpion Engine](https://github.com) by Erik Hogan (`earok`).
* **Original Arcade Game.** *Wonder Boy* (1986), originally developed by Escape (Westone) and published by Sega.
* **Kickstart Firmware.** [Cloanto](https://amigaforever.com) — official copyright holder and licensor of Commodore Amiga Kickstart ROMs via *Amiga Forever Essentials*.
* **Emulation Platform.** [Recalbox](https://recalbox.com) team and the [libretro/uae4arm](https://github.com) contributors.

---

## Revision History

| Version | Date | Author | Summary of Changes |
| :--- | :--- | :--- | :--- |
| **1.0.0** | 2026-12-21 | [Christina Austin](https://github.com/cnaustin) | Initial build and documentation: configured Raspberry Pi Zero 2 W with Recalbox 10.1.2, extracted licensed Cloanto Kickstart 3.1 (`kick40068.A1200` + `rom.key`) via BlueStacks 5 (Nougat 32-bit), verified `libretro/uae4arm` playback for `wonderboy_final_v1_2_1.adf`, and documented USB keyboard mappings and safe shutdown steps. |
