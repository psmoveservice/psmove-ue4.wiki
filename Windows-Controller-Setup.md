Getting the PSMove controller to pair and connect on Windows has traditionally been very difficult.
There has been a lot of progress recently in improving this process, but it is not yet streamlined.

Plug the controller into the computer via USB.
Run `Binaries\Win64\psmovepair.exe`. This will write the computer's Bluetooth address to the controller but will ultimately fail in establishing the connection. Follow the on-screen instructions but you will be pressing Ctrl+C before the LED is solidly lit.

Then run `Binaries\Win64\psmove-pair-win.exe` to complete the pairing process and to attempt connection. During this process you will have to press the PS button on the front of the controller (3-10 times) until the program reports pairing successful. You should now be able to unplug the controller from the USB port and remain connected by bluetooth. In the future, when you turn on your computer it should not be necessary to run either of these applications again. You should just have to press the PS button on the controller and it will be connected.

Here is the output on my computer:

```
==== Looking for Bluetooth radios ====

  (0)  5c:f3:70:64:54:10  SACHSLAB-WIN8

Using the only available Bluetooth radio.
Making radio discoverable.


==== Connecting new controllers ====

Device: (0)  00:06:f7:97:32:e8  Motion Controller
                          CoD: 0x00002508, CON: 0, REM: 1, AUTH: 0

device #0: Move Motion Controller detected
Device removed - retry
Device: (0)  00:06:f7:18:cd:f3  Motion Controller
                          CoD: 0x00002508, CON: 0, REM: 0, AUTH: 0

device #0: Move Motion Controller detected
radioInfo.address: 5cf370645410
deviceInfo.address: 0006f718cdf3
sSubkey: SYSTEM\CurrentControlSet\Services\HidBth\Parameters\Devices\5cf37064541
00006f718cdf3
[ERROR 0x00000002] Failed to open registry key: The system cannot find the file
specified.
- checking HID service
- enabling HID service
radioInfo.address: 5cf370645410
deviceInfo.address: 0006f718cdf3
sSubkey: SYSTEM\CurrentControlSet\Services\HidBth\Parameters\Devices\5cf37064541
00006f718cdf3
[ERROR 0x000000ea] Failed to get registry value: More data is available.
Set VirtuallyCabled: 1
- verifying successful connection RE
radioInfo.address: 5cf370645410
deviceInfo.address: 0006f718cdf3
sSubkey: SYSTEM\CurrentControlSet\Services\HidBth\Parameters\Devices\5cf37064541
00006f718cdf3
Get VirtuallyCabled: 1
Set VirtuallyCabled: 1
- checking HID service
- verifying successful connection CRE.RE
radioInfo.address: 5cf370645410
deviceInfo.address: 0006f718cdf3
sSubkey: SYSTEM\CurrentControlSet\Services\HidBth\Parameters\Devices\5cf37064541
00006f718cdf3
Get VirtuallyCabled: 0
Set VirtuallyCabled: 1
- checking HID service
- enabling HID service
radioInfo.address: 5cf370645410
deviceInfo.address: 0006f718cdf3
sSubkey: SYSTEM\CurrentControlSet\Services\HidBth\Parameters\Devices\5cf37064541
00006f718cdf3
[ERROR 0x000000ea] Failed to get registry value: More data is available.
Set VirtuallyCabled: 1
- verifying successful connection RE
radioInfo.address: 5cf370645410
deviceInfo.address: 0006f718cdf3
sSubkey: SYSTEM\CurrentControlSet\Services\HidBth\Parameters\Devices\5cf37064541
00006f718cdf3
Get VirtuallyCabled: 1
Set VirtuallyCabled: 1
- checking HID service
- verifying successful connection CRE.CRE.CRE.CRE.CRE.
- !!!! Successfully connected device 00:06:f7:18:cd:f3 !!!!

Device: (1)  00:06:f7:97:32:e8  Motion Controller
                          CoD: 0x00002508, CON: 0, REM: 0, AUTH: 0

device #1: Move Motion Controller detected
```

Some users report difficulty connecting their controllers or keeping their controllers connected. This may be due to specific Bluetooth dongles. I use an [ASUS BT400](http://www.amazon.com/ASUS-USB-Adapter-Bluetooth-USB-BT400/dp/B00DJ83070/) and have never had any problems. Others report that Belkin dongles work well too.

Once paired and connected, run `Binaries\Win64\magnetometer_calibration.exe` and follow the onscreen instructions. If this works then your controller is paired and connected successfully.

Try running `Binaries\Win64\test_tracker.exe` to verify that the camera and LED are working together.


# Notes

Holding the controller's PS button for 10 seconds does not seem to trigger a disconnect in Windows. If you try to run any PSMove applications after you have disconnected in this way then they will identify a PSMove controller is connected and will proceed to run but will eventually fail. The easiest way to fix this is to reboot; maybe restarting the bluetooth service also works.

This doesn't seem to work on Windows 8.0, but does on Windows 8.1. You should upgrade anyway, 8.1 has a much better interface than 8.0