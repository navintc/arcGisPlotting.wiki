# Welcome to the arcGisPlotting wiki!
This project utilizes arcGIS, Python UDP and the data gathered from them will be rendered in Unity in realtime.

## Unity Engine End
Unity 2021.3 HDRP is used to implement this end with the help of ArcGis.
![image](https://user-images.githubusercontent.com/29550937/235568720-c27f51d5-0039-4583-80e0-98c3bfdd602d.png)


### City Maps
In this demo, there are 3 cities included, namely, New york, San fransisco and Montreal, in 3 different scenes. In each scene there is "ArcGISMap" object. This controls the generation of the maps and the buildings of each city. It has a child camera object and it is responsible of rendering the required parts of the map. It also converts unity coordinates into high precision arcGis coordinates making it easier to move along with lats and lons.

**How to add a new city (v1 - May 1)**
* Duplicate an existing map
* Change the origin position (lats&longs),  and geographic center (lats&longs) to generate the map in unity.

![image](https://user-images.githubusercontent.com/29550937/235568281-2e9f0f64-c656-42fe-afe4-b2def4ec5b34.png)
![image](https://user-images.githubusercontent.com/29550937/235568320-1178a0bd-cd88-44e9-914a-5a1fa21ea524.png)

* Then change the child camera object's arcGis Location components position values (lats&longs) to the same of geographic location

![image](https://user-images.githubusercontent.com/29550937/235568241-a2b2383c-64e6-4790-8fdf-b2c12cb67062.png)


## Python UDP End

![image](https://user-images.githubusercontent.com/29550937/236651676-9df22214-4832-41e0-b245-b9b00b9139be.png)
/
Nothing much about this program. You can run the script with command line python, python idle or docker.