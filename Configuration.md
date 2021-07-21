P2G supports configuration via command line arguments, environment variables, and local config file.  By default, P2G looks for a file named `configuration.local.json` in the same directory where it is run.  

1. [Quick Start](#quick-start)
1. [Config File](#config-file)
1. [Environment Variables](#environment-variables)
1. [Command Line Args](#command-line-args)
1. [Config Precedence](#confif-precedence)

## Quick Start

1. Modify your `configuratin.local.json` so that it matches the [example](https://github.com/philosowaffle/peloton-to-garmin/blob/master/configuration.example.json)
1. In the `App` section set `"EnablePolling": false,`
1. In the `Peloton` section set your peloton email and password
1. If you wish to upload to Garmin then in the `Garmin` section set your email/password and set `"Upload": true,`

## Config File
```diff
+ Recommended way to provide configuration.
```

A full example configuration file is provided [here](https://github.com/philosowaffle/peloton-to-garmin/blob/master/configuration.example.json).  The config file is written in json.  The configuration file supports live updates, meaning if you have P2G configured to poll Peloton then you can make changes to the config file without having to restart P2G. The only exceptions are:
1. Changes to `PollingIntervalSeconds` will not take effect until the current poll cycle has completed.
1. Changes to the `Observability` section still requires a restart of P2G.

### App Config
```
{
  "App": {
    "OutputDirectory": "./output",
    "WorkingDirectory": "./working",
    "SyncHistoryDbPath": "./syncHistory.json",
    "EnablePolling": true,
    "PollingIntervalSeconds": 86400,
    "PythonAndGUploadInstalled": true,
    "CloseWindowOnFinish": false
  }
}
```
1. `OutputDirectory` - Where downloaded and converted files should be saved to.
1. `WorkingDirectory` - The directory where P2G can work. When running, P2G will create and delete files and needs a dedicated directory to do that.
1. `SyncHistoryDbPath` - The path to the `syncHistory.json` file. This is the file that saves your sync history which can be used to avoid attempting to upload duplicates.
1. `EnablePolling` - True if you wish P2G to run continuously and poll Peloton for new workouts.
1. `PollingIntervalSeconds` - The polling interval in seconds. Be warned, that setting this to a frequency of hourly or less may get you flagged by Peloton as a bad actor and they may reset your password.
1. `PythonAndGUploadInstalled` - [DEPRECATED] Switch to [Garmin.UploadStrategy](#garmin-config)
1. `CloseWindowOnFinish` - `true` if you wish the console window to close automatically when the program finishes. Not that if you have Polling enabled the program will never 'finish' as it remains active to poll regularly.

### Format Config
```
{
  "Format": {
    "Fit": true,
    "Json": false,
    "Tcx": false,
    "SaveLocalCopy": false,
    "IncldudeTimeInHRZones": false,
    "IncludeTimeInPowerZones": false,
    "DeviceInfoPath": "./deviceInfo.xml"
  }
}
```
1. `Fit` - true indicates you wish a fit file to be created
1. `Json` - true indicates you wish a json file of the raw Peloton data to be created
1. `Tcx` - true indicates you wish a tcx file to be created
1. `SaveLocalCopy` - true indicates that you wish these files to the [OutputDirectory](#app-config)
1. `IncludeTimeInHRZones` - Only use this if you are unable to configure your Max HR on Garmin Connect.  When set to True, P2G will attempt to capture the time spent in each HR Zone per the data returned by Peloton. This is only captured in FIT files (not tcx).  On Garmin Connect, you will be able to view your `Time In Zones` bar chart which will accurately reflect the amount of time spent in each HR zone according to the data recorded by Peloton, however the Garmin Connect UI will not display the HR value ranges, just the Zone number.
1. `IncludePowerInHRZones` - Only use this if you are unable to configure your FTP and Power Zones on Garmin Connect.  When set to True, P2G will attempt to capture the time spent in each Power Zone per the data returned by Peloton. This is only captured in FIT files (not tcx).  On Garmin Connect, you will be able to view your `Time In Zones` bar chart which will accurately reflect the amount of time spent in each Power zone according to the data recorded by Peloton, however the Garmin Connect UI will not display the Power value ranges, just the Zone number.
1. `DeviceInfoPath` - [Optional] The path to your `deviceInfo.xml` file. This file can be used to change what device displays on Garmin Connect for your Peloton activities.

### Peloton Config
```
{
  "Peloton": {
    "Email": "peloton@gmail.com",
    "Password": "peloton",
    "NumWorkoutsToDownload": 1,
    "ExcludeWorkoutTypes": [ "meditation" ]
  }
}
```
1. `Email` - Your Peloton email used to sign in
1. `Password` - Your Peloton password used to sign in
1. `NumWorkoutsToDownload` - The default number of workouts to download.  As an example, if your [polling interval](#app-config) is set to hourly, then you may want to set this value to 4 or greater. This ensures if you did four 15min workouts during that hour they would all be captured.  If you set this to 0, then the program will ask you to enter a value each time to run it.
1. `ExcludeWorkoutTypes` - a comma separated list of workout types that you do not want P2G to download/convert/upload.  A list of workout types can be found [here]().  Use cases:
    1. You take a wide variety of Peloton classes, including meditation and you want to skip uploading meditation classes.
    1. You want to avoid double-counting activities you already track directly on a Garmin device, such as outdoor running workouts.
```diff
- TODO: document workout types
```

### Garmin Config
```
{
  "Garmin": {
    "Email": "garmin@gmail.com",
    "Password": "garmin",
    "Upload": false,
    "FormatToUpload": "fit",
    "UploadStrategy": 0
  }
}
```
- `Email` - Your Garmin email used to sign in
- `Password` - Your Garmin password used to sign in
- `Upload` - true indicates you wish downloaded workouts to be automatically uploaded to Garmin for you.
- `FormatToUpload` - `fit` or `tcx` You can only choose one format to upload.  Ensure that the format you specify here has been enabled in the [format config section](#format-config)
- `UploadStrategy` - Allows configuring different upload strategies for syncing with Garmin.
  - `0 - PythonAndGuploadInstalledLocally` - You can use this strategy if Python3 and the [garmin-uploader](https://github.com/La0/garmin-uploader) are already installed on your machine.  This means you have either manually installed these dependencies or you are using the Docker container which has these dependencies available.
  - `1 - WindowsExeBundledPython` - If you are running the windows exe you can use this or 2.
  - `2 - NativeImplV1` - Experimental upload strategy you can test out if 0 or 1 are not working for you.

### Observability Prometheus Config
```
{
  "Observability": {

    "Prometheus": {
      "Enabled": false,
      "Port": 4000
    }
  }
}
```
1. `Enabled` - true indicates you wish P2G to create and serve prometheus metrics. The metrics will be served at `http://localhost:{port}/metrics`
1. `Port` - the port that the metrics should be served on

Example Prometheus scraper config:
```
- job_name: 'p2g'
    scrape_interval: 60s
    static_configs:
      - targets: [<p2gIPaddress>:<p2gPort>]
    tls_config:
      insecure_skip_verify: true
```

### Observability Tracing Config
```
{
  "Observability": {

    "Jaeger": {
      "Enabled": false,
      "AgentHost": "localhost",
      "AgentPort": 6831
    }
  }
}
```
1. `Enabled` - true indicates P2G should collect and publish Jaeger traces
1. `AgentHost` - the host address for your jaeger agent
1. `AgentPort` - the port for your jaeger agent

### Observability Logs Config
```
{
  "Observability": {

    "Serilog": {
      "Using": [ "Serilog.Sinks.Console", "Serilog.Sinks.File", "Serilog.Sinks.Elasticsearch", "Serilog.Sinks.Grafana.Loki" ],
      "MinimumLevel": "Debug",
      "WriteTo": [
        { "Name": "Console" },
        {
          "Name": "File",
          "Args": {
            "path": "./output/log.txt",
            "rollingInterval": "Day",
            "retainedFileCountLimit": 7
          }
        },
        {
          "Name": "Elasticsearch",
          "Args": {
            "nodeUris": "http://192.168.1.95:9200",
            "indexFormat": "p2g-logs-{0:yyyy.MM.dd}"
          }
        },
        {
          "Name": "GrafanaLoki",
          "Args": {
            "uri": "http://192.168.1.95:3100",
            "textFormatter": "Serilog.Sinks.Grafana.Loki.LokiJsonTextFormatter, Serilog.Sinks.Grafana.Loki",
            "labels": [
              {
                "key": "app",
                "value": "p2g"
              }
            ]
          }
      ]
    }
  }
}
```
1. `Using` - a list of sinks you would like to configure.
1. `MinimumLevel` - `[Verbose, Debug, Information, Warning, Error, Fatal]` The minimum level to write.
1. `WriteTo` - define config for the various sinks you would like to write to

More detailed information about configuring Logging can be found on the [Serilog Config Repo](https://github.com/serilog/serilog-settings-configuration#serilogsettingsconfiguration--).

## Environment Variables
All of the values defined in the `configuration.local.json` file can also be defined as Environment variables. This functionality is provided by the default dotnet [IConfiguration interface](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-5.0#environment-variables).  The variables use the following convention (note the use of both single and double underscore):

```
P2G_CONFIGSECTION__CONFIGPROPERTY=value
```

Simple Example for the [App config section](#app-config).
```
P2G_APP__OUTPUTDIRECTORY
P2G_APP__WORKINGDIRECTORY
P2G_APP__ENABLEPOLLING
P2G_APP__POLLINGINTERVALSECONDS
P2G_APP__PYTHONANDGUPLOADINSTALLED
```

For config sections that use arrays like [Peloton ExcludeWorkoutTypes](#peloton-config)
```
P2G_PELOTON__EXCLUDEWORKOUTTYPES__0="meditation"
P2G_PELOTON__EXCLUDEWORKOUTTYPES__1="stretching"
P2G_PELOTON__EXCLUDEWORKOUTTYPES__2="yoga"
...and so on
```

For nested sections like the [Observability section](#observability-logs-config), continue to use the same naming convention of defining the entire json path using `__` double underscores, and 0 based indexing for array values.
```
P2G_OBSERVABILITY__SERILOG__WRITETO__0__NAME="File"
```

## Command Line Args
All of the values defined in the `configuration.local.json` file can also be defined as command line arguments. This functionality is provided by the default dotnet [IConfiguration interface](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-5.0#command-line).

## Config Precedence
The following defines the precedence in which config definitions are honored.  With the first item overriding any below it.

1. Command Line
1. Environment Variables
1. Config File

For example, if you defined your Peloton credentials ONLY in the Config file, then the Config file credentials will be used.  If you defined your credentials in both the Config file AND the Environment variables, then the Environment variable credentials will be used.  And if you defined credentials in all 3 methods (config, env, and command line), then the credentials provided via the command line will be used.

