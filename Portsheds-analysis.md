# Introduction
Network analysis, travel time, market access, and market sheds are all terms focused on measuring the time it takes to travel between locations; they are often used interchangeably, despite their minute differences. In this analysis, we have calculated travel time to major international ports using a global friction surface that primarily relies on motorized travel along roads (OpenStreetMap and Google Maps), but incorporates off-road travel as well through estimates incorporating landcover and elevation; see Weiss et al. (2018). For each cell in the travel time surface we generate total time to reach the port; we then apply time thresholds to those travel time estimates to generate portsheds describing the 6 hour, 12 hour, 1 day, 2 day, and 5 day travel time polygons. 

These polygonal extents are then used to summarize economic and population variables, as well as to generate maps. For economic summaries, we rely on VIIRS nighttime lights annual summaries. These data represent an image of the Earth at night, with a sensor archive running from April 2012 until Present.
### References
D.J. Weiss, A. Nelson, H.S. Gibson, W. Temperley, S. Peedell, A. Lieber, M. Hancher, E. Poyart, S. Belchior, N. Fullman, B. Mappin, U. Dalrymple, J. Rozier, T.C.D. Lucas, R.E. Howes, L.S. Tusting, S.Y. Kang, E. Cameron, D. Bisanzio, K.E. Battle, S. Bhatt, and P.W. Gething. A global map of travel time to cities to assess inequalities in accessibility in 2015. Nature (2018).   
### Links
[Global friction surface](https://gee.stac.cloud/2KvjgRJkQnQPA6V8ge9RYZeKetpVAtrtiN5SsAiGkxjFcoyubpHYgz8BKj?t=bands)  
[VIIRS Nighttime Lights](https://payneinstitute.mines.edu/eog/nighttime-lights/)  
[Code to generate portsheds](https://github.com/worldbank/INFRA_SAP/blob/master/Notebooks/ZON_INFRA_B_Ports_MA_Zonal.ipynb)  

# Examples
### Overlapping fixed travel times
For each port, a fixed travel time is calculated (i.e. - 1 hour) and used to assess the port shed. These travel sheds can overlap, identifying areas of potential competition

### Marketsheds
Each pixel in the study area (the globe) is assigned to the nearest port, creating a global coverage of nearest point.

_Figure 1 - Uzbekistan cities with overlapping travel time sheds (30 mins yellow, 60 mins red), alongside the marketseds in blue below_
![Exploration of market calculations using Uzbekistan cities as an example](https://github.com/worldbank/INFRA_SAP/blob/master/Documentation/UZB_Market_Shed_comparison.JPG)

## Travel Time Data
For this global analysis, we will use the global friction surface 2015, created by [Weiss et al. (2018)](https://developers.google.com/earth-engine/datasets/catalog/Oxford_MAP_friction_surface_2015_v1_0). This dataset calculates travel time at a ~1km level using land cover and OpenStreetMap (for roads)

## Analytics
Both of these calculations will result in a series of vector polygons describing the various market sheds. These polygons will then be used to summarize relavent economic data:
1. VIIRS nighttime lights - [VIIRS Data Download](https://ngdc.noaa.gov/eog/viirs/download_dnb_composites.html)
2. WorldPop gridded population - [WorldPop Data Download](https://www.worldpop.org/)