>[!NOTE]
>
>USB OTG Mode establishes a hardware-level Android Debug Bridge connection between two mobile devices, allowing the Host device to execute commands and debug the Target device without a computer.

<br/>

# USB OTG ADB Setup and Operations Guide

USB On-The-Go (OTG) Mode enables a direct hardware-level Android Debug Bridge connection between two mobile devices using a physical cable. This architecture designates one device as the **Host** (running aShellYou) and the secondary device as the **Target** (executing instructions in debug mode).

With OTG ADB, you can control, debug, modify, and service any Android device in the field without requiring a laptop, workstation, or wireless network infrastructure.

<br/>

## Hardware Requirements and Cable Roles

USB OTG relies on distinct electrical roles defined by the USB-C Configuration Channel (CC) pins or the ID pin on legacy micro-USB connectors:

1. **Host Device (Master / Controller):**
   - The phone or tablet running **aShellYou**.
   - Must support **USB Host Mode** (standard on almost all modern Android devices).
   - Supplies bus power and controls communication.

2. **Target Device (Client / Peripheral):**
   - The device receiving ADB commands.
   - Must have **USB Debugging** enabled in Developer options.

3. **Cabling Configuration:**
   - **Type-C to Type-C Cable:** Recommended for modern devices. If automatic role resolution fails, reverse the cable ends or manually adjust USB control in the Android notification shade.
   - **USB-A to Type-C with OTG Adapter:** If using an OTG adapter (dongle), the adapter **must be plugged directly into the Host device**, never the Target.

<br/>

## Target Device Prerequisites

Before connecting the cable, configure the **Target device**:

1. **Enable Developer Options:**
   - Go to **`Settings > About phone`**.
   - Tap **`Build number`** 7 times until Developer options is unlocked.

2. **Enable USB Debugging:**
   - Go to **`Settings > System > Developer options`** (or **`Settings > Additional settings > Developer options`**).
   - Toggle on **`USB debugging`**.

3. **Set Default USB Configuration:**
   - Set **Default USB configuration** to **`No data transfer`** (or **`Charging only`**). This ensures that the device exposes the ADB interface immediately upon connection.

<br/>

>[!IMPORTANT]
>
>On devices running Xiaomi HyperOS or MIUI, you must also toggle **USB debugging (Security settings)** to allow permission grants, app installations, and simulated touch input. This requires an active SIM card and Xiaomi account authorization.

<br/>

## Step-by-Step Connection Workflow

### Step 1: Connect Devices and Grant Permissions

1. **Connect Cable:**
   - Plug the OTG cable between the Host device and the Target device.

2. **Grant Host USB Permission:**
   - On the **Host device**, Android detects the incoming USB peripheral and displays the system USB permission prompt.
   - Check the box **Always open aShellYou when this USB device is connected** and tap **OK**.

3. **Authorize RSA Key on Target:**
   - Unlock the **Target device** screen.
   - The operating system displays the **Allow USB debugging?** dialog with aShellYou's RSA fingerprint.
   - Check **Always allow from this computer** and tap **Allow**.

<br/>

<div align="center">

| Host Device: USB Access Permission | Target Device: RSA Key Authorization |
| :---: | :---: |
| <img src="images/otg_adb/system_host_usb_permission_dialog.png" width="280" alt="Host USB Permission Dialog" /> | <img src="images/otg_adb/system_target_rsa_authorization_dialog.png" width="280" alt="Target RSA Key Authorization" /> |
| *Allow aShellYou to access USB OTG peripheral* | *Authorize Host cryptographic RSA key on Target* |

</div>

<br/>

>[!WARNING]
>
>If you tap "Cancel" or fail to accept the prompt within the timeout window, the Host device will report an `unauthorized` state, and command execution will be blocked until the cable is re-inserted.

<br/>

### Step 2: In-App Detection and State Handshake

1. **Open OTG Mode:**
   - Open **aShellYou** on the Host device and select **OTG** from the navigation drawer.

2. **Wait for Device Discovery:**
   - While scanning the USB bus, aShellYou displays the **Waiting for device** status dialog.

3. **Open Connection Channel:**
   - Once claimed, the dialog updates to **Device connected**, showing the target hardware model. Tap **Start** to open the terminal.

<br/>

<div align="center">

| Scanning for Device | Device Connected |
| :---: | :---: |
| <img src="images/otg_adb/otg_waiting_for_device_dialog.png" width="280" alt="Waiting for Device Dialog" /> | <img src="images/otg_adb/otg_device_connected_dialog.png" width="280" alt="Device Connected Dialog" /> |
| *aShellYou searches for attached USB OTG peripheral* | *Target claimed; tap Start to open communication* |

