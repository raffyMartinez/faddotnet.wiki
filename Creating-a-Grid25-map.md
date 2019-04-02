A [Grid25 map](https://github.com/raffyMartinez/faddotnet/wiki/Grid25-fishing-ground-maps) consists of four shapefiles

|Map feature|Description|Shapefile type|Example file name|
|---|---|---|---|
|Boundary/MBR|The thick line defining the edge/boundary of the map|polygon|Balud_gridboundary.shp|
|Grid|Vertical and horizontal lines that make up the grid|polyline|Balud_gridlines.shp|
|Labels|All the labels of the map including the map title|point|Balud_gridlabels.shp|
|Major grid|The major grid that is inside the map|polygon|Balud_majorgrid.shp|

#### Creating a new Grid25 map
A Grid25 map is created inside a map window. Open the map window using the menu item shown below.

![menu to open Grid25 map window](https://user-images.githubusercontent.com/32430299/52847179-757b5700-3146-11e9-9e33-0eee64117abf.jpg)

Use the first choice (zone 50) for making grid maps that fall mainly in Palawan. For making grid maps for most of the Philippines, use the second choice (zone 51).

The map window will open, showing a red-lined grid labelled with numbers. These numbers are called major grid numbers.

![grid25 map window](https://user-images.githubusercontent.com/32430299/52853831-b334ab80-3157-11e9-9c34-f401474b7a63.jpg)

The way it looks now, the map is of little use. We need to add layers to the map to make it usable. The most obvious layer to add is a map of the Philippines. To do add a layer, click on the Add layer button on the toolbar.

![add layer button](https://user-images.githubusercontent.com/32430299/52854082-5d143800-3158-11e9-98ff-29ecb85ed664.jpg)

Locate the layer you want to add that is shown on the dialog. 

![select layer dialog](https://user-images.githubusercontent.com/32430299/52888986-f7a46380-31b8-11e9-98f3-8f40df72d499.jpg)

Our example above assumes that you followed what was suggested when installing the software. As shown, the install folder is in C:\FAD. Open the layer for the Philippines which is the file c:\FAD\Data\Ph\phil_250.shp

Our map window should now look like this.

![map window with philippines](https://user-images.githubusercontent.com/32430299/52854555-b6c93200-3159-11e9-9c0b-5e7b7b360821.jpg)

When we add layers to the map, the last layer added is placed on top of all other layers. Layers below maybe hidden by the newest added layer. 

The next step is change the appearance of our Philippines layer and move it's position so that it becomes the layer at the bottom.

We click on the layers button on the toolbar.

![layers button](https://user-images.githubusercontent.com/32430299/52854685-27704e80-315a-11e9-970b-49221de72400.jpg)

The layers dialog will open.

The dialog lists the layers that are shown on the map. It has the following parts.

|Part|Function|
|---|---|
|Checkbox|Check to show and uncheck to hide layer|
|Active layer|A bold font indicates the active layer. Some layers only affect the active layer|
|Layer preview|Shows a preview of the layer's fill color, line color, line thickness, visibility of fill and line|

Click on a layer to make it the active layer. The layer's name should become bold.

Right-click on the active layer to view a shortcut menu.

![layers shortcut menu](https://user-images.githubusercontent.com/32430299/52891162-2116bc80-31c4-11e9-878b-3879097e1f72.jpg)

|Menu|Function|
|---|---|
|Add layer|Use to add a layer to the map|
|Remove layer|Removes the active layer from the map|
|Properties|Sets the current layer's properties|
|Export|Export the current layer|
|Options|Options you can do for the current layer|
|Move|Moves the current layer to the top, one layer up, one layer down, or to the bottom|

Move the Philippines layer to the bottom using the Move shortcut menu. Your map should look like this already.

![grid map move layer bottom](https://user-images.githubusercontent.com/32430299/52979846-7811d100-3412-11e9-8fa1-eba85d7ab2be.jpg)

Zoom to the area where you want to create the grid map. Use the zoom tool in the toolbar

![zoom plus button](https://user-images.githubusercontent.com/32430299/52979892-b27b6e00-3412-11e9-8da1-aa033e0352f1.jpg)

For example, to create a grid map for the fishing ground in area adjacent to Cadiz, Negors Occidental,  Bantayan Island, and Northern Cebu, we first zoom to that area.

Our map should now look similar to our next example.

![grid map northern cebu negros](https://user-images.githubusercontent.com/32430299/52980076-611fae80-3413-11e9-8024-ff970144bf0c.jpg)

Select the major grids that contain the area that you want to grid out. Follow these steps.
1. Using the layers dialog, make sure that the Grid25 layer is active.\
![grid map grid25 active layer](https://user-images.githubusercontent.com/32430299/52980220-13f00c80-3414-11e9-94b7-3152581a8ee0.jpg)

2. Using the select tool,\
![select feature tool](https://user-images.githubusercontent.com/32430299/52980324-85c85600-3414-11e9-9ab6-71f366241950.jpg)\
make a selection box making sure to include the major grids that contain the area you want to map.\
![grid map select major grid](https://user-images.githubusercontent.com/32430299/52980724-8235ce80-3416-11e9-810e-0e60085312ae.jpg)\
The major grids touched by the yellow selection become selected and become transparent pink in color.\
![grid map major grid selected](https://user-images.githubusercontent.com/32430299/52980817-f7090880-3416-11e9-8334-0cfb25839739.jpg)

3. Click on the gridlines button. Notice the change in the cursor\
![grid map gridline button](https://user-images.githubusercontent.com/32430299/52980894-5c5cf980-3417-11e9-853c-1b11b8717333.jpg)

4. Make a selection (yellow) to finally define the shape of the grid map you want to make. Make sure that your selection touches the major grid (pinkish) that you selected.\
![grid map minorgrid line selection](https://user-images.githubusercontent.com/32430299/52980971-d55c5100-3417-11e9-842e-c43a79e1a02d.jpg)

5. The new grid map will appear inside the area you just defined.\
![grid map new grid](https://user-images.githubusercontent.com/32430299/52981066-5c112e00-3418-11e9-8978-5467f1a41d81.jpg)

6. If you do not like the appearance of your grid map, you can erase what you just did previously by clicking on the this button.\
![grid map clear button](https://user-images.githubusercontent.com/32430299/52982849-6258d780-3423-11e9-90ac-ee34f7419a66.jpg)

7. You can enter the map's title in the field that is shown and then press the encircled button to change the title.\
![grid map map title](https://user-images.githubusercontent.com/32430299/52982970-d5fae480-3423-11e9-93dc-a4c9eadcfaaf.jpg)

8. If you want to tweak the appearance of the map, the following items will help you do it.\
![grid map tweak appearance](https://user-images.githubusercontent.com/32430299/55385372-8c8fd000-555f-11e9-99dc-38abee16924c.jpg)

|Item|Description|Function|
|---|---|---|
|1|Wrap labels||
|2|Bold grid labels|Check to make grid labels bold|
|3|Left labels visible|Check to make minor grid labels on the left side visible|
|4|Top labels visible|Check to make minor grid labels on the top side visible|
|5|Right labels visible|Check to make minor grid labels on the right side visible|
|6|Bottom labels visible|Check to make minor grid labels on the bottom side visible|
|7|Minor grid label distance|Distance of  minor grid labels from the edge of the map (Use multiples of 500s)|
|8|Minor grid label size|Size of minor grid labels|
|9|Minor grid label color|Double click to change color of minor grid labels|
|10|Major grid label|Font size of major grid labels|
|11|Major grid color|Double click to change color of major grid labels|
|12|Border thickness|Line width of the map border|
|13|Border color|Double click to change color of border|
|14|Major grid thickness|Line width of major grid|
|15|Major grid color|Double click to change color of major grid|
|16|Minor grid thickness|Line width of minor grid|
|17|Minor grid color|Double click to change color of minor grid lines|
|18|Apply formatting|Click to apply formatting|
|19|Subgrid map|[Add subgrid lines to the map](https://github.com/raffyMartinez/faddotnet/wiki/Adding-subgrid-lines-to-the-map)|

9. Fit the grid to the window\
If you want to fit the entire grid map to the window, click on the encircled button\
![grid map fit to window](https://user-images.githubusercontent.com/32430299/53279784-571ce900-374e-11e9-93bf-5fec1ea5a545.jpg)

10. Turn off other layers to reducing clutter\
Turn off other layers to reduce clutter in the map.

11. Sometines, the Grid25 features will obscure other important features of your map. Consider this example. This map has a point layer showing the urban area of coastal LGUs. Parts of the labels of the LGUs are hidden behind the gridlines  making the labels hard to read.\
![grid map labels not on top](https://user-images.githubusercontent.com/32430299/53279559-76b31200-374c-11e9-8b46-43eeb753d357.jpg)

To ensure that some layers always stay on top of other layers, use this option accessed using the shortcut menu.\
![grid map keep on top menu](https://user-images.githubusercontent.com/32430299/53279637-0953b100-374d-11e9-8b78-c28a25d19165.jpg)

The layer that contain the LGU labels is now on top and the names of the LGUs now come out easier to read.\
![grid map labels on top](https://user-images.githubusercontent.com/32430299/53279653-428c2100-374d-11e9-96f4-091611d129bd.jpg)




