_## **WORK FLOW**_

![Summary](https://github.com/mapseed/espacios-verdes/blob/master/RemoteSensingWorkFlow.png)

_Data Source: https://remotepixel.ca/projects/satellitesearch.html_

## **GETTING DATA**

Check hottest days in New York for and Madrid in 2016.

	New York: 13th August 2016
	Madrid: One of the hottest days was on 9th July 2016

![Madrid 9 July 2016](https://github.com/mapseed/espacios-verdes/blob/master/Average%20Weather%2009072016.PNG)


There wasn’t data available for this day in the source so we decided to get the data for 21st August 2016 instead.

Luckily we had Satellite Imagery data for one of the hottest days and we downloaded the data for 9th July 2017.

## **PROCEDURE**


To generate the data for the Land Surface Temperature (LSD) we need Landsat 8 ([link](https://landsat.usgs.gov/what-are-band-designations-landsat-satellites)) Band 10 and MDL
- Band 10: Thermal Infrared (TIRS) 1
- MTL: Metadata of satellite information

Based on the location of the cities the data was selected and downloaded.

Once downloaded I loaded into QGIS and manipulate the data following this article which shows how the algorithm is calculated in ERDAS Software [here](http://community.hexagongeospatial.com/t5/Spatial-Recipes/Converting-Landsat-8-Thermal-Band-10-to-Temperature-values/ta-p/4230):

1. Clip data
2. TOA Radiance 
3. Kelvin 
4. Celsius 
5. Polygonize 
6. Smooth polygons


All this analysis and Raster manipulation was done using the QGIS Plugin “Semi-Automatic Classification Plugin” and the SAGA geotoolbox.

**Clipping original raster data**
![Clipping](https://github.com/mapseed/espacios-verdes/blob/master/clipping.PNG)

**Analyzing & calculating temperature in Celsius (From NIR to Temperature)**
![celsius](https://github.com/mapseed/espacios-verdes/blob/master/Temperature.PNG)

**Polygonize the raster data**
![polygonize](https://github.com/mapseed/espacios-verdes/blob/master/polygonize.PNG)



## **Styling** 

![First style](https://github.com/mapseed/espacios-verdes/blob/master/capture.PNG)

![Second style](https://github.com/mapseed/espacios-verdes/blob/master/capture2.PNG)

![Third style](https://github.com/mapseed/espacios-verdes/blob/master/Capture3.PNG)

![Last style](https://github.com/mapseed/espacios-verdes/blob/master/lastStyle.PNG)

## How the live version looks like [link](http://williams.mapseed.org/11/40.77534/-73.90297)

![Last style](https://github.com/mapseed/espacios-verdes/blob/master/heat%20wave%20Live.PNG)











