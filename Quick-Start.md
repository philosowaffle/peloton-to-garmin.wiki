## Table of Contents
1. [Docker](#docker)
1. [Windows](#windows)
1. [Mac](#mac)
1. [Source](#source) (Mac/Linux/Developers)
1. [Latest Executable](#latest-executable)

## Docker
```diff
+ The preferred installation method.
```

You can find both the latest development and released images on [Docker Hub](https://hub.docker.com/r/philosowaffle/peloton-to-garmin).  An example docker compose file can be found [here](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/docker-compose.yaml). You can personalize your [configuration](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration) by modifying the `configuration.local.json` file.

1. Create a docker-compose.yaml that matches the [example](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/docker-compose.yaml)
1. In the same directory create a `configuration.local.json` file that matches the [example config](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/configuration.example.json)
1. Make additional changes to the config as needed
1. `docker compose up -d`

Folders will be created for `output` and `working`. `working` is where P2G works and you will see it writing and deleting files there as needed.  `output` is where any workouts you ask P2G to save will be written.  The log file can also be found here.

## Windows

P2G provides a compiled executable you can download and run on your machine.

For the latest stable version download the windows zip from the [latest Release](https://github.com/philosowaffle/peloton-to-garmin/releases).  For the latest development version follow the instructions [here](#latest-executable).

1. Unzip the folder
1. For configuration, find the file named `configuration.local.json`
    1. In the [App config](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config) section, set `"PythonAndGUploadInstalled": false`
    1. Make other [config](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration) changes as needed
    1. Save and close the file
1. Find the file named `PelotonToGarminConsole.exe`
1. Double click to run it

## Mac
1. Install [Python 3](https://www.python.org/downloads/) and pip
1. Clone this repository or [download](https://github.com/philosowaffle/peloton-to-garmin/archive/v2.zip) a copy and unzip it.
1. In the folder where you placed the code, find the file named `configuration.example.json`. Make a copy of it and name the copy `configuration.local.json`.
1. In a text editor of your choice, modify the file `configuration.local.json`
    1. In the [App config](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config) section, set `"PythonAndGUploadInstalled": true`
    1. Make other [config](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration) changes as needed
    1. Save and close the file
1. Open the command line, the below steps are one time setup
```
> cd peloton-to-garmin
> cd python
> pip install -r requirements.txt   --Note your system may require you use pip3 instead of pip
```
1. In Finder find the application `PelotonToGarminConsole`
1. Double click to run it

Based on various Mac security permissions, it may not allow you to run the compiled application, in which case you will need to follow the instructions to run from [Source](#source).

## Latest Executable
1. Go to the [latest build actions](https://github.com/philosowaffle/peloton-to-garmin/actions/workflows/publish_distros.yml)
1. Click on the first item in the list with a green checkmark, this will be the latest successful build.
1. On the summary page, at the bottom you will see a section called `Artifacts` with various builds attached. Click on one of these builds to download for your operating system.

## Source
1. Install [Python 3](https://www.python.org/downloads/) and pip
1. Install [dotent 5.0 runtime](https://dotnet.microsoft.com/download/dotnet/5.0/runtime)
1. Clone this repository or [download](https://github.com/philosowaffle/peloton-to-garmin/archive/v2.zip) a copy and unzip it.
1. In the folder where you placed the code, find the file named `configuration.example.json`. Make a copy of it and name the copy `configuration.local.json`.
1. Move `configuration.local.json` into the `src/PelotonToGarminConsole` dirctory.
1. In a text editor of your choice, modify the file `configuration.local.json`
    1. In the [App config](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#app-config) section, set `"PythonAndGUploadInstalled": true`
    1. Make other [config](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration) changes as needed
    1. Save and close the file
1. Open the command line, the below steps are one time setup

```
> cd peloton-to-garmin
> cd python
> pip install -r requirements.txt   --Note your system may require you use pip3 instead of pip
> cd ../
> dotnet restore
> dotnet build
```
1. Now you are ready to run the application with the following command:
```
> dotnet run ./src/PelotonToGarminConsole/PelotonToGarminConsole.csproj
```