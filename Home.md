## SCALE-LETKF realtime system on Oakforest-PACS

## Overview
**SCALE-LETKF realtime system** is an experimental real-time weather forecast system for Japan area utilizing SCALE-LETKF with multiple domains.   

The system is currently running on Oakforest-PACS and produces forecasts for multiple domains every 6 hours.  


HTML tools for quicklook and monitoring are available at  
 [http://daweb.r-ccs27.riken.jp/~amemiya/scale/](http://daweb.r-ccs27.riken.jp/~amemiya/scale/) (accessible only inside R-CCS net).

## Analysis and forecast domains 

* Analysis

| Domain | dx | Observation data | DA Cycle length | Initial/boundary data |
| --- | --- | --- | --- |  --- | 
| [D1](https://github.com/gylien/scale-letkf/wiki/realtime-D1-analysis-and-forecast) | 18 km | NCEP PREPBUFR | 6 hours | NCEP GFS |
| (D4) | 250 m | Phased Array Weather Radar | 30 sec | D3 forecast |

* Forecasts

| Domain | dx | Forecast length | Member | Initial/boundary data |
| --- | --- | --- |  --- |  --- | 
| [D1](https://github.com/gylien/scale-letkf/wiki/realtime-D1-analysis-and-forecast) | 18 km | 5 days | 1 (mdet) | D1 analysis / NCEP GFS |
| [D2](https://github.com/gylien/scale-letkf/wiki/realtime-D2-forecast)* | 6 km | 18 hours | 50 | D1 analysis |
| [D3](https://github.com/gylien/scale-letkf/wiki/realtime-D3-forecast) | 1 km | 6 hours | 50 | D2 forecast |
| (D4) | 250 m | 30 min | 1 | D4 analysis / D3 forecast |

\* D2 forecast is performed as an online-nesting system combined with D1.  

<img src="https://github.com/aamemiya/shared_image/blob/master/map_d1-4.png" width="450px">

## Sources
### SCALE-RM
Current version 
[https://gitlab.com/scale-met/scale/tree/5.3.x_LETKF/](https://gitlab.com/scale-met/scale/tree/5.3.x_LETKF/)  
(Do not use the master branch [http://scale.aics.riken.jp/ja/download/index.html](http://scale.aics.riken.jp/ja/download/index.html) : There are some differences including additional namelists)

### SCALE-LETKF
Branch [realtime_fcst_D1-3_ope](https://github.com/gylien/scale-letkf/tree/realtime_fcst_D1-3_ope) is currently used.  

For the innermost domain for PAWR assimilation, branch [dacycle_OFP](https://github.com/gylien/scale-letkf/tree/dacycle_OFP) is developed. 

## Reference
[Lien et al. 2017](https://www.jstage.jst.go.jp/article/sola/13/0/13_2017-001/_article/-char/ja/)
