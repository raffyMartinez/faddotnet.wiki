FAD3 works with an open source mapping component named MapWindows. When this component is not installed, FAD3 will still function but you won't be able to view or create maps.

There are two ways of working with maps in FADs. The default mode is to click on the map button in the toolbar.

![toolbar map button](https://user-images.githubusercontent.com/32430299/52891422-ea41a600-31c5-11e9-8ea6-d539889f12c5.jpg)

The other mode is used when you want to create Grid25 maps of fishing grounds. You can access this mode using the menu bar.

![grid25 menu](https://user-images.githubusercontent.com/32430299/52847179-757b5700-3146-11e9-9e33-0eee64117abf.jpg)

### Working with maps using the default mode

#### Opening a map window
Click on the map button found in the toolbar. An empty map window will show up.

![mapping empty map](https://user-images.githubusercontent.com/32430299/52893187-b621b180-31d4-11e9-8ea7-36c24acb7adc.jpg)

The window has the following parts

|Part|Function|
|---|---|
|Toolbar|The buttons in the toolbar are used to access commonly used functions|
|Cursor location|The location or coordinates of the mouse in the map|
|Scale bar|Current scale of the map|
|Map|Display area of the map|

### The toolbar
This is the mapping toolbar and their functions

![mapping toolbar](https://user-images.githubusercontent.com/32430299/52893382-8ecbe400-31d6-11e9-913f-2bbf868d2933.jpg)

|Part|Name|Function
|---|---|---|
|1|Save|Saves the map|
|2|Layers|Opens the layers dialog|
|3|Add layer|Add a layer to the map|
|4|Attributes|Opens the attributes form|
|5|Zoom in|Zooms in to the map|
|6|Zoom out|Zooms out of the map|
|7|Zoom all|Zoom out to show all layers|
|8|Fit map window|Positions the map window to fit the detail half of the screen|
|9|Previous view|Sets the appearance of the map to the last one viewed|
|10|Pan|Pans or moves the map|
|11|Select|Allows selecting a feature in the active layer|
|12|Measure|Shows a ruler cursor for measuring distances in the map|
|13|Clear selection|Clears selection from the current layer|
|14|Clear all selections|Clears all selections from all layers|
|15|Show graticule|Adds a graticule to the map|
|16|Save map to graphic file|Saves the current map window to a TIFF file|
|17|Close|Closes the map|

#### Type of GIS layers you can open in FAD3
FAD3 is able to show and work with 2 types of layers.
* Shapefiles - is a popular format for representing geospatial features using vector files. Because shapefiles are vectors, maps will be composed of lines, polygons and points and is not affected by how much you zoom in or zoom out of the map.
Geospatial features are the things that you show on the map. A barangay represented as a point is a feature. A road shown as a line is another feature. An island drawn as a polygon is another example of a feature. Shapefiles allow each feature to be described using attributes.
* Bitmaps/rasters - geospatial data can be represented as rasters or a grid of pixels. Each pixel represents a value of anything that can be measured/observed on the earth's surface. Satellite imagery of Google Earth images are a common example of raster GIS data. Zooming closer to the raster will soon reveal the individual pixels that comprise the data. Raster data are very similar to pictures that you take with digital cameras. In GIS raster data, the location of all the pixels in relation to the earth's surface are known that is why they can be displayed on the map.

#### Adding a layer to a  map
Click on the Add layer button that is found on the mapping toolbar.

You will be asked to locate the file that you want to add. 

![mapping add layer dialog](https://user-images.githubusercontent.com/32430299/52906471-94353700-3287-11e9-89f7-833669f7de24.jpg)

#### Work with the layers that are on the map
Click on the Layers button on the toolbar.

The layers form will open allowing you to work with the layers on the map. Using the layers form you will be able to do the following

|Action|Description|
|---|---|
|Show or hide a layer on the map|Check or uncheck the layer to make visible or hidden|
|Arrange the layers|Use the shortcut menu to move a layer to the top, one layer up or down, or move a layer to the bottom|
|Remove a layer|Use the shortcut menu to remove a layer from the map|
|Change appearance of a layer|Double click on a layer|
