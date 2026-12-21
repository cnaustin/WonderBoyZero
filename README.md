# WonderBoyZero

A lightweight, dedicated retro-emulation build running **AcidBottle's Amiga 1200 port of Wonder Boy** on a **Raspberry Pi Zero 2 W** using **Recalbox 10.1.2** and legally licensed **Cloanto Kickstart 3.1** firmware.

---

## Build Overview & Gallery

| Raspberry Pi Zero 2 W Wiring | Recalbox Amiga 1200 Carousel | Wonder Boy Area 1-1 Action |
| :---: | :---: | :---: |
| ![Hardware Wiring Close-Up](photos/00-hardware-wiring.jpg) | ![Hardware Setup and Carousel](photos/01-hardware-setup.jpg) | ![Wonder Boy Gameplay](photos/09-gameplay-axe.jpg) |

---

## Hardware Bill of Materials

* **Board.** Raspberry Pi Zero 2 W.
* **Storage.** 16 GB+ microSD card (128 GB microSD shown in build).
* **Power Supply.** 5V 2.5A micro-USB power supply.
* **Display.** Portable HDMI monitor + mini-HDMI to HDMI cable *(connected to the mini-HDMI port closest to the `PWR IN` port)*.
* **Input.** Standard USB keyboard + micro-USB OTG hub/adapter *(connected to the middle micro-USB data port)*.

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

## Step-by-Step Recalbox Configuration Walkthrough

### 1. Hardware Wiring & System Carousel
Connect the 5V micro-USB power supply to `PWR IN`, the micro-USB OTG hub with your USB keyboard to the middle `USB` data port, and the mini-HDMI cable to the `HDMI` port. Once Recalbox 10.1.2 boots, navigate the system carousel to **Commodore AMIGA 1200** (`1 GAME AVAILABLE`).

| Overhead Board & Port Connections | Full Desk Setup & Amiga 1200 Carousel |
| :---: | :---: |
| ![Hardware Wiring Close-Up](photos/00-hardware-wiring.jpg) | ![Hardware Setup and Amiga 1200 Carousel](photos/01-hardware-setup.jpg) |

### 2. Verifying Core & Controller Settings
Press **`Enter`** (`START`) to open the Recalbox Main Menu. On a keyboard-only setup, Recalbox handles keyboard mappings directly through RetroArch rather than pairing a gamepad in **CONTROLLER SETTINGS**.

| Main Menu: Controller Settings | Main Menu: Advanced Settings |
| :---: | :---: |
| ![Controller Settings](photos/02-main-menu-controller.jpg) | ![Advanced Settings](photos/03-main-menu-advanced.jpg) |

Open **ADVANCED SETTINGS > ADVANCED EMULATOR CONFIGURATION** and select **AMIGA AGA** to confirm the emulator is set to **`LIBRETRO UAE4ARM (DEFAULT)`**, which boots `.adf` images quickly at full speed on the Raspberry Pi Zero 2 W.

| Advanced Emulator Configuration | Amiga AGA Core Selection | Amiga AGA Settings (`LIBRETRO UAE4ARM`) |
| :---: | :---: | :---: |
| ![Advanced Emulator Configuration](photos/04-advanced-emulator-config.jpg) | ![Amiga AGA System List](photos/05-amiga-aga-list.jpg) | ![Amiga AGA Core Settings](photos/06-amiga-aga-settings.jpg) |

### 3. Launching & Playing Wonder Boy
Return to **Commodore AMIGA 1200**, select **`wonderboy_final_v1_2_1`**, and press **`A`** to launch. Once the **Wonder Boy** title screen appears, press **`Z`** to begin Area 1-1. Crack open the first giant spotted egg to equip your **stone axe**, then tap **`Z`** to throw axes at snails and enemies ahead.

| Title Screen | Area 1-1 Start | Throwing the Stone Axe |
| :---: | :---: | :---: |
| ![Wonder Boy Title Screen](photos/07-title-screen.jpg) | ![Wonder Boy Area 1-1 Start](photos/08-gameplay-start.jpg) | ![Wonder Boy Throwing Axe](photos/09-gameplay-axe.jpg) |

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

---

## Safe Shutdown Procedure

To prevent microSD card corruption, always shut down cleanly before disconnecting power:

1. Press **`Esc`** (or **`F12 + Enter`**) to exit the game back to Recalbox.
2. Press **`Enter`** (`START`) to open the Main Menu and highlight **QUIT**.
3. Highlight **SHUTDOWN RECALBOX** and press **`A`** (confirm **YES** if prompted).
4. Wait 10–15 seconds until the monitor goes black and the Pi Zero 2 W's green ACT LED stops blinking before unplugging the 5V micro-USB power supply.

| Main Menu: Quit | Confirm Shutdown Recalbox |
| :---: | :---: |
| ![Recalbox Main Menu Quit](photos/10-safe-shutdown.jpg) | ![Shutdown Recalbox Confirmation](photos/11-shutdown-confirm.jpg) |

---

## License

This project's documentation and build notes are licensed under the [MIT License](LICENSE). Third-party software, firmware, and game assets remain the property of their respective copyright holders.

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
| **1.2.0** | 2026-12-21 | [Christina Austin](https://github.com/cnaustin) | Added overhead Raspberry Pi Zero 2 W wiring photo (`00-hardware-wiring.jpg`) and `SHUTDOWN RECALBOX` confirmation screenshot (`11-shutdown-confirm.jpg`) to complete the 12-photo visual walkthrough. |
| **1.1.0** | 2026-12-21 | [Christina Austin](https://github.com/cnaustin) | Added 10-photo visual setup, configuration, gameplay, and shutdown gallery in `photos/` and added the MIT `LICENSE` file. |
| **1.0.0** | 2026-12-21 | [Christina Austin](https://github.com/cnaustin) | Initial build and documentation: configured Raspberry Pi Zero 2 W with Recalbox 10.1.2, extracted licensed Cloanto Kickstart 3.1 (`kick40068.A1200` + `rom.key`) via BlueStacks 5 (Nougat 32-bit), verified `libretro/uae4arm` playback for `wonderboy_final_v1_2_1.adf`, and documented USB keyboard mappings and safe shutdown steps. |
