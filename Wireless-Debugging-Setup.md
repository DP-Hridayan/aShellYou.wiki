
>[!IMPORTANT]
>
>- Your device must be running Android 11 or above
>- A Wi-Fi connection is required - *internet is not necessary*

>[!WARNING]
>
> It is advisable to **turn off Wireless Debugging** when not in use

>[!CAUTION]
>
> **Basic knowledge of ADB commands** is required

<br/>

## Wireless Debugging Location

1. Go to developer options and look for [Wireless debugging](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/wireless_debugging_location.jpeg).
2. Tab on the Wireless debugging option to open the [pairing menu](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/wireless_debugging_pairing_menu.jpeg).

<br>
</br>

## Choose the target device type

1. Click on `Pair` button in *aShell You* homescreen to [popup target device type selector dialog](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairing_device_choice.jpeg).
2. After selecting the device type, proceed as follows:

<br>
</br>

## Own device as target

1. Grant `Notification` access to *aShell You*.
> Notification access is mandatory to enter the pairing code to connect the device.
2. Click on the `Developer Options` button shown in the [Instructions section](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOwnDevice/pair_own_device_app_ui.jpeg).
3. Click on [Wireless Debugging](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/wireless_debugging_location.jpeg).
4. Click on [Pair device using pairing code](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pair_device_with_pairing_code.png)
5. Enter the [6-digit pairing code](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/six_digit_pairing_code_dialog.jpeg) in the [notification](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOwnDevice/pair_own_device_notification.jpeg) sent by *ashell You*.
6. After successfull connection, you will see your [device with connected status](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOwnDevice/pair_own_device_connected_device.jpeg). Click on the `Go to terminal` button to navigate to the shell terminal screen.

<br>
</br>

## Another device as target

1. Connect both devices to the same Wi-Fi network.

#### On the host device (device with aShell You):
1. Choose one `pairing mode`, either [Pair using qr](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOtherDevice/pair_using_qr_app_ui.jpeg) or [Pair using pairing code](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOtherDevice/pair_using_pairing_code_app_ui.jpeg).
2. Wait for `target device` to initiate `pairing` process.
> In `QR` mode, when target device scans the `qr code`, the device will be successfully connected without any other input from user.

> In `Pair using pairing code` mode, when the target device opens the [pairing code dialog](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/six_digit_pairing_code_dialog.jpeg), the target device will be shown in app ui and you have to enter the pairing code in the [input field as such](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOtherDevice/pair_using_pairing_code_app_ui.jpeg).

#### On the target device:
1. Turn on `Developer Options`.
2. Click on the [Wireless debugging](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/wireless_debugging_location.jpeg) section.
3. Choose a method to pair.
> For `QR` pairing, scan the `QR` code shown in *aShell You* using the [QR scanner](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOtherDevice/pair_using_qr_scanner.jpeg) available at [Pair device using QR code](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pairOtherDevice/pair_device_with_qr_code.png) option.

> For `Pairing using pairing code`, open the [Pairing code dialog](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/six_digit_pairing_code_dialog.jpeg) available at [Pair using pairing code](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebugging/pair_device_with_pairing_code.png) option.

<br>
</br>

## Troubleshooting

If you face any issues while setting up wireless debugging, please check the following:
- Ensure both devices are connected to the same Wi-Fi network.
- If the Wi-Fi network has no internet connection, then turn off mobile data as well for better Wi-Fi connection.
- Restart the devices if necessary and reattempt the pairing.

<br/>