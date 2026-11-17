>[!NOTE]
>
>The File Browser in aShellYou provides an interactive graphical file manager for the remote Android filesystem. It enables seamless file transfers, directory navigation, POSIX permission inspection, and batch file manipulation across USB OTG, Wireless ADB, Local ADB, and Shizuku sessions.

<br/>

## Overview

Managing files on an external Android device usually requires tedious `adb push`, `adb pull`, and `ls -la` terminal commands. aShellYou integrates a visual file explorer directly into the terminal environment.

Key highlights include:
- **Comprehensive Filesystem Access**: Explore user storage (`/storage/emulated/0`), application private directories (`/data/data`), and protected system partitions (`/system`, `/vendor`, `/apex`) depending on active privilege levels.
- **Interactive Breadcrumb Navigation**: Tap any path segment in the breadcrumb bar to immediately jump up the directory hierarchy.
- **Bidirectional File Transfers**: Push files from your local phone storage to the target device, or download remote files directly to your device.
- **Standard File Operations**: Create folders, rename, delete, cut, copy, and paste items remotely.
- **Batch Selection**: Multi-select mode for batch downloading, copying, or deleting multiple items at once.
- **Conflict Resolution Engine**: Intelligent prompts for handling duplicate files during copy and move operations (Replace, Skip, Merge, Keep Both).
- **POSIX Metadata Inspector**: Detailed dialog showing exact file sizes, modified timestamps, ownership (UID/GID), and permission flags (`rwxrwxrwx`).

<br/>

## File Browser Interface

The browser interface combines a top navigation bar, dynamic breadcrumbs, a scrollable file list, and quick action buttons:

<p align="center">
  <img src="images/file_browser/file_browser_explorer.png" width="300" alt="File Browser Explorer Overview" />
</p>

### Interface Components

1. **Top Application Bar**:
   - **Session Header**: Displays active transport mode and device identifier (`USB OTG • Pixel 8 Pro`).
   - **Search Action**: Quickly filters files within the current directory.
   - **Refresh Action**: Re-indexes the directory contents from the ADB shell backend.

2. **Breadcrumb Trail (`PathBreadcrumbs`)**:
   - Formats storage paths into readable segments (`Internal Storage > Download`).
   - Horizontally scrollable for deeply nested directory paths.

3. **File List Items**:
   - Differentiates directories from regular files with distinct Material file type icons.
   - Displays file name, human-readable file size (e.g. `11.9 MB`, `64.0 MB`), and last modified timestamps.
   - Context overflow menu provides one-tap access to **Download**, **Delete**, **Rename**, **Copy**, **Move**, and **Info**.

4. **Floating Action Button**:
   - **Upload**: Launches the system document picker to push files from your device to the active remote folder.

<br/>

## File Inspection and Conflict Resolution

aShellYou provides desktop-class safety dialogs when inspecting file properties or handling duplicate filenames:

| File Properties Dialog | File Conflict Resolution Dialog |
| :---: | :---: |
| <img src="images/file_browser/file_browser_file_info.png" width="280" alt="File Information Dialog" /> | <img src="images/file_browser/file_browser_conflict_dialog.png" width="280" alt="File Conflict Resolution Dialog" /> |

<br/>

### Inspecting File Metadata

Tapping **Info** in any file's context menu displays the **File Info** dialog:
- **Filename and Path**: Full remote canonical filesystem path.
- **File Type**: Identifies whether the entry is a regular file, directory, or symbolic link.
- **Exact Size**: Accurate byte-level size calculation.
- **Modified Date**: Remote filesystem modification timestamp.
- **POSIX Permissions and Ownership**: Displays read/write/execute permissions (`-rw-rw----`), owner name, and security group.

<br/>

### Conflict Resolution Options

When copying or moving files into a directory where an item of the same name already exists:
- **Skip**: Leaves the existing target file unchanged and proceeds with remaining queue items.
- **Replace**: Overwrites the existing destination file with the incoming source file.
- **Merge (Folders)**: Combines directory contents without overwriting unique existing files.
- **Keep Both**: Automatically appends an incrementing counter suffix (e.g., `boot (1).img`) to preserve both versions.
- **Apply to All**: Checkbox to remember your resolution choice across all remaining conflicts in a batch transfer.

<br/>

## Step-by-Step Usage

1. **Open File Browser**:
   - Establish an active ADB or OTG connection with the target device.
   - Open the left navigation drawer and tap **File Browser**.
   - The initial view defaults to `/storage/emulated/0` (Internal Storage).

2. **Navigate Folders**:
   - Tap any folder to enter it.
   - Tap `..` at the top of the list or tap any earlier segment in the breadcrumb bar to return to parent directories.

3. **Upload Files to Target**:
   - Navigate to the destination directory (e.g., `/sdcard/Download/`).
   - Tap the **Upload** button.
   - Select the desired file from your local device storage.
   - The file will be transferred via ADB stream to the target directory.

4. **Download Files from Target**:
   - Locate the target file in the remote listing.
   - Tap the three-dot menu on the file item and select **Download**.
   - The file is saved to your phone's primary `Download/aShellYou/` directory.

5. **Perform File Management**:
   - Use the item menu to **Rename**, **Copy**, or **Delete** files.
   - Long-press any file to toggle multi-select mode and perform bulk actions.

<br/>

>[!TIP]
>
>- To access protected system directories such as `/data/data` or `/system`, ensure your connection has root access or Shizuku privileges.
>- Large file transfers benefit significantly from high-speed USB 3.0 OTG cables compared to Wi-Fi ADB.
