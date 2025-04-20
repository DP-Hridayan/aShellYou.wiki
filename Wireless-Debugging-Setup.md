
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

## Connect to Another Device

1. Connect both devices to the same Wi-Fi network.

2. Turn on **Developer Options** on the target device.

3. Go to the **Wireless Debugging** section on the target device. [View screenshot](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebOtherDevice/1.png)

4. Tap on **"Pair with Pairing Code"**. [View screenshot](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebOtherDevice/2.png)

5. Enter the IP, Port, and Pairing Code in the bottom sheet input fields on the host device.
 [View screenshot](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebOtherDevice/3.png)

6. After successful pairing, enter the port as shown in the screenshots. Tap **"Connect"**.
 [View screenshot](https://github.com/DP-Hridayan/aShellYou/blob/master/assets/wirelessDebOtherDevice/4.png)

7. After successful connection, run ADB commands from the host device!

<br/>

## Connect Self Device

1. Connect your device to a Wi-Fi network.
2. When you click **"Connect this device"**, you will see a notification requesting the pairing code.
3. Enable Developer Options on your device.
4. Navigate to **Developer options** > **Wireless Debugging**.
5. Tap **"Pair with Pairing Code"**.
6. Enter the Pairing Code from the notification sent by **aShellYou**.
7. Submit the notification, and you will see a **Success** message.
8. Go to **aShell You**, tap the **Wireless Debugging** card, select the connected device, and run your commands.

<br/>

## Troubleshooting

If you face any issues while setting up wireless debugging, please check the following:
- Ensure both devices are connected to the same Wi-Fi network.
- If the Wi-Fi network has no internet connection, then turn off mobile data as well for better Wi-Fi connection.
- Restart the devices if necessary and reattempt the pairing.

<br/>