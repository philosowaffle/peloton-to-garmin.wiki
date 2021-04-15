# [WIP]
```diff
- TODO - will need to update image urls to point to master on official release.
```
![Peloton To Garmin Banner](https://github.com/philosowaffle/peloton-to-garmin/blob/fitFiles/images/logo/readme_banner.png?raw=true "Peloton to Garmin Banner")
## Table of Contents
* [Feature Overview](#features)
* [Screenshots](#screenshots)
* [Quick Start Guide](https://github.com/philosowaffle/peloton-to-garmin/wiki/Quick-Start)
* [Configuration](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration)
* [Migrating from v1 to v2](https://github.com/philosowaffle/peloton-to-garmin/wiki/Migrating-from-v1-to-v2)
* [Troubleshooting](https://github.com/philosowaffle/peloton-to-garmin/wiki/Troubleshooting)
* Development - WIP

## Features

### Sync Workouts between Peloton and Garmin

P2G can download your most recent Peloton workouts, convert them to a format Garmin understands, and then upload them to Garmin Connect.  Currently P2G captures a host of metrics from Peloton including but not limited to:

1. HR
1. Cadence
1. Target Cadence
1. Distance
1. Power

### Syncs on Demand or on a Cadence

P2G can be setup to either sync on demand, or sync on its own and poll Peloton for new workouts every so often.

### Configurable

P2G lets you control how often workouts are fetched, how many are grabbed each time, what formats are exported, and much more.

### Docker-ized

The easiest way to get started for the techies!

### Observability

P2G supports OpenTelemetry observability and produces structured logs, metrics, and traces.

## Screenshots

**Converted and imported Cycling Workout**
![Example Cycling Workout](https://github.com/philosowaffle/peloton-to-garmin/blob/fitFiles/images/example_cycle.png?raw=true "Example cycling workout")

**Converted and imported Cycling Workout Stats View**
![Example Cycling Workout Stats](https://github.com/philosowaffle/peloton-to-garmin/blob/fitFiles/images/example_cycle02.png?raw=true "Example cycling workout stats")

**Example Cadence Targets**
When cadence targets are available, they will show up on Garmin and a Lap will be created for each target change.
![Example Cycling Cadence Targets](https://github.com/philosowaffle/peloton-to-garmin/blob/fitFiles/images/cadence_target.png?raw=true "Example cycling cadence target")

**Example Laps**
If no cadence targets are provided but workout segments exist (warmup, ride, cooldown) then a Lap will be created for each workout segment.
![Example Cycling Cadence Targets](https://github.com/philosowaffle/peloton-to-garmin/blob/fitFiles/images/example_laps.png?raw=true "Example cycling cadence target")
