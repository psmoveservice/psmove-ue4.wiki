Here are some unordered thoughts on things to look at if things aren't working for you.

1. If you're having trouble pairing, calibrating, etc., charge the PSMove controller fully (overnight) before attempting again.
2. Do not use the PSMove controller when connected by USB. This will just confuse the software.
3. Your C:\Users\<username>\AppData\Roaming\.psmoveapi (~\.psmoveapi in Mac) directory should contain at least 2 files per controller (<controller_address>.calibration and .magnetometer.csv). If the first is missing then run psmovepair again. If the latter is missing then run magnetometer_calibration again.