Calculating marktet sheds based on travel time is an established tool, although the scale, methods, and destinations vary between applications. In this case, we are leveraging the global friction surface 2015 to calculate travel time to ~175 ports across the globe. Using travel time, we can calculate two types of market sheds:

### Overlapping fixed travel times
For each port, a fixed travel time is calculated (ie 1 hour) and used to assess the port shed. These travel sheds can overlap, identifying areas of potential competition

### Marketsheds
Each pixel in the study area (the globe) is assigned to the nearest port, creating a global coverage of nearest point.

_Figure 1 - Uzbekistan cities with overlapping travel time sheds (30 mins yellow, 60 mins red), alongside the marketseds in blue below_
![Exploration of market calculations using Uzbekistan cities as an example](https://github.com/worldbank/INFRA_SAP/blob/master/Documentation/UZB_Market_Shed_comparison.JPG)

## Analytics
Based on both of these calculations, we can summarize a number of variables 