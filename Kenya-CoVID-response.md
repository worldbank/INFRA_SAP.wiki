In support of the World Bank's ongoing support to the CoVID response in Africa, the INFRA-SAP team has partnered with the Chief Economist of HD to analyze the preparedness of the health system to respond to CoVID, focusing on ideas around infrastructure: access to facilities, demographics, electrification, and connectivity.

# Methodology
We have received data describing ~11,000 health facilities in Kenya, ranging from pharmacies to ICU-enabled hospitals; ~70 of these have been identified as critical care locations in CoVID planning. The goal of this analysis is to map access to these facilites, and identify their capacity as it relates to infrastructure. To do this, we will compare the locations of facilities to:
- Electrification (as defined by the [Global Electrification Platform](https://electrifynow.energydata.info/))
- Cellular coverage (as defined by the GSMA, see [here for World Bank staff](https://datacatalog.worldbank.org/dataset/world-gsma-cellular-coverage) or [here for general information](https://www.gsma.com/coverage/) 
- Market access 

For market access we measure travel time to nearest health facility, and travel time to nearest critical-care facility. Using these access maps, we summarize population with access to services at the ward level across the country.
![Travel time to any facility](https://github.com/worldbank/INFRA_SAP/blob/master/Documentation/TT_any_facility.png)
![Ward-level population with access to facilities](https://github.com/worldbank/INFRA_SAP/blob/master/Documentation/WARDS_AllFacilities_PopulationWithoutAccess.png)

# [Data Sources](https://datacatalog.worldbank.org/dataset/infrastructure-assessment-health-facilities)
This project relies on a large, disparate set of data:

## Hospital Data
### SDI survey
TBD
### Hospital inventory
Contains 11,544 public and private facilities, from which 10,131 have GPS coordinates. This list has been compiled by KEMRI Wellcome Trust Research Programme experts over the years and it is the most up-to-date health facility roster that exists in Kenya. It contains information on County, Sub-County, Ward, a master facility code (which can be used to link it to the official government list), facility name, type, ownership, and operational status. Furthermore, this list is merged with a smaller “official” government list that contains 9,656 facilities and information on the number of beds.

Contains 9,947 facilities. We use all facilities that:​

* Have GPS coordinates​
* Are functional​
* Are of any type EXCEPT: VCT centres​, blood centre​, funeral home (stand-alone), hospice​, radiology unit​, regulatory body. ​
### Critical-care facilities
Subsample from all health facilities in the country that have ICU beds available. The data was verified by phone by KEMRI staff, who called some of the hospitals when in doubt. ​Contains 71 hospitals that have ICU beds and are, thus, able to deal with COVID-19 complications

## Geospatial data
### Connectivity (GSMA data)
The World Bank has licnesed cellular coverage from Collins Bartholomew, [learn more here](https://www.gsma.com/coverage/). It is generated through a combination of operator submitted data and coverage from [OpenCellID](https://opencellid.org/#zoom=16&lat=37.77889&lon=-122.41942)
### Electrification data
The [Global Electrification Platform](https://electrifynow.energydata.info/) is a platform and set of tools designed to allow users to customize and explore least-cost electrification solutions. While those solutions were not used in this tool, the baseline data calculated for the modelling includes estimations of current electrification. We used these data to attribute both wards and hospitals with electrification numbers:
* wards: all electrified settlements within a ward are identified, and the electrified and un-electrified population are summarized
* facilities: all health facilities are attached to a settlement, and that settlement's electrification status is attached to the facility. **Note that the individual facility may have independant source of electricity, such as a diesil generator, we have no capacity to assess that.**
### Market access
We leverage the methodology of the [Global Friction Surface 2015](https://developers.google.com/earth-engine/datasets/catalog/Oxford_MAP_friction_surface_2015_v1_0) to develop a travel surface for the entire country. Using code in this repository, we measure travel time across the country to nearest hospital, and critical-care facility.

# Final Data
The compiled datasets for this project have been catalogued in the [World Bank's data catalog](https://datacatalog.worldbank.org/)

## Facilities column definitions
* CCF_ACC - Travel time in seconds to nearest critical care facility 
* MYWARD - Foreign key for wards shapefile, matches to ID_4
* BED_ACC - Travel time in seconds to nearest facility with a bed 
* HOS_ACC - Travel time in seconds to nearest hospital 
* gsm2g - Indicates 2g coverage (1, 2 mean it has coverage, 3 means it does not)
* gsm3g - Indicates 3g coverage (1, 2 mean it has coverage, 3 means it does not)
* gsm4g - Indicates 4g coverage (1, 2 mean it has coverage, 3 means it does not)
* sPop - Population of settlement hospital is located in (from electrification study)
* sEPop - Electrified population in that settlement (uncalibrated)
* sElec - Is settlement electrified, calibrated against national electrification numbers (1 is yes, 0 is no)

### Wards
* Pop - Population as extracted from World Pop 2020
* URB_POP - urban populaiton in ward. Urban areas are defined according the the population density metric created by the European Commission and endorsed by the UN and the WB. (LINK)
* VUL_POP - total vulnerable population in ward (created through combination of CoVID hospitalization rates and demographic breakdowns from WorldPop)
* bed_1800 - Population in ward that is with 1800 seconds travel time to a facility with a bed
* bed_3600 - Population in ward that is with 3600 seconds travel time to a facility with a bed
* bed_7200 - Population in ward that is with 7200 seconds travel time to a facility with a bed
* bed_14400 - Population in ward that is with 14400 seconds travel time to a facility with a bed
* hospital_1 - Population in ward that is with 1800 seconds travel time to a facility that is a hospital
* hospital_3 - Population in ward that is with 3600 seconds travel time to a facility that is a hospital
* hospital_7 - Population in ward that is with 7200 seconds travel time to a facility that is a hospital
* hospital_2 - Population in ward that is with 14400 seconds travel time to a facility that is a hospital
* cc_1800 - Population in ward that is with 1800 seconds travel time to a facility that is equipped for critical care
* cc_3600 - Population in ward that is with 3600 seconds travel time to a facility that is equipped for critical carel
* cc_7200 - Population in ward that is with 7200 seconds travel time to a facility that is equipped for critical care
* cc_14400 - Population in ward that is with 14400 seconds travel time to a facility that is equipped for critical care
* all_1800 - Population in ward that is with 1800 seconds travel time to any health facility 
* all_3600 - Population in ward that is with 3600 seconds travel time to any health facility 
* all_7200 - Population in ward that is with 7200 seconds travel time to any health facility 
* all_14400 - Population in ward that is with 14400 seconds travel time to any health facility 
* VUL_IDX - Is ward included in the top 20% of wards with total vulnerable population
* URB_IDX - Is the population more than 70% urban
* ACC_IDX - Does > 50% of the population not have access to any health facility within 1 hour
* sPop - Population of electrification settlements that intersect the ward
* ePop - Electrified population of those settlements, uncalibrated with the national numbers
* ePop2 - Electrified population of those settlements, calibrated with the national numbers