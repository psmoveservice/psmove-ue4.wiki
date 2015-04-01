
This plugin uses a custom build of the [psmoveapi](https://github.com/cboulay/psmoveapi) that relies on the [PS3EYEDriver wrapper](https://github.com/cboulay/PS3EYEDriver) around [libusb](http://libusb.info/). For this plugin to work you will need to use a PSEye camera and that camera will have to be installed on your system using libusb.

### Starting with a blank slate

Unplug your camera.

Open device manager. Click on the view menu and tell it to "show hidden devices". Search through the list for any mention of USB Camera-B4.04.27.1 (or similar) and uninstall the driver. Be sure to check the box to also delete the driver files if that box is available. You may have something that looks like the following:

![](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/Before_DM.PNG)

Notice the lack of USB-camera related entries under "Audio inputs and outputs", "Other devices" (not present), and "Sound, video and game controllers".

### Plug and Pray

The back of my desktop has 8 USB 3.0 ports. For two of those ports, plugging in the camera does nothing. The camera gets power, but the computer does not respond and nothing shows up in Device Manager.

For another two of those ports, the camera is found but appears only as "Unknown Device". The PSEye microphone is detected normally. See below.

![](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/AfterPlugin_DM.PNG)

This is OK. You can still use it. I prefer to use one of my other ports because the device manager entry is more descriptive. The method to install the driver is the same in either case.

If I plug the camera into one of the 4 remaining ports, I get the following:

![](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/AfterPlugin2_DM.PNG)

Notice how the device name is now more descriptive for both the yet-uninstall "Other device" and the Sound controller.

### Installing the libusb drivers

The full instructions [are here](https://github.com/libusb/libusb/wiki/Windows#driver-installation). Briefly, download and run [Zadig](http://zadig.akeo.ie/). Select the camera (probably the only option available). To the right of the green arrow, use the up/down arrows to find libusb-win32, then press the "Install Driver" button.

![](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/AfterPlugin2_Zadig.PNG)

Your device manager should update. You should now have a new category called "libusb-win32 devices".

![](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/AfterZadig2_DM.PNG)

### Further details

![](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/DM_Driver.PNG)

![](https://github.com/cboulay/psmove-ue4/blob/master/wiki_pics/DM_DriverDetails.PNG)

### Modifying the registry

Ugh. I hope to remove this in the future. For now you have to make an entry into your registry for the PSeye camera. This repository's `Binaries\Win64` folder has a ps3eye_settings.reg that you can double-click on to create this entry.

### Testing

In this repository's `Binaries\Win64` folder you should find a program called `test_capture_performance`. This will capture a bunch of images from the camera. Ignore its timer and fps calculation. Look in the folder in which the program resides and it should have created a bunch of image files.

If you have the PSMove controller paired and connected then please try test_tracker. Here is the output when I run it:

```
D:\psmove-ue4\Binaries\Win64>test_tracker
### Found 1 controllers.
Trying to init PSMoveTracker...[PSMOVE DEBUG] Starting tracker with camera 0
[PSMOVE DEBUG] tracker->cc = camera_control_new(0)
[PSMOVE DEBUG] camera_control.c: Starting camera control with PS3EYEDriver
libusb: error [init_device] device '\\.\USB#VID_0B05&PID_17CB#5CF370645410' is no longer connected!
[PSMOVE DEBUG] camera_control.c: Found 1 PS Eye cameras
[PSMOVE DEBUG] camera_control.c: Opening ps3eye 0
Warning: No lens calibration files found.
color mappings restored.
[PSMOVE DEBUG] Exposure: 32768.00, Luminance: 110.76
[PSMOVE DEBUG] Exposure: 16384.50, Luminance: 66.82
[PSMOVE DEBUG] Exposure: 8192.75, Luminance: 39.83
[PSMOVE DEBUG] Exposure: 4096.88, Luminance: 25.38
[PSMOVE DEBUG] Exposure: 2048.94, Luminance: 17.61
[PSMOVE DEBUG] Exposure: 1024.97, Luminance: 13.52
[PSMOVE DEBUG] Exposure: 1536.95, Luminance: 15.68
OK
Opening controller 0
[PSMOVE DEBUG] Current host: 5c:f3:70:64:54:10
Calibrating controller 0...[PSMOVE DEBUG] Dimming: 1.00, H: 132.00, S: 166.00, V: 240.00
color mappings saved.
OK, auto_update_leds is enabled
x:     226.00, y:     172.00, r:      39.41
x:     223.00, y:     189.00, r:      39.47
x:     220.00, y:     200.00, r:      39.57
x:     218.00, y:     202.00, r:      39.69
x:     219.00, y:     196.00, r:      40.21
x:     224.00, y:     184.00, r:      40.77
```