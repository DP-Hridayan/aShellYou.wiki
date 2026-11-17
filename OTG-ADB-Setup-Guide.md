# USB OTG ADB Setup and Usage Guide

USB On-The-Go (OTG) ADB enables direct, physical device-to-device debugging between two Android devices. Using a physical USB connection, the Android device running aShellYou acts as a hardware USB Host, communicating directly with the target Android device operating in USB accessory (peripheral) mode.

OTG ADB delivers maximum transfer bandwidth, zero latency, and complete independence from local Wi-Fi networks or external computer workstations.

---

## Architecture and Device Roles

In an OTG ADB session, the two connected devices perform distinct roles:

| Role | Designation | Operating Requirements | Responsibilities |
| :--- | :--- | :--- | :--- |
| **Host Device** | Controller | Runs aShellYou; supports USB Host mode (`android.hardware.usb.host`) | Enumerates the USB bus, manages cryptographic key generation, and sends ADB protocol packets. |
| **Target Device** | Controlled Endpoint | Android device with **USB Debugging** enabled | Runs the system `adbd` daemon and executes received shell commands. |

> [!NOTE]
> Unlike Wireless Debugging, OTG ADB does not require pairing codes or shared Wi-Fi networks. It relies on standard Android USB Host permissions on the Host device and RSA key fingerprint authorization on the Target device.

---

## Hardware Requirements and Cable Topologies

Proper hardware cabling is essential for USB OTG negotiation. The Host device must be explicitly signaled to enter USB Host mode.

### Connection Topologies

1. **Type-C to Type-C Cable**:
   - Modern Android devices negotiate Host and Peripheral roles automatically via USB Power Delivery (USB-PD) CC (Configuration Channel) pins.
   - If the Target device begins charging the Host or fails to enumerate, reverse the cable ends or adjust the **USB controlled by** setting in Android system notification settings.

2. **USB-A OTG Adapter with Standard USB-A to Type-C / Micro-USB Cable**:
   - The OTG adapter (with the 5-pin ID pin grounded) **must be plugged directly into the Host device** (running aShellYou).
   - The standard cable connector must be plugged into the Target device. Plugging the OTG adapter into the Target device will prevent the Host from enumerating the peripheral.

```
[ Host Device (aShellYou) ] <--- [ OTG Adapter ] <====== [ Standard Cable ] ===> [ Target Device (Peripheral) ]
```

---

## Target Device Preparation

Before connecting the hardware, prepare the Target device:

1. Open **Settings** on the target device.
2. Navigate to **System** > **Developer options** (or **Additional settings** > **Developer options**).
3. Scroll to the **Debugging** section and enable **USB debugging**.
4. Set **Default USB configuration** to **No data transfer** (or **Charging only**). This ensures that the device exposes the ADB interface immediately upon cable connection.

> [!IMPORTANT]
> On devices running Xiaomi HyperOS or MIUI, you must also toggle **USB debugging (Security settings)** to allow permission grants, app installations, and simulated touch input. This requires an active SIM card and Xiaomi account authorization.

---

## Step-by-Step Connection Workflow

### Step 1: Connect Devices and Grant Host USB Permission

1. Plug the OTG cable between the Host device and the Target device.
2. On the **Host device**, Android detects the incoming USB peripheral and displays the system USB permission prompt:
   - Check the box **Always open aShellYou when this USB device is connected**.
   - Tap **OK**.

![Host USB Permission Prompt](images/otg_adb/system_host_usb_permission_dialog.png)

---

### Step 2: In-App Detection and State Handshake

1. Open **aShellYou** on the Host device and select **OTG** from the navigation drawer.
2. If the connection is being initialized, aShellYou displays the **Waiting for device** status dialog while scanning the USB bus:

![Waiting for Device Dialog](images/otg_adb/otg_waiting_for_device_dialog.png)

3. Once the USB interface is claimed, the dialog updates to **Device connected**, displaying the detected target hardware model.
4. Tap **Start** to open the communication channel.

![Device Connected Dialog](images/otg_adb/otg_device_connected_dialog.png)

---

### Step 3: Authorize RSA Key Fingerprint on Target Device

