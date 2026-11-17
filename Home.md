# Welcome to the aShell You Documentation

aShell You is a Material You ADB and Fastboot client designed for Android devices. It enables developers, power users, and system administrators to manage Android hardware through local execution, wireless pairing, physical USB/OTG cabling, or rootless elevated environments.

<br/>

>[!NOTE]
>aShell You connects directly to the Android ADB daemon (`adbd`) on the target device or local system without requiring a desktop host computer or external ADB server binary.

<br/>

## Connection Modes

Select the connection mode that matches your physical setup and environment:

- [**Local ADB Guide**](./Local-ADB-Guide)  
  Execute shell operations on the current host device utilizing Basic Shell, Shizuku, Local TCP/IP, or native Root.

- [**Wireless Debugging Setup Guide**](./Wireless-Debugging-Setup)  
  Connect and pair wirelessly over the local Wi-Fi network using Android 11+ pairing codes or persistent port authentication.

- [**OTG ADB Setup Guide**](./OTG-ADB-Setup-Guide)  
  Control a target secondary Android device over a physical USB-C OTG cable using hardware USB host permissions.

- [**Fastboot over OTG Guide**](./Fastboot-OTG-Guide)  
  Flash partition images, execute bootloader diagnostics, manage slots, and reboot devices in Fastboot or FastbootD mode.

- [**TCP/IP Setup Guide**](./TCP-IP-Setup-Guide)  
  Configure on-device offline ADB over port 5555 without ongoing computer tethering.

- [**USB Debugging Setup**](./USB-Debugging-Setup)  
  Enable developer options and USB debugging on the target handset before establishing a connection.

- [**Shizuku Environment Setup**](./Shizuku-Setup)  
  Configure the Shizuku framework for rootless elevated system permissions.

<br/>

## Advanced Feature Suite

aShell You includes built-in diagnostic and system control tools:

- [**Screen Mirroring Guide**](./Screen-Mirroring-Guide)  
  Real-time low-latency H.264 video streaming and touch control via an integrated scrcpy server implementation.

- [**ADB Sideload Guide**](./ADB-Sideload-Guide)  
  Flash OTA packages, custom ROM zips, and recovery updates to devices in Android Recovery mode.

- [**Logcat Viewer Guide**](./Logcat-Viewer-Guide)  
  Inspect real-time system log buffers with multi-level filtering (Verbose through Fatal), regex search, and tag isolation.

- [**File Browser Guide**](./File-Browser-Guide)  
  Navigate device partitions, manage permissions, resolve file transfer conflicts, and push/pull payloads over ADB sync.

- [**Port Forwarding Guide**](./Port-Forwarding-Guide)  
  Manage reverse and forward TCP/abstract socket tunnels between local host ports and remote target daemon sockets.

- [**Command Examples Guide**](./Command-Examples-Guide)  
  A curated, bookmarked library of practical shell commands spanning battery, display, packages, and system controls.

- [**Quick Settings Tiles Guide**](./Quick-Settings-Tiles-Guide)  
  Bind custom shell scripts or toggleable commands to up to 10 Android Quick Settings shade tiles.

- [**AI Shell Assistant Guide**](./AI-Shell-Assistant-Guide)  
  Natural language diagnostic assistant that formulates and executes shell commands under an approval gate.

<br/>

## Capability and Privilege Matrix

| Feature Module | Basic Shell | Shizuku | Local TCP/IP | USB / OTG ADB | Native Root |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Basic Terminal (`sh`) | Yes | Yes | Yes | Yes | Yes |
| Package Management (`pm grant/revoke`) | Limited | Yes | Yes | Yes | Yes |
| Screen Mirroring (`scrcpy`) | No | No | Yes | Yes | Yes |
| ADB Sideload (`recovery`) | No | No | No | Yes | No |
| Fastboot Flashing (`bootloader`) | No | No | No | Yes (OTG) | No |
| Logcat Stream Inspection | Limited | Yes | Yes | Yes | Yes |
| Remote File Browser | App Sandbox | Restricted | Yes | Yes | Full Root |
| TCP Port Forwarding | No | No | Yes | Yes | Yes |
| Quick Settings Tiles | No | Yes | No | No | Yes |
| AI Shell Assistant | Yes | Yes | Yes | Yes | Yes |

<br/>

## Diagnostic Assistance

Encountering connection drops, authorization refusals, or transport timeouts? Consult the centralized [**Frequently Asked Questions and Troubleshooting Guide**](./FAQs) for complete error matrixes and remediation procedures.
