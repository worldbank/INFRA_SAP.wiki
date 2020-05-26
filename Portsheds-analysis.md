Calculating marktet sheds based on travel time is an established tool, although the scale, methods, and destinations vary between applications. In this case, we are leveraging the global friction surface 2015 to calculate travel time to ~175 ports across the globe. Using travel time, we can calculate two types of market sheds:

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