## Table of Contents
1. [Docker](#docker)
1. [Windows](#windows)
1. [Mac](#mac)
1. [Source](#source)

## Docker
```diff
+ The preferred installation method.
```

You can find both the latest development and released images on [Docker Hub](https://hub.docker.com/r/philosowaffle/peloton-to-garmin).  An example docker compose file can be found [here](https://github.com/philosowaffle/peloton-to-garmin/blob/master/docker-compose.yaml). You can personalize your [configuration](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration) by modifying the `configuration.local.json` file.

## Windows

P2G provides a compiled executable you can download and run on your machine.

For the latest stable version download the windows zip from the [latest Release](https://github.com/philosowaffle/peloton-to-garmin/releases).  For the latest development version download the windows zip directly from the [master branch](https://github.com/philosowaffle/peloton-to-garmin/tree/master/dist).

1. Unzip the folder
1. For configuration, find the file named `configuration.local.json`
    1. In the [App config](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config) section, set `"PythonAndGUploadInstalled": false`
    1. Make other config changes as needed
    1. Save and close the file
1. Find the file named `PelotonToGarminConsole.exe`
1. Double click to run it

You can personalize your [configuration](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration) by modifying the `configuration.local.json` file found in the same directory.

## Mac
```diff
- Garmin upload is not supported yet with this installation method, but is planned.
```

P2G provides a compiled app you can download and run on your machine.

For the latest stable version download the macos zip from the [latest Release](https://github.com/philosowaffle/peloton-to-garmin/releases).  For the latest development version download the maos zip directly from the [master branch](https://github.com/philosowaffle/peloton-to-garmin/tree/master/dist).

1. Unzip the folder
1. Find the file name `PelotonToGarminConsole`
1. Double click to run it

You can personalize your [configuration](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration) by modifying the `configuration.local.json` file found in the same directory.

## Source
1. Install [Python 3](https://www.python.org/downloads/) and pip
1. Install [dotent 5.0 runtime](https://dotnet.microsoft.com/download/dotnet/5.0/runtime)
1. Clone this repository
1. In the repository modify the `configuration.local.json`
1. Set `"PythonAndGUploadInstalled": true`
1. Open the command line

```
> cd peloton-to-garmin
> cd python
> pip install -r requirements.txt
> cd ../
> dotnet restore
> dotnet build
> dotnet run ./PelotonToGarminConsole/PelotonToGarminConsole.csproj
```
