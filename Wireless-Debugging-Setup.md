# Wireless Debugging Setup and Pairing Guide

Wireless Debugging provides a secure, cable-free Android Debug Bridge (ADB) connection operating over a local Wi-Fi network. Built upon TLS-authenticated pairing introduced in Android 11 (API level 30), Wireless Debugging allows aShellYou to establish ADB shell sessions without requiring a physical USB connection or a tethered workstation.

aShellYou supports two primary operational targets:
- **This Device (Self-Pairing)**: Authorizes and connects an ADB shell locally to the host Android device running aShellYou.
- **Another Device**: Pairs with and remotely controls a secondary Android device or tablet connected to the same local area network.

---

## Technical Prerequisites

Before initiating wireless pairing, ensure the operating environment satisfies the following requirements:

| Component | Minimum Specification | Recommended |
| :--- | :--- | :--- |
| **Android OS** | Android 11 (API level 30) | Android 12 or higher |
| **Network** | Shared 2.4 GHz or 5 GHz Wi-Fi network | Stable Wi-Fi with Client Isolation / AP Isolation disabled |
| **Developer Options** | Enabled in system settings | Enabled with **Wireless debugging** toggled on |
| **Permissions** | Notification permission granted (Android 13+) | Required for background self-pairing notification entry |

> [!NOTE]
> Wireless Debugging requires both devices to reside on the same local subnet and communicate over multicast DNS (mDNS). Public Wi-Fi networks that enforce Client Isolation (such as hotel, airport, or enterprise networks) block direct peer-to-peer communication and prevent discovery.

---

## Step 1: Accessing Wireless Debugging in Android Settings

To configure your device for wireless connections:

1. Open device **Settings**.
2. Navigate to **System** > **Developer options** (or **Additional settings** > **Developer options** depending on OEM).
3. Scroll to the **Debugging** section and toggle **Wireless debugging** to **On**.
4. Confirm the network authorization prompt by selecting **Allow**. Check **Always allow on this network** for seamless future reconnections.

![Wireless Debugging in Developer Options](images/wireless_adb/system_wireless_debugging_location.jpeg)

---

## Step 2: Choosing Your Pairing Target

In aShellYou:
1. Open the main navigation menu and tap **Wireless ADB**.
2. Tap the pairing initiation button. The **Which device to pair?** selection dialog displays two options:
   - **Pair this device**: Select this to run ADB commands locally on the current hardware.
   - **Pair another device**: Select this to manage an external phone, tablet, or Android TV.

![Target Selection Dialog](images/wireless_adb/wireless_pairing_target_dialog.png)

---

## Workflow A: Pairing This Device (Self-Pairing)

Self-pairing allows aShellYou to establish an ADB loopback session on Android 11+ without root privileges or a computer.

### Step-by-Step Procedure

1. **Select Pair this device**: Tap the **Pair this device** button in the target selection dialog.
2. **Review On-Screen Instructions**: The instruction screen outlines the 3-step process. Ensure notification permissions are granted so the input banner can display.

   ![Self-Pairing Instructions Screen](images/wireless_adb/wireless_own_device_instructions.png)

3. **Launch Developer Options**:
   - Tap the **Developer options** button at the bottom of the instruction card.
   - aShellYou immediately dispatches a system notification prompting for the pairing code.
4. **Initiate System Pairing**:
   - In Developer options, tap directly on the **Wireless debugging** text (not just the toggle) to enter the sub-menu.
   - Select **Pair device with pairing code**.

   ![Wireless Debugging Pairing Submenu](images/wireless_adb/system_wireless_debugging_pairing_menu.jpeg)

5. **Examine the 6-Digit Code Dialog**:
   - The operating system displays the **Pair with device** dialog containing a 6-digit **Wi-Fi pairing code** and the dynamic IP address and port (e.g., `192.168.1.105:37841`).

   ![System 6-Digit Pairing Code Dialog](images/wireless_adb/system_six_digit_pairing_code_dialog.jpeg)

6. **Enter Code in the Notification**:
   - Pull down the Android notification shade.
   - Locate the **Wireless debugging service** notification from aShellYou.
   - Type the 6-digit code shown in the dialog and tap the send icon.

   ![System Notification Pairing Input](images/wireless_adb/system_pair_own_device_notification.jpeg)

7. **Establish Connection**:
   - aShellYou exchanges TLS credentials, completes ADB authentication, and saves the device profile.
   - Tap **Go to terminal** to begin executing shell commands.

   ![Own Device Connected Card](images/wireless_adb/wireless_own_device_connected.png)

> [!TIP]
> Once paired, you can enable permanent offline ADB port `5555` via the [TCP/IP Setup Guide](./TCP-IP-Setup-Guide) to eliminate future re-pairing after Wi-Fi reconnects.

