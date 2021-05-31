# [WIP]
```diff
- TODO - will need to update image urls to point to master on official release.
```
![Peloton To Garmin Banner](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/images/logo/readme_banner.png?raw=true "Peloton to Garmin Banner")
## Table of Contents
* [Feature Overview](#features)
* [Screenshots](#screenshots)
* [Install](https://github.com/philosowaffle/peloton-to-garmin/wiki/Quick-Start)
* [Configure](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration)
* [Migrating from v1 to v2](https://github.com/philosowaffle/peloton-to-garmin/wiki/Migrating-from-v1-to-v2)
* [Open Telemetry](https://github.com/philosowaffle/peloton-to-garmin/wiki/Open-Telemetry)
* [Troubleshooting](https://github.com/philosowaffle/peloton-to-garmin/wiki/Troubleshooting)
* Development - WIP

## Features

1. Syncs workout data from Peloton to Garmin Connect
1. Syncs on demand or on a cadence
1. Highly Configurable
1. Docker-ized
1. Syncs all available metric data from Peloton over to Garmin Connect
1. Syncs laps and target cadence when available
1. Synced workouts count towards Garmin Badges and Challenges
1. OpenTelemetry for the data nerds (prometheus, structured logs, jaeger)

### Typical Usage
1. You either manually start the application or have it running in the background polling Peloton for new workouts regularly
1. In either scenario, when a new workout is found, the application fetches all of the relevant workout data from Peloton
1. Based on your [configuration](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#format-config), P2G can save the raw data from Peloton as JSON, TCX, and/or FIT files
1. Based on your [configuration](https://github.com/philosowaffle/peloton-to-garmin/wiki/Configuration#garmin-config), P2G can then automatically upload either the TCX or FIT file to Garmin Connect

### Data Synced

Currently P2G syncs a host of metrics from Peloton including but not limited to:
1. HR
1. Cadence
1. Target Cadence
1. Distance
1. Power

## Screenshots

**Converted and imported Cycling Workout**
![Example Cycling Workout](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/images/example_cycle.png?raw=true "Example cycling workout")

**Converted and imported Cycling Workout Stats View**
![Example Cycling Workout Stats](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/images/example_cycle02.png?raw=true "Example cycling workout stats")

**Example Cadence Targets**
When cadence targets are available, they will show up on Garmin and a Lap will be created for each target change.
![Example Cycling Cadence Targets](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/images/cadence_target.png?raw=true "Example cycling cadence target")

**Example Laps**
If no cadence targets are provided but workout segments exist (warmup, ride, cooldown) then a Lap will be created for each workout segment.
![Example Cycling Cadence Targets](https://github.com/philosowaffle/peloton-to-garmin/blob/v2/images/example_laps.png?raw=true "Example cycling cadence target")
