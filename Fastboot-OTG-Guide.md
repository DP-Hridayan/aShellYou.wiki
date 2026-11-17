>[!NOTE]
>
>Fastboot over OTG provides driverless, low-level bootloader communication between two Android devices over a physical USB cable, enabling hardware diagnostics, partition flashing, and reboot routing without a computer.

<br/>

# Fastboot over OTG Operations Guide

The Fastboot over OTG feature in aShellYou establishes a direct, driverless communication bridge between two mobile devices running the Fastboot USB protocol. Operating below the Android operating system level, Fastboot communicates directly with the target device's bootloader firmware or userspace `fastbootd` daemon over raw USB bulk endpoints.

This capability allows developers, technicians, and system enthusiasts to inspect device hardware, flash system partitions, read OEM parameters, and perform system recovery entirely in mobile environments.

<br/>

## Protocol Architecture and Operating Modes

Understanding the architectural distinction between standard ADB and Fastboot:

| Layer / Attribute | Android Debug Bridge (ADB) | Fastboot (Bootloader) | Userspace Fastboot (`fastbootd`) |
| :--- | :--- | :--- | :--- |
| **Execution Context** | Android OS user-space (`adbd`) | Low-level device bootloader (ABOOT / XBL) | Recovery / Dynamic Partitions daemon |
| **Transport** | USB bulk transfer (ADB class) or Wi-Fi | Raw USB bulk transfer (Fastboot class `0xff`) | USB bulk transfer within recovery kernel |
| **Filesystem Access** | High-level virtual filesystem (`/system`, `/data`) | Raw partition blocks (by partition name) | Dynamic partitions (`system`, `vendor`, `product`) |
| **State Persistence** | Managed by Android OS user sessions | Stateless, hardware register execution | Transient recovery environment |

<br/>

## Hardware Requirements and Cable Roles

Fastboot over OTG requires strict adherence to physical USB role configurations:

1. **Host Device (Controller):**
   - The device running **aShellYou**.
   - Must support **USB Host Mode** (standard on almost all modern Android devices).
   - Supplies bus power and controls communication.

2. **Target Device (Client):**
   - The device to be diagnosed or flashed.
   - Must be booted into **Bootloader / Fastboot Mode** (or **Fastbootd Mode**).
   - Does not require USB Debugging to be enabled in Android settings (Fastboot operates outside the OS).

3. **Cabling:**
   - **Type-C to Type-C Cable:** Recommended for modern devices.
   - **OTG Adapter:** When using an adapter, plug the adapter directly into the **Host device**, never the Target.

<br/>

## Connection Workflow and Hardware Detection

### Step 1: Boot Target Device into Fastboot Mode

Use one of the following methods to place the Target device into Fastboot mode:

* **Physical Key Combination:** Power off the Target device. Hold **Power + Volume Down** simultaneously until the bootloader screen appears.
* **ADB Command (if OS is active):** Execute `adb reboot bootloader` or `adb reboot fastboot`.
* **aShellYou One-Tap Shortcut:** If the Target device is already connected to aShellYou via OTG in ADB mode, open Fastboot from the navigation drawer. The connection dialog will automatically offer a **Boot into fastboot** button to reboot the Target without touching physical hardware buttons.

<br/>

### Step 2: Connect Cable and Claim USB Interface

1. **Connect Devices:**
   - Plug the OTG cable between the Host and Target devices.

2. **Grant USB Host Permission:**
   - Android on the Host device detects the Fastboot peripheral and displays a hardware access prompt.
   - Check **Always open aShellYou when this USB device is connected** and tap **OK**.

3. **Automatic Scanning:**
   - aShellYou claims the USB interface and polls the bootloader descriptor tables.

<br/>

<div align="center">

| Fastboot Device Scanner | Target Detected and Ready |
| :---: | :---: |
| <img src="images/fastboot/fastboot_device_waiting_dialog.png" width="280" alt="Fastboot Device Waiting Dialog" /> | <img src="images/fastboot/fastboot_device_connected_dialog.png" width="280" alt="Fastboot Device Connected Dialog" /> |
| *Hardware polling with one-tap ADB boot transition* | *Fastboot endpoint identified with one-tap session start* |

</div>

<br/>

## Fastboot Dashboard Capabilities

Once the connection is established, aShellYou displays the Fastboot dashboard, aggregating hardware telemetry and providing quick recovery tools:

<br/>

<div align="center">
  <img src="images/fastboot/fastboot_dashboard_connected.png" width="300" alt="Fastboot Dashboard Connected" />
  <br/>
  <em>Fastboot hardware dashboard showing expanded telemetry, dual-slot state, and quick recovery tools</em>
</div>

<br/>

### 1. Connected Device Telemetry Card
Queries and displays critical low-level hardware identifiers:
- **Product & Codename:** Board identifier reported by bootloader (e.g., `husky`).
- **Battery Level:** Current battery capacity reported by the hardware fuel-gauge IC (e.g., `84%`).
- **Serial Number:** Unique hardware serial number reported by the bootloader (`24011FDEE00000`).
- **Variant:** Hardware variant and SKU configuration (`husky-row-user`).
- **Bootloader Version:** Firmware build governing the boot partition table (`husky-14.0-10921345`).
- **Baseband Version:** Radio modem firmware build (`g5300g-231215-240105-B-11295245`).
- **Security Patch Level:** Platform patch level verified in boot integrity registers (`2024-05-05`).

<br/>

