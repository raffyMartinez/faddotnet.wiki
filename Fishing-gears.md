FAD includes a database of fishing gears that are commonly used in the Philippines. The fishing gears database is accessed by clicking the encircled toolbar button shown below.

![gear database button](https://user-images.githubusercontent.com/32430299/49624741-a84df400-fa0d-11e8-892c-3831a1c87831.jpg)

The fishing gear database window looks like our example below.

![gear usage form](https://user-images.githubusercontent.com/32430299/49626244-ec43f780-fa13-11e8-9d24-03f6580dde26.jpg)

These are the parts of the gear database window:

|Part|Description|
|------|-----------|
|1|Toolbar|
|2|Dropdown list of gear classes|
|3|List of gear variations|
|4|List of gear codes|
|5|List of target areas where the gear is used|
|6|List of local names of the gear in a target area|

### Toolbar

![gear database toolbar](https://user-images.githubusercontent.com/32430299/49626432-cec35d80-fa14-11e8-9483-a1c6b0b391f3.jpg)

|Button|Function|
|------|--------|
|1 Add|Adds an item to a list. Click on any panel (3 to 6) to add an item.|
|2 Remove|Removes an item from a list.|
|3 Edit|Edit an item.|
|4 Export|Export fishing gear data to a file. Currently works on XML format.|
|5 Import|Import fishing gear data from a file.|
|6 Close|Closes the form.|

### Gear class dropdown

The gear class dropdown shows available gear classes in the database. When the selection is changed, the contents in panels 3 to 6 will also change.

![gear class dropdown](https://user-images.githubusercontent.com/32430299/49626487-0e8a4500-fa15-11e8-9944-e19af230bca7.jpg)

Currently, the database categorizes all fishing gears into the following gear classes:

|Gear class|Description|
|----------|-----------|
|Gillnets|The net catches fish by entangling their gills and fins|
|Impounding nets|The net catches fish by surrounding them and preventing them from escaping|
|Jigs|Uses a hook usually with colorful bait and catches fish or squids by hooking to the body instead of the mouth|
|Lines|Uses hooks to catch fish when the fish swallows the baited hook|
|Others|Other types of gear|
|Seines and dragnets|A net that catches fish by driving/scaring them towards a pouch/cod end thus preventing them from escaping|
|Traps |Various kinds of gears that allows fish to enter freely but prevents them from escaping|

All four lists (items 3 to 6) are interconnected. For example, if you click on a gear variation, the contents of the other 3 lists changes depending on the selected gear variation.

### Gear variations 
This panel contains a list of gear variations that belong to a gear class. The second column, Specs, will have an "x" if the gear's specifications is already in the database.

![gear variation panel](https://user-images.githubusercontent.com/32430299/49626602-9ec88a00-fa15-11e8-868e-a0bdf41e93ba.jpg)

The shortcut menu of the panel can be accessed by a right-click of the mouse.

![gear variation panel menu](https://user-images.githubusercontent.com/32430299/49626670-f1a24180-fa15-11e8-8081-0c543350d493.jpg)

|Menu|Description|
|----|-----------|
|[Samplings using this gear](https://github.com/raffyMartinez/faddotnet/wiki/Samplings-using-this-gear)|Opens a window that lists the samplings that used the gear.|
|[Add a gear variation](https://github.com/raffyMartinez/faddotnet/wiki/Add-a-gear-variation)|Adds a gear variation to the database.|
|[Edit gear variation](https://github.com/raffyMartinez/faddotnet/wiki/Edit-gear-variation)|Edit the spelling of a gear variation.|
|Delete gear variation|Deletes a gear variation and this will only work if the gear is not use in other tables in the database.|
|[Gear specs](https://github.com/raffyMartinez/faddotnet/wiki/Gear-specs)|Opens a window for defining the specifications of a gear.|
|[Map fishing ground](https://github.com/raffyMartinez/faddotnet/wiki/Map-fishing-ground)|When a map window is open, allows the mapping of the fishing ground/area of operation of a gear.|

### Gear codes
This contains a list of gear codes which is just another level of categorization that is used to differentiate one gear variation from another. 

This list will look similar to our example below. It also has its own shortcut menu

![gear codes list and menu](https://user-images.githubusercontent.com/32430299/49626948-219e1480-fa17-11e8-80d7-7ac6820dde5a.jpg)

|Menu|Description|
|----|-----------|
|[Add a gear code](https://github.com/raffyMartinez/faddotnet/wiki/Add-a-gear-code)|Opens a window allowing you to add a new gear code.|
|Delete gear code|Deletes gear variation from the database.|

### Target areas used (Where used)
This panel contains the target areas where a gear variation/sun variation is being used.

The list of target areas where the gear is used will be the same as our next example. It also has its own menu.

![gear target area used and menu](https://user-images.githubusercontent.com/32430299/49627020-73df3580-fa17-11e8-8e8c-bf400b286f30.jpg)

|Menu|Description|
|----|-----------|
|[Add target where used](https://github.com/raffyMartinez/faddotnet/wiki/Add-target-area-where-used)|Adds a target area where the currently selected gear variation is used.|
|Delete target area|Deletes the selected ited as a target area where the gear variation is used.|
|[Map fishing ground](https://github.com/raffyMartinez/faddotnet/wiki/Map-fishing-ground)|Maps fishing ground/area of operation of the gear variation.|

### Gear local names
This contains a list of local names of a gear that is being used in a target area.

Our next example shows how the list of gear local names looks like. The menu is also shown.

![gear local name and menu](https://user-images.githubusercontent.com/32430299/49627084-c7518380-fa17-11e8-8c18-275f72190e4b.jpg)

|Menu|Description|
|----|-----------|
|[Add a gear local name](https://github.com/raffyMartinez/faddotnet/wiki/Add-a-gear-local-name)|Adds a gear local name used in the target area|
|Delete gear local name|Deletes a gear local name used in the target area|

## Exporting and importing fishing gear data

Being able to export and import fishing gear data is very useful in maintaining multiple copies of FAD. One copy of the database can serve as source of all fishing gear variations and codes. The data from this master database can be exported into an XML file. The XML file, in turn, is used to import the data into copies of FAD installed in other computers. This will greatly help in ensuring that spellings and database identifiers are consistent. Importing is also a very fast and safe way of putting data into the database compared to inputting the data manually.

As mentioned earlier, export and import functions are accessed using the toolbar.

![gear database toolbar](https://user-images.githubusercontent.com/32430299/49626432-cec35d80-fa14-11e8-9483-a1c6b0b391f3.jpg)

Buttons 4 and 5 are used for exporting and importing data.

### Exporting data

When the export button is clicked, you will be asked to select what fishing gear data you want exported.

![select data export fishing gear](https://user-images.githubusercontent.com/32430299/49627585-9fafea80-fa1a-11e8-8fe0-6c6e5e3ecd4f.jpg)

Here are the choices, explained.

|Choice|Description|
|----|-----------|
|Export gear variations|Exports all gear variations into a file|
|Export gear local names|Exports all gear local names into a file|
|Export gear classes|Exports all gear classes into a file|
|Export gear codes|Exports all gear codes into a file|

Click on a choice and press the OK button to start exporting the data. A dialog will open up asking you where to save the exported data. It also asks you what file type to use.

![export dialog box](https://user-images.githubusercontent.com/32430299/49627763-8eb3a900-fa1b-11e8-9d12-2d35616ed601.jpg)

The best file type is XML. Currently, it is also the only type that will work in exporting fishing gear data.

You will get confirmation after successfully exporting the data.

![export dialog success](https://user-images.githubusercontent.com/32430299/49627829-01bd1f80-fa1c-11e8-9fb1-75a207297ddb.jpg)

### Importing data
Click on Import button (5) to start importing data into FAD.

You will be asked what fishing gear data to import.

![import dialog](https://user-images.githubusercontent.com/32430299/49628074-151cba80-fa1d-11e8-9bee-91214c03f45d.jpg)

Afterwards, you will be asked to locate the file to import. As suggested, the best file type to use is XML.

![import file dialog box](https://user-images.githubusercontent.com/32430299/49628161-7fcdf600-fa1d-11e8-8559-771f71aa50f2.jpg)

After providing the file, the database will process the contents of the imported data. The result of importing data will vary. If the data already exists in FAD, then it will not be imported. FAD will only import data if it does not exist in FAD's database.

That is why you will sometimes get this result.

![no data imported result](https://user-images.githubusercontent.com/32430299/49628254-1995a300-fa1e-11e8-860d-0f2b496da120.jpg)

This means that your copy of FAD already contains all the data that you imported.

In the next example, only one data item was successfully imported. The most obvious reason is that the rest of the data already exists in FAD and only this item is new.

![import dialog success](https://user-images.githubusercontent.com/32430299/49630109-af81fb80-fa27-11e8-955f-dfff966dc281.jpg)
