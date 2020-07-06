The INFRA-SAP data creation script creates a series of datasets designed to provide input to the market accesss analysis and the basic infrastructure atlas. There are a number of datasets that are included in the final QGIS map document, and most of these will be automatically linked to the extracted data folder.

## Manual changes to make
1. Change definition query on Cities
2. Change defintiion query on Other Countries

# Maps to make
_Italicized items are optional according to the cartographers opinion_

## Economics
1. Airports
2. Ports
3. Special economic zones
4. USGS mines
5. Highways (turn off tertiary)
6. Pastureland
7. Cropland

## Energy
### Base
1. Power plants (scaled by size)
2. Cities _(scaled by size)_
3. Transmission lines

### NTL
1. Combo NTL (where available)
2. _Transmission lines_

### Solar
1. Solar power plants (scaled by size)
2. Cities _(scaled by size)_
3. Transmission lines
4. Solar potential

### Wind
1. Wind power plants (scaled by size)
2. Cities _(scaled by size)_
3. Transmission lines
4. Wind potential

### ICT
1. Cities _(scaled by size)_
2. Cell towers categorized by type
3. Data centers (scaled by sq ft)
4. Submarine cables
5. GSMA coverage
   a. May need to assess if the data quality is worth the mapping

### Transport
1. Airports (scaled by internation seats)
2. Ports (scaled by outflows)
3. Border crossines
4. Highways
5. Railways

### INFRA Combined
1. Border crossings
2. Airports
3. Ports
4. Data centers
5. Special economic zones
6. Cities
7. Cell towers
8. Power plants (by type, no scaling)
9. Transmission lines
10. Railways
11. Highways (no tertiary)
