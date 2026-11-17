# Local ADB Setup and Usage Guide

aShellYou provides local command execution directly on the host Android device where the application is installed. Unlike remote connection modes (USB OTG or Wireless Debugging to external hardware), Local ADB executes commands directly on the host system without requiring an external workstation or secondary mobile device.

To support various device environments, rooting frameworks, and privilege levels, aShellYou provides four distinct local execution tiers.

---

## Architecture and Execution Tiers

The following table summarizes the execution tiers available in Local ADB:

| Mode | Privilege Level | Prerequisites | Offline Capable | Lifecycle & Persistence | Typical Use Cases |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Basic Shell** | Application sandbox UID (`u0_a...`) | None | Yes | Persistent across reboots | Standard POSIX commands (`ls`, `ps`, `cat`, `df`) within application read constraints. |
| **Shizuku** | Android Debug Bridge system UID (`shell`, UID 2000) | Shizuku service active | Yes | Service resets on reboot | Package management (`pm grant`, `pm disable`), system property queries, system permission configuration (`appops`). Recommended for unrooted devices. |
| **Root** | Superuser UID (`root`, UID 0) | Rooted device (Magisk, KernelSU, APatch) | Yes | Persistent across reboots | Unrestricted filesystem operations, kernel parameter tuning, partition management, deep system modifications. |
| **TCP/IP** | Android Debug Bridge system UID (`shell`, UID 2000) | Android 11+; port 5555 opened | Yes (once opened) | Port closes on reboot | Full ADB system shell without requiring background third-party applications like Shizuku. |

---

## Accessing and Configuring Working Modes

To switch between working modes:

1. Open **aShellYou** and select **Local ADB** from the main menu.
2. From the terminal screen, swipe inward from the left screen edge or tap the navigation menu icon in the top app bar to reveal the side drawer.
3. Locate the **Local ADB mode** card directly below the connected device header card.
4. Tap the card header to expand the options list.
5. Select the execution mode suited to your task (**Basic shell**, **Shizuku**, **Root**, or **TCP/IP**).

| Side Drawer Menu | Mode Selection Card |
| :---: | :---: |
| ![Local ADB Navigation Drawer](images/local_adb/local_adb_drawer_overview.png) | ![Local ADB Working Modes](images/local_adb/local_adb_modes_card.png) |

The selected mode applies immediately to all subsequent terminal commands.

---

## Working Mode Specifications

### 1. Basic Shell

Basic Shell executes commands within the isolated Android sandbox assigned to the aShellYou application process.

* **Privilege Level**: Standard unprivileged application process.
* **Capabilities**: Can read non-sensitive public storage, inspect running processes permitted by SELinux, and execute built-in Toybox shell commands.
* **Limitations**: Cannot access `/data/data/` directories of other packages, cannot modify system properties, and cannot run privileged package manager commands (`pm disable`, `pm uninstall`).
* **Recommended Usage**: Basic diagnostics, checking filesystem storage stats, viewing non-sensitive system files, or executing self-contained scripts.

> [!NOTE]
> Attempting to execute commands requiring system or root privileges in Basic Shell results in a `Permission denied` error (exit code 13).

---

### 2. Shizuku Mode

Shizuku utilizes an Android system service started via ADB or root to grant third-party applications elevated `shell` UID permissions through a Binder IPC (Inter-Process Communication) interface.

* **Privilege Level**: Android Debug Bridge system permissions (`shell`, UID 2000).
* **Setup Process**:
  1. Install the official Shizuku application from Google Play or GitHub.
  2. Launch Shizuku and initiate the service via Wireless Debugging (Android 11+) or via a single workstation ADB command.
  3. When prompted in aShellYou, authorize access to the Shizuku service.
* **Persistence**: The Shizuku service runs in memory and terminates when the Android device reboots. You must restart the Shizuku service after each system reboot.

> [!TIP]
> For step-by-step instructions on initializing Shizuku without root access, refer to the [Shizuku Setup Guide](./Shizuku-Setup).

---

### 3. Root Mode

Root Mode executes commands by spawning an interactive or non-interactive `su` binary shell session.

* **Privilege Level**: Unrestricted superuser access (`UID 0`).
* **Setup Process**:
  1. Ensure your device is rooted using a modern root solution (Magisk, KernelSU, or APatch).
  2. When aShellYou requests superuser access, select **Grant** or **Always Allow** in your root manager prompt.
* **Persistence**: Root authorization persists across system reboots according to your root manager configuration.

> [!CAUTION]
> Root execution bypasses all Android sandbox and permission restrictions. Verify commands thoroughly before execution to prevent system instability or data corruption.

---

## Local TCP/IP Mode Deep Dive

