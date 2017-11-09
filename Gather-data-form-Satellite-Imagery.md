_Data Source: https://remotepixel.ca/projects/satellitesearch.html_

Check hottest days in New York for and Madrid in 2016.

	- New York: _13th August 2016_
	- Madrid: One of the hottest days was on _9th July 2016_

![Madrid 9 July 2016](https://github.com/mapseed/espacios-verdes/blob/master/Average%20Weather%2009072016.PNG)


There wasn’t data available for this day in the source so we decided to get the data for 21st August 2016 instead.

Luckily we had Satellite Imagery data for one of the hottest days and we downloaded the data for 9th July 2017.

The data to generate the Land Surface Temperature (LSD) that we need is the Landsat 8 ([link](https://landsat.usgs.gov/what-are-band-designations-landsat-satellites)) Band 10 and MDL
- Band 10: Thermal Infrared (TIRS) 1
- MTL: Metadata of satellite information

Based on the location of the cities the data was selected and downloaded.

Once downloaded I loaded into QGIS and manipulate the data following this article which shows how the algorithm is calculated in ERDAS Software [here](http://community.hexagongeospatial.com/t5/Spatial-Recipes/Converting-Landsat-8-Thermal-Band-10-to-Temperature-values/ta-p/4230):

**Clip data → TOA Radiance → Kelvin → Celsius → Polygonize → Smooth polygons**


All this analysis and Raster manipulation was done using the QGIS Plugin “Semi-Automatic Classification Plugin” and the SAGA geotoolbox.




## Decidng style 

![First style](https://github.com/mapseed/espacios-verdes/blob/master/capture.PNG)

![Second style](https://github.com/mapseed/espacios-verdes/blob/master/capture2.PNG)

![Third style](https://github.com/mapseed/espacios-verdes/blob/master/Capture3.PNG)












