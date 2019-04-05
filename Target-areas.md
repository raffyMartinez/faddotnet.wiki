Target areas are where a collection of fish landing sites are located. While there is no hard rule what defines a target area, usually it is a contiguous coastline, or a recognized ecosystem which can stretch in size from coves, to bays, to entire islands, or can be as large as biodiversity areas.

### Creating a new target area
To create a new target area, we open a shortcut menu by right clicking on the Database item that is found on the Navigation pane and clicking on New target area.

![new aoi](https://user-images.githubusercontent.com/32430299/49494966-6ea9ab80-f89c-11e8-9b4a-8560afe537a0.jpg)

You will be asked for the details of the new Target Area/AOI.

![create new targer area form](https://user-images.githubusercontent.com/32430299/55520613-b35d1c00-56af-11e9-965b-72db1f7e8a25.jpg)

|Part|Description|
|----|--------|
|1. Target area name|The name of the target area. This is required|
|2. Code|Code for the target area. The code is from one to five characters long and is used for reference numbers. Codes are checked for uniqueness and duplicated codes will not be accepted. This is required|
|3. Grid25 tab|This tab contains the information for the Grid25 fishing ground for the target area. For new fishery stock assessment projects, the use of the Grid25 map is required. You will not be able to enter sampling data if this is not provided.|
|4. Other grid tab|Used to define a fishing grid that other than Grid25. This is the older version of the grid map which is based on one nautical mile sized grids. This is only used for databases encoded using earlier versions of FAD|
|5. MBR tab|Used to define the MBR or minimum bounding rectangle of the study area|
|6. UTM zone selection|There are only 2 choices, Zone 50 and Zone 51. Zone 50 is used if the target area is in Palawan and vicinity. Zone 51 is used for other areas in the Philippines.|
|7. Select sub-grid style|You can choose to have 4 (2x2), 9 (3x3), or no sub-grid.|
|8. Description and extent of Grid25 fishing ground grid maps|This is where we enter the extent of the fishing ground for the target area. We can use one or more maps per target area.<br><br> **NOTE:** If this information is missing, you will not be able to encode sampling data.|
|9. Remove a map|Used to remove a grid map|
|10. Add a map|Used to add a grid map|

The most important task that we have to do is to define the extent of the fishing ground of our target area. In order to do this, we use gridded maps of our fishing ground. We can use one or more maps for our fishing ground. It is encouraged to use more than one map in order to avoid squeezing into one map our gridded fishing ground. If we have a large fishing ground and is fitted into one piece of paper, it will always result in a very small grids that is hard to read and easy to commit mistakes.

### Target area properties

The properties of a selected target area is shown on the right. First, we see the target area's name, code, MBR, and lastly, we see the target area's Grid25 status.

![target area properties](https://user-images.githubusercontent.com/32430299/49696044-0f6ed280-fbdf-11e8-8f96-2722d2dfc07d.jpg)

The grid system status can be one of four values.

|Status|Description|
|---|---|
|Not defined|No grid system is defined for the target area|
|Other grid|An older and incompatible grid system is used by the target area|
|Grid25 (incomplete)|The grid25 system is not complete|
|Grid25|All grid25 elements are present|

FAD3 as a fisheries assessment database can only be fully used if the grid system is Grid25. Other grid system makes FAD3 a read-only database, and mapping functions cannot be used.

### Editing a target area
Select any target area by clicking on a target area name in the navigation pane. Then we can either:

1. Open a shortcut menu by right-clicking on a target area and select Target area properties.\
![edit target area menu](https://user-images.githubusercontent.com/32430299/55524349-a0524800-56bf-11e9-8620-245ee15f6dd8.jpg)
<br>

2. Or we double click on any of the items inside the encircled target area properties.\
![target area properties encircled](https://user-images.githubusercontent.com/32430299/55524469-1eaeea00-56c0-11e9-821b-93683609b447.jpg)
<br>

Using either actions, we will open the target area properties form. We can then proceed to edit 

### Summary statistics
Below the properties are the summary statistics of the target area. Since this is a new target area, statistics such as number of samplings is zero. Years sampling, enumerators, and landing sites are all blank. Fishery inventories likewise is zero.

When the target area is populated with sampling data, its summary statistics will be updated, similar to our next example.

![target area update properties](https://user-images.githubusercontent.com/32430299/49696380-37146980-fbe4-11e8-9e2e-fddec06392e7.jpg)

The above example is taken from an ECOFISH target area. The summary statistics show that 2783 samplings were conducted from 2015 to 2017. There were four enumerators who conducted the fish landing samplings. The target area had six landing sites. Lastly, there is one fishery inventory in the database for the target area.

