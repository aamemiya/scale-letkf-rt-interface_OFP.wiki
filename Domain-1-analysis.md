## Overview

| | |
| --- | --- |
| Target area | Japan |
| Map projection | Lambert |
| dx | 18 km |
| # of grids | nx=320, ny=240 |
| Model top | 28.8 km |
| vertical levels | 60 |
| dt | 40 min |
| Analysis cycle | 6 hours |
| Boundary data | [NCEP GFS analysis and forecast](Downloading-NCEP-GFS-and-PREPBUFR-data) |
| Observation data | [NCEP PREPBUFR](Downloading-NCEP-GFS-and-PREPBUFR-data) |

## Initilization
under construction

## Start a 6-hour analysis cycle from an existing initial condition
The initial time for the next analysis cycle is recorded in `admin_cycle.time` (format: YYYY-MM-DD HH).  
The script `admin_cycle.sh` is dedicated to run a single 6-hour analysis.

     nohup admin_cycle.sh &> admin_cycle.log &

## Automatic run
`auto_cycle.sh` is dedicated to the automatic realtime execution of domain 1 analysis cycle. 
This automatically calls `admin_cycle.sh` recursively when observation and boundary data gets ready. 

     nohup auto_cycle.sh &> auto_cycle.log & 