### 2. Dual-Slot (A/B) Status Indicator
Modern Android devices employ Seamless System Updates (A/B partitioning):
- The **Active Slots** card highlights the currently active boot slot (**Slot A** or **Slot B**).
- Assists in identifying whether updates or kernel images should target partition `_a` or `_b`.

<br/>

### 3. Bootloader Unlock Status Indicator
- Displays whether the device has an **Unlocked** bootloader allowing custom flash operations, or is **Locked** by OEM security policies.

<br/>

## Quick Tools and Diagnostic Utilities

The Quick Tools grid on the dashboard exposes four essential recovery workflows:

<br/>

<div align="center">

| Visual Partition Flasher | Target Reboot Routing |
| :---: | :---: |
| <img src="images/fastboot/fastboot_flash_partition_dialog.png" width="280" alt="Fastboot Flash Partition Bottom Sheet" /> | <img src="images/fastboot/fastboot_reboot_options_dialog.png" width="280" alt="Fastboot Reboot Options Dialog" /> |
| *Visual firmware flasher with Slide-to-Confirm safety guard* | *Modal reboot routing to System, Recovery, Bootloader, or fastbootd* |

</div>

<br/>

### 1. Visual Partition Flasher (`FLASH`)
The built-in partition flasher simplifies firmware installation without manual command typing:
- **Partition Selection:** Select from common targets (`boot`, `init_boot`, `vendor_boot`, `recovery`, `dtbo`, `vbmeta`) or enter a custom partition name.
- **File Chooser:** Browse and select raw `.img` or `.bin` files directly from Host storage.
- **Safety Risk Assessment:** Validates partition targeting against system integrity tables.
- **Slide-to-Confirm Guard:** Requires an intentional slide gesture to execute flashing, preventing accidental touch triggers.

<br/>

### 2. Variable Inspector (`GET VARIABLES`)
Inspects all public and vendor OEM variables exposed by the bootloader:
- Corresponds to `fastboot getvar all`.
- Includes in-app text search to filter specific parameters (such as `max-download-size`, `unlocked`, `slot-count`, `has-slot`).

<br/>

### 3. Factory Reset and Data Eraser (`WIPE DATA`)
Provides clean block erasure for troubleshooting bootloops:
- **Wipe Userdata:** Formats the user data partition to factory default state.
- **Wipe Cache:** Clears legacy cache partitions if supported by the hardware.

<br/>

### 4. Reboot Destinations (`REBOOT OPTIONS`)
Provides controlled reboots to specific device execution environments:
- **System:** Reboots device into standard Android OS.
- **Recovery:** Reboots into stock or custom recovery (TWRP, OrangeFox).
- **Bootloader:** Soft-restarts back into the primary bootloader interface.
- **Fastbootd:** Transitions into userspace Fastboot mode for managing dynamic logical partitions (`system`, `vendor`, `product`).

<br/>

>[!WARNING]
>
>Flashing partitions or wiping data carries inherent risks. Ensure that the battery level is above 30% and that firmware images match the exact device model and hardware revision before flashing.

<br/>

## Interactive Fastboot Console

Switching to the **Console** tab provides a real-time, monospace terminal interface for executing custom Fastboot commands.

<br/>

<div align="center">
  <img src="images/fastboot/fastboot_console_tab.png" width="300" alt="Fastboot Console Tab" />
  <br/>
  <em>Monospace terminal executing fastboot getvar queries and direct commands</em>
</div>

<br/>

Common commands include:

```bash
# Verify attached fastboot devices
fastboot devices

# Query specific bootloader variables
fastboot getvar product
fastboot getvar unlocked
fastboot getvar current-slot

# Switch active boot slot (A/B devices)
fastboot --set-active=a
fastboot --set-active=b

# Flash custom kernel or recovery image
fastboot flash boot magisk_patched.img

# Reboot directly to system
fastboot reboot
```

<br/>

## Troubleshooting Matrix

| Symptom | Probable Cause | Corrective Action |
| :--- | :--- | :--- |
| **"Waiting for device" dialog does not detect Target** | Target device is not in Fastboot mode, or cable role inverted | 1. Ensure Target displays the bootloader screen with green/red "Fastboot Mode" text.<br/>2. If using an OTG adapter, verify it is connected to the **Host** device.<br/>3. Re-plug the USB cable to trigger Android USB permission re-negotiation. |
| **Fastboot command fails with `FAILED (remote: 'Partition not found')`** | Partition naming mismatch or logical partition in primary bootloader | If attempting to flash `system` or `vendor` on Android 10+, reboot to **Fastbootd** mode (`fastboot reboot fastboot`) where dynamic partitions reside. |
| **`FAILED (remote: 'Flashing is not allowed in Lock State')`** | Bootloader is locked by OEM | Unlock the bootloader via OEM settings and instructions specific to your device model before attempting partition modifications. |
| **Device disconnects during large image flashing** | USB voltage drop on Host port or aggressive OS battery saver | Use a high-quality shielded Type-C cable and ensure Host device battery is sufficiently charged. Disable battery optimizations for aShellYou. |
| **Target device reboots to blank screen** | Incompatible kernel or corrupted boot image flashed | Reboot to bootloader holding **Power + Volume Down** and restore the stock `boot.img` or switch to the alternative inactive slot. |

<br/>

## Related Documentation

* [USB OTG ADB Setup Guide](./OTG-ADB-Setup-Guide)
* [Local ADB Setup Guide](./Local-ADB-Guide)
* [Wireless Debugging Setup Guide](./Wireless-Debugging-Setup)
* [Frequently Asked Questions](./FAQs)
