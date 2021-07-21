When you use P2G to convert a workout a default device will be associated with the workout. This default device is needed in order for your workouts to count towards Challenges and Badges on Garmin Connect.  This means that when you view your workout on Garmin Connect, you may see a device that is different than the device you actually own and use. If you would prefer this device to match your actual personal device, you can follow the instructions below.

**Note:** Choosing to configure/not configure your personal device will not impact your workouts on Garmin Connect in anyway other than a cosmetic change.

# 1. Get your current device info
1. Log on to Garmin connect and find an activity you recorded with your device
1. In the upper right hand corner of the activity, click the gear icon and choose `Export to TCX`
1. A TCX file will be downloaded to your computer

# 2. Prepare your device info for P2G
1. Find the TCX file you downloaded in part 1 and open it in any text editor.
1. Use `ctrl-f` (`cmd-f` on mac) to find the `<Creator` section in the file, it will look similar to this [device info example](https://github.com/philosowaffle/peloton-to-garmin/blob/master/deviceInfo.sample.xml).
1. Delete everything else in the file except this `Creator` section
1. If your `Creator` section contains something like `<Creator xsi:type="Device_t">`, delete the `xsi...` so that the final structure matches the [device info example](https://github.com/philosowaffle/peloton-to-garmin/blob/master/deviceInfo.sample.xml).
1. Save the file as `deviceInfo.xml` and close

# 3. Configure P2G to use the device info file
1. Move your prepared `deviceInfo.xml` file so that it is in your P2G folder
1. Open your `configuration.local.json` file
1. Configure the [Format.DeviceInfoPath](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#format-config) setting with the fully qualified or relative path to your `deviceInfo.xml` file.  If you are using Docker, ensure you have mounted the file so it will be available in the container.

# 4. Done!
Your future workouts will now show the device info you configured. :)