</div>

<br/>

### Step 3: Execute Shell Commands

Once authorized, aShellYou displays the interactive terminal interface (`BaseShellScreen`). The top utility toolbar provides fast access to the side navigation drawer, saved command bookmarks, execution history, output clearing, and in-terminal search. The command input bar and interactive output card allow you to directly execute shell commands on the connected Target device without manual prefixing.

The connected device model (e.g., `Pixel 8 Pro`) and OTG operating mode are maintained in the background and can be verified at any time inside the side navigation drawer header, accessible via the top-left menu icon.

<br/>

<div align="center">
  <img src="images/otg_adb/otg_terminal_screen.png" width="300" alt="OTG Terminal Execution Screen" />
  <br/>
  <em>Interactive OTG Terminal interface in aShellYou</em>
</div>

<br/>

You can now execute standard ADB commands directly:

```bash
# Verify connected device identity
getprop ro.product.model

# List installed third-party application packages
pm list packages -3

# Query battery status and charging metrics
dumpsys battery
```

<br/>

## Extended Features in OTG Mode

When connected via USB OTG, open the side navigation drawer to access specialized device management tools:

<br/>

<div align="center">
  <img src="images/otg_adb/otg_drawer_actions.png" width="300" alt="OTG Drawer Actions" />
  <br/>
  <em>OTG mode side drawer with Screen Mirroring, Files, and Port Forwarding</em>
</div>

<br/>

### 1. Remote File Browser (`FILES`)
Directly browse, push, pull, and modify the remote filesystem of the connected Target device without manual `adb push` or `adb pull` syntax:
- Access `/sdcard/`, `/storage/emulated/0/`, and root directories (if Target is rooted).
- Download crash logs, database files, and camera media directly to the Host storage.

<br/>

### 2. Low-Latency Screen Mirroring (`SCREEN`)
Stream and interact with the Target device screen in real time over USB:
- High-speed display pipeline powered by bundled scrcpy protocols.
- Send touch, keyboard, and physical button inputs (Home, Back, Power) directly from the Host screen.

<br/>

### 3. Port Forwarding and Reverse Tunnels (`PORTS`)
Map TCP sockets between the Host and Target devices:
- Forward local ports to access remote web servers, debuggers, or APIs running on the Target device (`adb forward tcp:PORT tcp:PORT`).
- Create reverse tunnels to expose Host services to the Target device (`adb reverse tcp:PORT tcp:PORT`).

<br/>

## Hardware and Protocol Troubleshooting

| Symptom | Probable Cause | Corrective Action |
| :--- | :--- | :--- |
| **Host device charges the Target, but no device is detected** | Cable direction inverted or role negotiation failed | 1. If using a Type-A adapter, ensure the adapter is plugged into the **Host**, not the Target.<br/>2. If using Type-C to Type-C, flip the cable ends.<br/>3. In Android notification drawer on Host, tap the USB notification and select **This device controls the connection**. |
| **"Device unauthorized" error in terminal** | Target device RSA prompt was dismissed or timed out | 1. Unplug and reconnect the USB cable.<br/>2. Unlock the Target device and ensure the screen is active.<br/>3. When the RSA prompt appears, check **Always allow** and tap **Allow**.<br/>4. If the prompt does not reappear, navigate to **Settings** > **Developer options** on Target and tap **Revoke USB debugging authorizations**. |
| **Frequent disconnects during file transfer or streaming** | Insufficient power delivery or loose physical connection | 1. Use a high-quality shielded USB 3.0 / 3.1 cable.<br/>2. Avoid passive unpowered USB hubs that cause voltage drop on the Host port.<br/>3. Disable battery optimization for aShellYou to prevent background socket suspension. |
| **Permission denied when executing `pm grant` on Xiaomi Target** | MIUI / HyperOS security restriction | On the Target device, open **Developer options** and enable **USB debugging (Security settings)**. Verify that a valid SIM card is recognized during activation. |
| **"Waiting for device" dialog spins indefinitely** | Target USB mode set to MIDI, PTP, or MTP | Change the USB configuration on the Target device to **No data transfer / Charging only** or toggle **USB debugging** off and back on. |

<br/>

## Related Documentation

* [Local ADB Setup Guide](./Local-ADB-Guide)
* [TCP/IP Setup Guide](./TCP-IP-Setup-Guide)
* [Wireless Debugging Setup Guide](./Wireless-Debugging-Setup)
* [Shizuku Setup Guide](./Shizuku-Setup)
* [Frequently Asked Questions](./FAQs)
