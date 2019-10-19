The extended forecast up to 5 days ahead can be performed separately from the main system.   
This forecast is currently displayed on [the demonstration screen](http://daweb.r-ccs27.riken.jp/~amemiya/scale/mapwall.php) in the lab room.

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

## Start a single forecast 
The script `admin_fcst_d1_ext.sh` is dedicated to run a single forecast.  
Specify initial time (format: YYYY-MM-DD HH:MM:SS).

     nohup admin_fcst_d1_ext.sh "2019-10-10 00:00:00" &

Progress is recorded in a log file `admin_fcst_d1_ext.log`.

## Automatic run
`auto_fcst_d1_ext.sh` is dedicated to the automatic realtime execution of domain 1 extended forecasts. 
This automatically calls `admin_fcst_d1.sh` recursively when the initial domain 1 analysis gets ready. 
Specify initial time to start the forecast.  
Multiple forecasts from different initial times can be performed simultaneously. In the case below, forecasts from `2019-10-10 00:00:00` and `2019-10-10 06:00:00` (or more) may start at almost the same time.  

     nohup auto_fcst_d1_ext.sh "2019-10-10 00:00:00" &> auto_fcst_d1_ext.log & 
