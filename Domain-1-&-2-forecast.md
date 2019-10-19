## Overview
| | | |
| --- | --- | --- |
| Target area | Japan | SW Japan |
| Map projection | Lambert | Lambert |
| dx | 18 km | 6 km |
| # of grids | nx=320, ny=240 | nx=320, ny=320 |
| Model top | 28.8 km | 28.8 km |
| vertical levels | 60 | 60 |
| dt | 40 min | 40 min |
| Forecast length | 24 hours |
| Boundary data | [NCEP GFS analysis and forecast](Downloading-NCEP-GFS-and-PREPBUFR-data) | Domain 1 forecast (online)|

## Start a 6-hour analysis cycle from an existing initial condition
The initial time for the next analysis cycle is recorded in `admin_cycle.time` (format: YYYY-MM-DD HH).  
The script `admin_cycle.sh` is dedicated to run a single 6-hour analysis.

     nohup admin_fcst_d1-2.sh "2019-10-10 00:00:00" &

Progress is recorded in the log file `admin_fcst_d1-2.log`

## Automatic run
`auto_cycle.sh` is dedicated to the automatic realtime execution of domain 1 analysis cycle. 
This automatically calls `admin_cycle.sh` recursively when observation and boundary data gets ready. 

     nohup auto_fcst_d1-2.sh &> auto_fcst_d1-2.log & 