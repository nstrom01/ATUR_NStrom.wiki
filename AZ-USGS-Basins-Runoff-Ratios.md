AZ USGS Basins Runoff Ratio Datasets

## Overview
data includes daily runoff volumes, delineated basin shapefiles, and daily precipitation volumes for USGS basins.
### Data Set types 
* Basin Shapefiles: *Basin_ShpFiles_USGS*
* Daily Streamflow Volumes: *Daily_QVols_USGS*
* Daily Precipitation Volume: *AORC_PrecipVol_USGS_2014_23_UTC-7*



## Data Source
* *SourceData_AORC_UATUR_NStrom*
   * AORC_data_downloader_fromCyverse.py: script used to download AORC data in netCDF format from the ATUR Hydroclimate Cyverse page
   * gage# + _USGS_Q: time series of volumetric discharge from each stream gage, downloaded from https://waterdata.usgs.gov/az/nwis/current/?type=flow

## Data Processing
* Basin Delineation Shapefiles
   * The USGS tool *StreamStats*: https://streamstats.usgs.gov/ss/ was used to delineate each basin. The location of each basin gage was selected, and the tool computed the delineated area. 
* Daily Streamflow Volume
   * The time series data of streamflow for a given USGS basin was used for this calculation. The time step between each measurement was computed, and multiplied by the recorded streamflow rate. The product of this calculation was grouped by day, and the sum was calculated across each day. Daily peak flows were additionally. computed
* Daily Precipitation Volume
   * Hourly AORC precipitation data 'RAINRATE' contained in a basin's coordinate area was extracted. The mean of the rain rate across the basin area was calculated across each hour. The hourly means were grouped and summed for each day to obtain precipitation. 

## Outputs 
* QVol
   * Gage: USGS number of gage
   * Watershed: location name
   * Volume: calculated daily volume 
   * peak Q: 

## Briefly desribe what dataset could be used for and why

