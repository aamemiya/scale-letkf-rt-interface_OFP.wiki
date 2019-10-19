## Overview



|  | Domain 1 | 
| --- | --- | 
| Target area | Japan | 
| Map projection | Lambert |
| dx | 18 km | 
| # of grids | nx=320, ny=240 | 
| Model top | 28.8 km | 
| vertical levels | 60 | 
| dt | 40 min | 
| Forecast length | **5 days** | 
| Boundary data | [NCEP GFS analysis and forecast](Downloading-NCEP-GFS-and-PREPBUFR-data) |

## Start a 6-hour analysis cycle from an existing initial condition
The script `admin_cycle.sh` is dedicated to run a single forecast.  
Specify initial time (format: YYYY-MM-DD HH:MM:SS).

     nohup admin_fcst_d1-2.sh "2019-10-10 00:00:00" &

Progress is recorded in a log file `admin_fcst_d1-2.log`.

## Automatic run
`auto_fcst_d1-2.sh` is dedicated to the automatic realtime execution of domain 1 and 2 forecasts. 
This automatically calls `admin_fcst_d1-2.sh` recursively when the initial domain 1 analysis gets ready. 

     nohup auto_fcst_d1-2.sh &> auto_fcst_d1-2.log & 