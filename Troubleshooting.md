Got a question that isn't answered here? Head on over to the [discussion forum](https://github.com/philosowaffle/peloton-to-garmin/discussions) to get more help.

# Table of Contents
1. [Docker syncHistory.json missing](#docker-syncHistory.json-missing)
1. [My config file is not working](#my-config-file-is-not-working)
1. [My HR/Power Zones are missing the range values](#my-zones-are-missing-the-range-values)
1. [Where can I find V1](#where-can-I-find-v1)



***
# Docker syncHistory.json missing
1. By default the `syncHistory.json` file is written to `/app/syncHistory.json` in the container.  
1. If you wish to have access to this file so that you can modify it, then in your `configuration.local.json` [App](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config) section set `"SyncHistoryDbPath": "./output/syncHistory.json"`.  If the file does not exist in this location, it will be created on first run.
# My config file is not working
1. Windows/Mac Executable - Ensure you config is saved in a file named `configuration.local.json` that is in the same directory as the executable.
1. Docker - Ensure you are correctly passing in a config file named `configuration.local.json`
1. Verify your config file is in valid json format.  You can copy paste the contents into [this online tool](https://jsonlint.com/?code=) to verify.
# My Zones are missing the range values
If your zone values are missing for either HR or Power you may have the [config values](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#format-config) `IncludeTimeInHrZone` and/or `IncludeTimeInPowerZones` set to `true`.  In most cases, you will want to leave these as false and let Garmin calculate this data for you.  In the event that you do not have a Garmin device that allows you to set your Max HR or FTP values, then you can choose to set these two config values to `true`. However, the known side effect is that you will only see the Zone Number information in Garmin Connect, and not the actual Zone values. Your Peloton FTP is also captured on Garmin Connect with the workout, so you can calculate the exact zone watt values if needed.
![Missing Zones Image](https://github.com/philosowaffle/peloton-to-garmin/blob/master/images/missing_zone_values.png?raw=true "Missing Zones Image")

# Where Can I Find V1
You can always find the latest version of V1 [here](https://github.com/philosowaffle/peloton-to-garmin/tree/v1).  The latest docker image for V1 has moved to `philosowaffle/peloton-to-garmin:v1-latest`