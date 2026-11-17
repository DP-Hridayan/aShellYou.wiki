# Quick Settings Tiles Guide

The Quick Settings Tiles feature in aShell You enables users to bind custom shell commands directly to system Quick Settings (QS) pull-down tiles. This allows one-tap or toggling execution of system maintenance scripts, debugging toggles, and hardware tweaks without opening the application.

<br/>

## Interface Overview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="images/qstiles/qstiles_dashboard.png" width="280" alt="Quick Settings Tiles Dashboard" /><br/>
      <b>Tiles Dashboard (10 Slots)</b>
    </td>
    <td align="center" width="50%">
      <img src="images/qstiles/qstiles_create_tile.png" width="280" alt="Create / Edit Quick Settings Tile" /><br/>
      <b>Tile Configuration Editor</b>
    </td>
  </tr>
</table>

<br/>

## Key Features

- **10 Configurable Tile Slots**: Support for up to 10 independent system tiles (`Tile 1` through `Tile 10`).
- **Stateless or Toggleable Modes**: Single-action trigger mode (executes on click) or dual-state toggle mode (switches between ON and OFF states with independent commands).
- **Execution Backend Selection**: Seamless execution via Shizuku (recommended for rootless setups) or native Superuser / Root.
- **Dynamic Tile Subtitles**: Dynamic status subtitles reflecting the active or inactive state directly on the Android notification pull-down.
- **Execution Logging**: Built-in audit log tracking execution timestamps, output codes, and error traces across all tiles.

<br/>

## Tile Configuration Parameters

| Parameter | Type | Description |
| :--- | :--- | :--- |
| **Tile Name** | Text | The display label visible under the icon in the Android Quick Settings shade. |
| **Toggleable** | Boolean | When enabled, the tile toggles between ON and OFF states upon each tap. |
| **Initial State** | State | Sets whether the tile defaults to active (ON) or inactive (OFF) after boot. |
| **Subtitle (ON / OFF)** | Text | Custom status labels displayed below the title in the expanded QS panel. |
| **ADB Command (ON)** | String | The exact command string executed when toggled to the ON state (or on tap in stateless mode). |
| **ADB Command (OFF)** | String | The command string executed when toggled back to the OFF state. |
| **Execution Method** | Selector | Select between **Shizuku** (rootless elevated privileges) or **Root** (native su binary). |

<br/>

## Step-by-Step Configuration

<br/>

### 1. Configure a Tile Slot in aShell You
1. Open aShell You and navigate to **Quick Settings Tiles**.
2. Tap any unassigned tile slot (e.g. **Tile 1** or a dashed slot).
3. Specify a descriptive **Tile name** (e.g., `Demo Mode` or `Reboot`).
4. If the action has alternating states, enable **Toggleable** and define both ON and OFF commands.
5. Select the **Execution method** (`Shizuku` or `Root`).
6. Tap **Save**.

<br/>

### 2. Add the Tile to the Android System Shade
1. Pull down the Android notification shade twice to expand all Quick Settings.
2. Tap the **Edit** (pencil) icon in the lower bar.
3. Scroll down to find the newly registered aShell You tile (e.g. `aShell You 1`).
4. Drag and drop the tile into your active Quick Settings grid.
5. Tap **Back** or exit edit mode. The tile is now ready for direct interaction.

<br/>

## Common Use Cases

<br/>

### System UI Demo Mode Toggle
Quickly clean the status bar for clean screenshots by hiding notifications and locking battery/clock indicators:

```text
# Command (ON state):
settings put global sysui_tuner_demo_mode 1 && am broadcast -a com.android.systemui.demo -e command enter -e clock 1200 -e battery 100 -e mobile show -e datatype lte -e level 4 -e wifi show -e fully true

# Command (OFF state):
am broadcast -a com.android.systemui.demo -e command exit
```

<br/>

### Instant Reboot / Recovery
Perform instant device maintenance actions with a single tap:

```text
# Stateless Reboot:
svc power reboot

# Recovery Trigger:
svc power reboot recovery
```

<br/>

## Execution Logs and Audit Trail

The **Logs** tab tracks every tile invocation:
- Invocation timestamp.
- Executed command string.
- Exit code (`0` for success, non-zero for shell error).
- Standard output and error output snippets.

<br/>

## Troubleshooting

| Symptom | Probable Cause | Recommended Resolution |
| :--- | :--- | :--- |
| Tile tap shows an error notification | Execution backend unavailable | If using Shizuku, ensure the Shizuku service is running. If using Root, check superuser manager grants. |
| Tile appears disabled or unresponsive in QS panel | Tile slot not configured in app | Open aShell You and ensure the corresponding slot index has a valid command and is saved. |
| Tile state resets after system restart | OS memory cleanup or service kill | Ensure aShell You is excluded from battery optimization so background tile services maintain state. |
| Command fails with `SecurityException` | Command requires higher permissions | Verify if the command needs `pm` or `settings` write permissions that only Root or ADB can provide. |
