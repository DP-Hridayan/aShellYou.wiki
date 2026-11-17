>[!NOTE]
>
>The ADB Sideload feature in aShellYou enables you to transfer and flash official OTA updates, custom ROMs, kernels, and recovery ZIP packages directly from one Android phone to another over a USB OTG cable using the standard Android Recovery Sideload protocol.

<br/>

## Overview

ADB Sideload provides a dedicated interface for device maintenance and firmware installation when the target device is booted into stock or custom recovery (TWRP, OrangeFox, Lineage Recovery, Pixel Recovery).

Key highlights include:
- **Direct Phone-to-Phone Flashing**: No PC or command-line workstation required.
- **Automated Sideload Detection**: Continuously monitors the USB bus for recovery sideload interface endpoints.
- **Safety Slide-to-Confirm Gate**: A specialized slider preventing accidental touches from triggering critical system updates.
- **Foreground Transfer Engine**: Executes file chunk streaming inside an Android foreground service with a persistent progress notification and wake lock to ensure the OS does not terminate the process during multi-gigabyte transfers.
- **Live Transfer Metrics**: Real-time display of transfer percentage, bytes uploaded, current and total block count, and throughput speed in MB/s.

<br/>

## Sideload Workflow and Interface

The flashing workflow consists of target discovery, package staging, and active stream monitoring:

| Device Waiting Dialog | Package Staging Interface |
| :---: | :---: |
| <img src="images/sideload/sideload_device_waiting.png" width="280" alt="Waiting for Recovery Sideload Device" /> | <img src="images/sideload/sideload_file_ready.png" width="280" alt="Sideload Ready Interface" /> |

<br/>

### Interface Components

1. **Target Device Card**:
   - Shows detected hardware name (`Pixel 8 Pro (husky)`).
   - Confirms active communication with the recovery ADB daemon.

2. **File Selection Card**:
   - Displays selected update package filename (`ota_update_v2.1.0_husky.zip`) and package size (e.g. 1.42 GB).
   - Includes a clear/remove button to change files before flashing.

3. **Slide to Sideload**:
   - High-friction horizontal slider. Sliding completely to the right initiates the block streaming pipeline.

4. **Instructions Card**:
   - Convenient on-screen summary of how to reboot into recovery mode across standard Android OEMs.

<br/>

## Active Flashing and Progress Monitoring

Once confirmed, the file transfer begins immediately. The screen updates to display real-time block streaming metrics:

<p align="center">
  <img src="images/sideload/sideload_progress_active.png" width="300" alt="Active Sideload Progress Card" />
</p>

### Stream Telemetry

- **Progress Percentage**: Linear progress bar and percentage indicator.
- **Data Transferred**: Exact bytes sent against total package size (e.g., `930.7 MB / 1.42 GB`).
- **Transfer Throughput**: Live transfer rate calculated per second (e.g., `18.4 MB/s`).
- **Block Progress**: Raw sideload protocol blocks served out of total blocks (e.g., `Block 14890 / 23268`).
- **Cancellation**: A dedicated **Cancel** button to abort streaming if an error is observed on the target screen.

<br/>

## Step-by-Step Instructions

1. **Boot Target Device into Recovery**:
   - Power off the target device.
   - Hold the device-specific hardware key combination (typically **Power + Volume Down** or **Power + Volume Up**) until the bootloader or recovery menu appears.
   - In stock recovery, use the volume keys to navigate to **Apply update from ADB** and press the Power button to confirm.
   - In TWRP or OrangeFox, tap **Advanced > ADB Sideload**, wipe Dalvik/Cache if desired, and swipe to start sideload.

2. **Connect via USB OTG**:
   - Connect the USB OTG adapter to your primary phone (running aShellYou).
   - Connect the standard USB cable from the OTG adapter to the target device.
   - If prompted by Android, grant USB permission to aShellYou.

3. **Select Package**:
   - Open aShellYou and navigate to **ADB Sideload** from the navigation drawer.
   - The device status will indicate **Connected**.
   - Tap **Select File** in the File section and choose your `.zip` firmware package from local device storage.

4. **Initiate Sideload**:
   - Verify the detected device name and package size.
   - Drag the **Slide to Sideload** slider to the right until confirmed.
   - Do not disconnect cables or turn off either device during transfer.

5. **Completion**:
   - Once the progress reaches 100%, the target device recovery will verify package cryptographic signatures and proceed with partition installation.
   - When finished, select **Reboot system now** on the target device.

<br/>

>[!WARNING]
>
>- Never disconnect the USB OTG cable while block transfer or device flashing is active. Disconnecting during bootloader or firmware flashing can result in a hard brick.
>- Ensure both devices have at least 50% battery charge before beginning a large system update.
>- Always verify that the OTA package corresponds exactly to the target device model and carrier variant.
