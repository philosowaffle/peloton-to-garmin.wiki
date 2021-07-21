Version 2 of P2G is a complete rewrite of Version 1 into dotnet. Version 2 has feature parity with Version 1 and additional new features. One of the key benefits of Version 2 over Version 1 is the ability to generate and upload FIT files. FIT files are able to capture more data than the TCX format used in Version 1.

Version 2 will not interfere with your Version 1 install, so if anything doesn't work for you on V2, you can always return to using V1.

# 1. Backup Your Current Config
1. Navigate to where you currently have version 1 installed
1. Rename the folder to something like `p2g_v1`

# 2. Download v2
1. Follow the [Quick Start guide](https://github.com/philosowaffle/peloton-to-garmin/wiki/Quick-Start) to download and install P2G v2 for your system

# 3. Migrate your Config
1. Find your original v1 `config.ini` file and open it
1. In a new window, find the v2 `configuration.local.json` file and open it
1. Below walks through section by section how they map to the new config values.  A full walkthrough of the new config and an example config can be found on the [Configuration page](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration).

## PELOTON Section
```
[PELOTON]
Email = pelotonEmail@example.com
Password = pelotonPassword
WorkoutTypes = cycling, strength 
```

1. This section maps to the [Peloton Section](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#peloton-config) in the new config.
    1. Password and Email map to their respective counterparts
    1. WorkoutTypes - In V1 this was a list of workout types to _Include_, in v2 this was changed to be a list of workouts to _Exclude_ and is mapped in the [ExcludeWorkoutTypes](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#peloton-config) field.
## GARMIN Section
```
[GARMIN]
UploadEnabled = false
Email = garminEmail@example.com
Password = garminPassword
```

1. This section maps directly to the [Garmin Section](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#garmin-config) in v2.
1. You will additionally need to specify a `FormatToUpload` type if you set `"Upload": true`. You can read more about this on the [configuration page](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#garmin-config).
## PTOG Section
```
[PTOG]
EnablePolling = false
PollingIntervalSeconds = 600
```

1. This section maps to [App Section](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config) in the new config.  There are some additional new settings you will need to configure in that section as well.
## OUTPUT Section
```
[OUTPUT]
Directory = Output
WorkingDirectory = Working
ArchiveDirectory = Archive
RetainFiles = true
ArchiveFiles = true
SkipDownload = true
ArchiveByType = true
```

1. This section maps to two different areas of the new config.  And the behavior has changed slightly as well.
1. [App Section](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config)
    1. WorkingDirectory => WorkingDirectory
    1. ArchiveDirectory => OutputDirectory
1. [Format Section](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#format-config)
    1. RetainFiles => SaveLocalCopy
    1. SkipDownload => not supported
    1. ArchiveByType => You can individually set `Fit`, `Tcx`, `Json`, to TRUE (coupled with `"SaveLocalCopy": true`) to indicate you would like these formats saved.  But this no longer organizes the saved files by workout type.

## LOGGER Section
```
[LOGGER]
LogFile = peloton-to-garmin.log
LogLevel = INFO
```
1. This section maps to the [Observability Section](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#observability-logs-config) in the new config and has quite a few new features for power users.  For the general use case, the below config should be sufficient.
```
"Observability": {

    "Serilog": {
      "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File" ],
      "MinimumLevel": "Information",
      "WriteTo": [
        { "Name": "Console" },
        {
          "Name": "File",
          "Args": {
            "path": "./peloton-to-garmin.txt",
            "rollingInterval": "Day",
            "retainedFileCountLimit": 7
          }
        }
      ]
    }
  }
```
## DEBUG Section
```
[DEBUG]
PauseOnFinish = true
```

1. [App.CloseWindowOnFinish](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config) - In V2 P2G will leave the console open by default giving you a chance to read any log output before manually closing the window. If you would like the window to close automatically on finish then you can set CloseWindowOnFinish to true.
