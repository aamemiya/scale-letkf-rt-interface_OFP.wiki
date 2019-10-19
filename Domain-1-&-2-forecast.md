## Overview
| | | |
| --- | --- | --- |
|  | Domain 1 | Domain 2 |
| Target area | Japan | SW Japan |
| Map projection | Lambert | Lambert |
| dx | 18 km | 6 km |
| # of grids | nx=320, ny=240 | nx=320, ny=320 |
| Model top | 28.8 km | 28.8 km |
| vertical levels | 60 | 60 |
| dt | 40 min | 40 min |
| Forecast length | 24 hours | 24 hours |
| Boundary data | [NCEP GFS analysis and forecast](Downloading-NCEP-GFS-and-PREPBUFR-data) | Domain 1 forecast (online)|

## Start a 6-hour analysis cycle from an existing initial condition
The script `admin_cycle.sh` is dedicated to run a single forecast.  
Specify initial time (format: YYYY-MM-DD HH:MM:SS).

     nohup admin_fcst_d1-2.sh "2019-10-10 00:00:00" &

Progress is recorded in a log file `admin_fcst_d1-2.log`.

## Automatic run
`auto_fcst_d1-2.sh` is dedicated to the automatic realtime execution of domain 1 and 2 forecasts. 
This automatically calls `admin_fcst_d1-2.sh` recursively when the initial domain 1 analysis gets ready. 

     nohup auto_fcst_d1-2.sh &> auto_fcst_d1-2.log & 