---

## Workflow B: Pairing Another Device

To control an external target device (phone, tablet, TV, or emulator), aShellYou provides two pairing methods:

| Method | Best For | Prerequisites |
| :--- | :--- | :--- |
| **QR Code Pairing** | Fastest workflow between phones with working cameras | Target device running Android 11+ with a functioning rear camera |
| **6-Digit Pairing Code** | Devices without rear cameras (Android TV, emulators, tablets) | Target device supporting mDNS service discovery on the local network |

Select **Pair another device** from the target selection dialog to access these methods.

---

### Method 1: QR Code Pairing

1. In aShellYou on the host device, select the **Pair using QR** tab.
2. aShellYou generates and renders a unique cryptographic QR code on the screen.

   ![QR Pair Screen](images/wireless_adb/wireless_other_device_qr.png)

3. On the **target device**:
   - Navigate to **Settings** > **Developer options** > **Wireless debugging**.
   - Tap **Pair device with QR code**.
   - The camera scanner viewfinder opens.

   ![System QR Scanner Viewfinder](images/wireless_adb/system_pair_using_qr_scanner.jpeg)

4. Point the target device's camera at the QR code displayed on the host device.
5. The devices automatically negotiate TLS keys over mDNS and pair.
6. Upon successful authentication, the **Success** dialog displays the target device name and port. Tap **Go to terminal** to start your session.

   ![Connection Success Dialog](images/wireless_adb/wireless_connection_success_dialog.png)

---

### Method 2: 6-Digit Pairing Code (mDNS Discovery)

If either device lacks a camera or prefers manual code validation:

1. On the **target device**:
   - Navigate to **Settings** > **Developer options** > **Wireless debugging**.
   - Tap **Pair device with pairing code**.
   - Note the 6-digit code and the pairing port displayed.
2. In aShellYou on the host device:
   - Navigate to the **Pair using code** tab.
   - aShellYou scans the local network via mDNS and discovers active pairing broadcasts.
   - Tap the discovered device card corresponding to your target.
   - Enter the 6-digit code displayed on the target screen and tap **Pair**.

   ![Discovered Device Card with Active Input](images/wireless_adb/wireless_other_device_code_active.png)

3. Once verified, aShellYou connects to the target's primary ADB service and prompts you to open the terminal.

---

## Managing Saved Devices and Dynamic Ports

Android assigns randomized dynamic ports to the Wireless Debugging daemon each time Wi-Fi disconnects or reboots. aShellYou automatically handles dynamic port discovery and profile management.

![Saved Devices Tab](images/wireless_adb/wireless_saved_devices_tab.png)

### Auto-Reconnection
- When opening aShellYou on an already-paired Wi-Fi network, the app listens for mDNS advertisement beacons from your saved devices and updates their connection ports automatically.
- Tap **Reconnect** on any saved device card to re-establish the ADB session without repeating the pairing handshake.

### Device Management Actions
- **Go to terminal**: Active when the device shows the green **Connected** status badge. Opens the interactive ADB terminal.
- **Disconnect**: Gracefully terminates the active TCP/TLS connection while preserving paired authentication keys.
- **Forget Device**: Long-press any saved device card and confirm the dialog to delete saved TLS certificates and device metadata.

---

## Troubleshooting and Technical Solutions

| Issue | Root Cause | Resolution |
| :--- | :--- | :--- |
| **Notification does not appear during self-pairing** | Notification permissions blocked or OEM aggressive battery killing | 1. Go to **Settings** > **Apps** > **aShellYou** > **Notifications** and enable all notifications.<br/>2. On MIUI/HyperOS, ensure Notification Style is set to **Android** instead of **MIUI** under system notification settings. |
| **Device not found during code discovery** | AP Isolation active on router or mDNS blocked | 1. Ensure both devices are on the exact same Wi-Fi SSID and frequency band (e.g., both on 5 GHz).<br/>2. Check router configuration to verify **Client Isolation / AP Isolation** is disabled.<br/>3. Toggle **Wireless debugging** off and back on in Developer options. |
| **"Connection Refused" after reboot** | Target device assigned a new dynamic port | In Android Developer options, verify that **Wireless debugging** is toggled **On**. Tap **Reconnect** in aShellYou so mDNS can resolve the updated port. |
| **Pairing fails with timeout** | 6-digit code expired | The pairing code dialog expires after approximately 2 minutes. Tap **Cancel** on the target device, generate a fresh code, and enter it immediately in aShellYou. |
| **Connection drops when screen turns off** | OS Wi-Fi power saver suspending background sockets | Set aShellYou battery usage to **Unrestricted** in Android system settings. |