1. Unlock the **Target device** screen.
2. The operating system displays the **Allow USB debugging?** authorization dialog containing aShellYou's cryptographic RSA fingerprint.
3. Check **Always allow from this computer**.
4. Tap **Allow**.

![Target RSA Fingerprint Authorization](images/otg_adb/system_target_rsa_authorization_dialog.png)

> [!WARNING]
> If you tap "Cancel" or fail to accept the prompt within the timeout window, the Host device will report an `unauthorized` state, and command execution will be blocked until the cable is re-inserted.

---

### Step 4: Execute Shell Commands

Once authorized, aShellYou displays the interactive terminal interface (`BaseShellScreen`). The top utility toolbar provides fast access to the side navigation drawer, saved command bookmarks, execution history, output clearing, and in-terminal search. The command input bar and interactive output card allow you to directly execute shell commands on the connected Target device without manual prefixing.

The connected device model (e.g., `Pixel 8 Pro`) and OTG operating mode are maintained in the background and can be verified at any time inside the side navigation drawer header, accessible via the top-left menu icon.

You can now execute standard ADB commands directly:

```bash
# Verify connected device identity
getprop ro.product.model

# List installed third-party application packages
pm list packages -3

# Query battery status and charging metrics
dumpsys battery
```

![OTG Terminal Execution Screen](images/otg_adb/otg_terminal_screen.png)

---

## Extended Features in OTG Mode

When connected via USB OTG, open the side navigation drawer to access specialized device management tools:

![OTG Mode Drawer Actions](images/otg_adb/otg_drawer_actions.png)

### 1. Remote File Browser (`FILES`)
Directly browse, push, pull, and modify the remote filesystem of the connected Target device without manual `adb push` or `adb pull` syntax:
- Access `/sdcard/`, `/storage/emulated/0/`, and root directories (if Target is rooted).
- Download crash logs, database files, and camera media directly to the Host storage.

### 2. Low-Latency Screen Mirroring (`SCREEN`)
Stream and interact with the Target device screen in real time over USB:
- High-speed display pipeline powered by bundled scrcpy protocols.
- Send touch, keyboard, and physical button inputs (Home, Back, Power) directly from the Host screen.

### 3. Port Forwarding and Reverse Tunnels (`PORTS`)
Map TCP sockets between the Host and Target devices:
- Forward local ports to access remote web servers, debuggers, or APIs running on the Target device (`adb forward tcp:PORT tcp:PORT`).
- Create reverse tunnels to expose Host services to the Target device (`adb reverse tcp:PORT tcp:PORT`).

---

## Hardware and Protocol Troubleshooting

| Symptom | Probable Cause | Corrective Action |
| :--- | :--- | :--- |
| **Host device charges the Target, but no device is detected** | Cable direction inverted or role negotiation failed | 1. If using a Type-A adapter, ensure the adapter is plugged into the **Host**, not the Target.<br/>2. If using Type-C to Type-C, flip the cable ends.<br/>3. In Android notification drawer on Host, tap the USB notification and select **This device controls the connection**. |
| **"Device unauthorized" error in terminal** | Target device RSA prompt was dismissed or timed out | 1. Unplug and reconnect the USB cable.<br/>2. Unlock the Target device and ensure the screen is active.<br/>3. When the RSA prompt appears, check **Always allow** and tap **Allow**.<br/>4. If the prompt does not reappear, navigate to **Settings** > **Developer options** on Target and tap **Revoke USB debugging authorizations**. |
| **Frequent disconnects during file transfer or streaming** | Insufficient power delivery or loose physical connection | 1. Use a high-quality shielded USB 3.0 / 3.1 cable.<br/>2. Avoid passive unpowered USB hubs that cause voltage drop on the Host port.<br/>3. Disable battery optimization for aShellYou to prevent background socket suspension. |
| **Permission denied when executing `pm grant` on Xiaomi Target** | MIUI / HyperOS security restriction | On the Target device, open **Developer options** and enable **USB debugging (Security settings)**. Verify that a valid SIM card is recognized during activation. |
| **"Waiting for device" dialog spins indefinitely** | Target USB mode set to MIDI, PTP, or MTP | Change the USB configuration on the Target device to **No data transfer / Charging only** or toggle **USB debugging** off and back on. |
