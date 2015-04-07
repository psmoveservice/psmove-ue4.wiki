Getting the PSMove controller to pair and connect on Windows has traditionally been very difficult.
There has been a lot of progress recently in improving this process, but it is not yet streamlined.

Plug the controller into the computer via USB.
Run `Binaries\Win64\psmove-pair-win.exe` to pair the controller and to attempt connection. During this process you will have to press the PS button on the front of the controller (3-10 times) until the program reports pairing successful. You should now be able to unplug the controller from the USB port and remain connected by bluetooth.

Some users report difficulty connecting their controllers or keeping their controllers connected. This may be due to specific Bluetooth dongles. I use an [ASUS BT400](http://www.amazon.com/ASUS-USB-Adapter-Bluetooth-USB-BT400/dp/B00DJ83070/) and have never had any problems. Others report that Belkin dongles work well too.

Once paired and connected, run `Binaries\Win64\magnetometer_calibration.exe` and follow the onscreen instructions. If this works then your controller is paired and connected successfully.

Try running `Binaries\Win64\test_tracker.exe` to verify that the camera and LED are working together.