Local TCP/IP Mode establishes an internal loopback network connection (`127.0.0.1:5555`) to the device's local Android Debug Bridge daemon (`adbd`).

### How It Works

1. The Android OS runs a background daemon (`adbd`). By default, `adbd` only listens to USB or Unix domain sockets.
2. When configured to listen over TCP/IP, `adbd` binds to a local network port (standard port: `5555`).
3. aShellYou connects to `127.0.0.1:5555` directly on the device.
4. Once port 5555 is open, **neither Wi-Fi nor a USB connection is required** to execute commands. Local TCP/IP functions completely offline until the device reboots.

### Prerequisites

Before using Local TCP/IP, the following system settings must be enabled:
* **Developer Options**: `Settings > System > Developer options` must be toggled on.
* **USB Debugging**: `Settings > System > Developer options > USB debugging` must be enabled.

If either setting is disabled, aShellYou displays a prompt with a direct shortcut to open Android Developer Settings.

---

## Methods to Enable TCP/IP Mode

Because opening `adbd` on port 5555 requires an initial privileged handshake, you can enable it using any of the four methods below.

### Method 1: Automatic In-App Activation via Wireless Debugging (Android 11+)

This is the recommended method for unrooted devices running Android 11 or newer, as it requires no computer or physical cables.

1. Open **aShellYou**, expand the side drawer, and select **TCP/IP** mode.
2. If port 5555 is not currently listening, aShellYou automatically intercepts the request and displays the **TCP Mode Not Available** dialog.
3. Tap **Use wireless debugging** in the dialog.
4. aShellYou directs you to the on-device pairing interface.
5. In your device's **Wireless debugging** settings, tap **Pair device with pairing code**.
6. Enter the 6-digit pairing code shown on your screen into the aShellYou notification.
7. Once paired, aShellYou automatically issues the command to open TCP port 5555.
8. A **Success** confirmation dialog appears, confirming that port 5555 is active.
9. Tap **Go to terminal**. You can now use Local ADB in TCP/IP mode without Wi-Fi or USB until the next reboot.

| TCP Mode Not Available Dialog | In-App Success Confirmation |
| :---: | :---: |
| ![TCP Mode Not Available](images/local_adb/tcpip_unavailable_dialog.png) | ![TCP/IP Mode Enabled](images/local_adb/tcpip_enabled_dialog.png) |

---

### Method 2: One-Time Computer Setup via USB ADB

If your device is running Android 10 or older, or if you prefer using a computer:

1. Connect your Android device to a computer using a USB cable.
2. Ensure USB Debugging is authorized on the device.
3. On your computer terminal or command prompt, execute:
   ```bash
   adb tcpip 5555
   ```
4. Verify the terminal outputs:
   ```text
   restarting in TCP mode port: 5555
   ```
5. Disconnect the USB cable from your computer.
6. Open **aShellYou**, select **Local ADB > TCP/IP**, and begin executing commands.

---

### Method 3: Direct On-Device Activation via Root

If your device is rooted, you can open TCP port 5555 directly on the device without a computer or Wireless Debugging:

1. In aShellYou, select **Local ADB** and switch the mode to **Root**.
2. Run the following command:
   ```bash
   setprop service.adb.tcp.port 5555 && stop adbd && start adbd
   ```
3. Once the daemon restarts, switch the Local ADB mode to **TCP/IP**.
4. Commands now execute through the TCP loopback interface.

---

### Method 4: Direct Activation via Shizuku

If Shizuku is already running on your device:

1. In aShellYou, select **Local ADB** and switch the mode to **Shizuku**.
2. Run the command:
   ```bash
   adb tcpip 5555
   ```
3. Once executed, switch the Local ADB mode to **TCP/IP**.

---

## Troubleshooting Matrix

| Issue / Error | Probable Cause | Corrective Action |
| :--- | :--- | :--- |
| `Permission denied` (Exit code 13) | Current command requires `shell` or `root` UID, but **Basic shell** is active. | Switch mode to **Shizuku**, **TCP/IP**, or **Root**. |
| `TCP Mode Not Available` dialog appears | System property `service.adb.tcp.port` is unset (port 5555 closed). | Tap **Use wireless debugging** in the dialog to automate activation, or run `adb tcpip 5555` via PC. |
| `Connection refused (111)` on `127.0.0.1:5555` | The `adbd` service terminated or reverted to USB mode following a device reboot. | Re-enable port 5555 using Method 1 (Wireless Debugging) or Method 2 (PC). |
| `Shizuku service is not running` | The Shizuku background process terminated or was cleared by battery management. | Open the Shizuku app, restart the service, and return to aShellYou. |
| `USB Debugging Off` prompt | Android Developer Settings has USB Debugging toggled off. | Tap the action button on the dialog to open Android Developer Options and toggle **USB debugging** on. |
