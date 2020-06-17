In support of the World Bank's ongoing support to the CoVID response in Africa, the INFRA-SAP team has partnered with the Chief Economist of HD to analyze the preparedness of the health system to respond to CoVID, focusing on ideas around infrastructure: access to facilities, demographics, electrification, and connectivity.

# Data Sources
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

## Facilities
* electrification - column startElec (settlement was classified as electrified in 2018)
* gsm#g - is facility covered by GSM coverage. 1 and 2 mean yes they are covered, 3 means they are not.
* CCF_ACC - access to critical care facilities using the OpenStreetMap road network. Time is measured in minutes
* HOS_ACC - access to hospitals using the OpenStreetMap road network. Time is measured in minutes
* MYWARD - ID matching the primary key 'ID_4' in the wards dataset (described below). This may not match the column Ward in the facilities dataset, as that comes directly from the facility census.

### Wards
* CC_1hr - ward population within a 1 hour drive of a critical care facility
* CC_4hr - ward population within a 4 hour drive of a critical care facility
* ALL_1hr - ward population within a 1 hour drive of any health care facility
* ALL_4hr - ward population within a 4 hour drive of any health care facility
* ppp_prj_20 - total ward population (from worldpop 2020)
* VUL_POP - total vulnerable population in ward (created through combination of CoVID hospitalization rates and demographic breakdowns from WorldPop)
* URB_POP - urban populaiton in ward. Urban areas are defined according the the population density metric created by the European Commission and endorsed by the UN and the WB. (LINK)
* sPop - Population of settlements (from electrification data), this suffers from MAUP
* ePop - Electrified population in settlements, NOT CALIBRATED with overall electrification rate
* ePop2 - Electrified population in settlements calibrated with official electrification numbers
