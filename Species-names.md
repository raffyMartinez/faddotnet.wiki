The Fisheries Assessment Database has a database of species names that include, aside from fish, other taxonomic categories of marine life that form part of landed catch. To access the species names database, click on the encircled button as shown.

![species toolbar button](https://user-images.githubusercontent.com/32430299/49638175-67bc9d80-fa42-11e8-9afb-09377b4451a2.jpg)

The species names window will appear.

![catch names form](https://user-images.githubusercontent.com/32430299/49638263-a5b9c180-fa42-11e8-932c-a2d79ccea7d6.jpg)

The species database window has these parts numbered from 1 to 3.

|Part|Function|
|----|--------|
|1. Toolbar|the toolbar is used to quickly access some database functions.|
|2. Filter|The filter is used to help searching for names in the list.|
|3. Species names list|Contains a list of species.|

### Toolbar
This is the species name toolbar.

![species name toolbar](https://user-images.githubusercontent.com/32430299/49638702-f7af1700-fa43-11e8-8092-65804556cb1e.jpg)

|Part|Function|
|----|--------|
|1. Add|Adds a new species name to the database|
|2. Remove|Removes a species name from the database|
|3. Edit|Edit a species name|
|4. Export|Export all the species name to a file.|
|5. Import|Imports to the database species names that are listed in a file|
|6. Close|Closes the species name window|

### Filter
The filter has these parts.

![species names filter](https://user-images.githubusercontent.com/32430299/49638391-fb8e6980-fa42-11e8-8c8e-f13c6e593ae5.jpg)

|Part|Function|
|----|--------|
|1. Search textbox|Type in text that forms part of the species name. After clicking on the Apply button (5), the list will narrow down reflecting what was inputted on the textbox.|
|2. Taxonomic categories|Check the categories you want displayed. Afterwards, click on the Apply button.|
|3. Only show species recorded in landings|Check if you want only those species sampled in the landings to be shown on the list.|
|4. Reset|Reset the database filter.|
|5. Apply|Apply choices.|

### Species names list

![species names list panel](https://user-images.githubusercontent.com/32430299/49638847-642a1600-fa44-11e8-85f8-724aa46c2c0a.jpg)

|Part|Description|
|----|--------|
|1 Row|Row number.|
|2 Genus|Generic part of the species name.|
|3 Species|Specific part of the species name.|
|4 Taxa|Taxonomic category of the species.|
|5 In FishBase|If taxon is fish, an "x" means that the species name is found in FishBase.|
|6 Records|Shows the number of sampled landings where the species name was recorded.|
|7 Notes|Notes|

### Right-click menus

A shortcut menu pops-up when the species names list is right-clicked.

![species names right click1](https://user-images.githubusercontent.com/32430299/49680585-e5c78580-fad0-11e8-950e-f5499e3acae5.jpg)

|Menu|Description|
|----|--------|
|View samplings|Opens a window that shows a list of  samplings where the species is part of the catch.|
|Map species occurence|Maps the distribution of the species.|
|Add new catch name|Adds a new species name to the database.|
|Edit catch name|Edits the species name.|
|Local names|Opens a window showing the local names of the selected species name.|
|Browse on WWW|Povides links to various web pages that will show more information on the selected species names.|

Clicking on Browse on WWW menu brings out this sub-menu.

![species names right click2](https://user-images.githubusercontent.com/32430299/49639028-e0bcf480-fa44-11e8-9f83-c7bf546d96a1.jpg)

|Menu|Description|
|----|--------|
|Wikipaedia|This opens a Wikipaedia page of the species.|
|FishBase|For fish species names, this will open the FishBase page of the species.|
|SeaLifeBase|For non-fish species, this opens the relevant SeaLifeBase page.|
|World Register of Marine Species|This opens the species' page to WORMS.|
|Google image search|Will show images related to the selected species name.|
|Google scholar|Will show links to scholarly articles related to the selected species name.|

### View samplings

View samplings will open a new window showing all the samplings where the species is part of the catch.

![list samplings of species](https://user-images.githubusercontent.com/32430299/49680258-85831480-facd-11e8-8463-2d15f5ba2f49.jpg)

### Mapping species occurrence

Whenever the mapping window is opened and the selected species is part of a sampled fish landing, then FAD will be able to show a map showing the fishing grounds where the species was caught.

How do we find out if a species has been sampled in a fish landing?

![number of records in species list](https://user-images.githubusercontent.com/32430299/49677719-3d5af680-fabb-11e8-963f-78f5f523806e.jpg)

The records column tells us how many times the species has been recorded in the fish landings.

You will not be able to map species distribution unless the map window is open. Click on the map button (encircled) on the toolbar to open the map. Adding layers to the map is discussed on the Add layer section of the manual.

![map toolbar button](https://user-images.githubusercontent.com/32430299/49677532-41d2df80-faba-11e8-8de6-65e17e03693f.jpg)

When there is no selected target area, like the example below, the mapping options form defaults to "All target areas".

![species mapping all target areas](https://user-images.githubusercontent.com/32430299/49677552-5f07ae00-faba-11e8-844f-01c9c8bfdc7e.jpg)

When there is a selected target area, FAD gives you the option to map species occurence within the selected target area's fishing grounds, or to all target areas.

![species mapping selected target areas](https://user-images.githubusercontent.com/32430299/49677836-cd00a500-fabb-11e8-8c9b-276a523aa497.jpg)

If you select Aggregate on fishing ground (1), you will be presented with a thematic map that shows dots (or circles) of varying sizes representing frequency of occurrence of the species.

If you select Exclude n=1, then when the species only occurs once in a fishing ground, that occurrence will not be shown on the map. Check a year of sampling (3) to include that year on the map.

Below is an example screenshot of species distribution map aggregated on fishing ground. The bigger dots means that the species is fished more frequently on that location compared to locations with smaller dots.

![species mapping aggregated](https://user-images.githubusercontent.com/32430299/49678668-e35d2f80-fac0-11e8-8499-0ad70120f984.jpg)

You can also have a non-aggregated species distribution map. It will look similar to the map above except that the dots are all the same size.

![species mapping not aggregated](https://user-images.githubusercontent.com/32430299/49678669-e3f5c600-fac0-11e8-8026-5204795a0653.jpg)

A common feature of GIS software is that all things drawn on the map have attributes. Using the select tool, click on any dot that represents the fishing ground of a sampled landing. 

![selected fishing ground](https://user-images.githubusercontent.com/32430299/49678670-e3f5c600-fac0-11e8-9ecd-3277a306bc5c.jpg)

Afterwards, open the attribute window by clicking on the Attribute button on the toolbar. The data of the fish landing where the species was caught is displayed.

![attribute selected species](https://user-images.githubusercontent.com/32430299/49678699-2919f800-fac1-11e8-8a48-564266aebaa5.jpg)

Similarly, clicking on any row in the attribute table will select the corresponding item on the fishing ground map.

### Adding a new species name to the database
![species add new species](https://user-images.githubusercontent.com/32430299/49639324-a3a53200-fa45-11e8-961a-eb0d5a3cee23.jpg)

Right click on the list. Select the Add new catch name.

![species add new species2](https://user-images.githubusercontent.com/32430299/49677465-ebfe3780-fab9-11e8-8471-96f50d715ed6.jpg)

Provide the genus and the species name. Select the taxa. Click on the Ok button to save the new species name.

### Editing a species name

Double click on any species name, or use the Edit catch name menu to edit a species name. Supply the necessary edits then press on the Ok button to save the changes.

### Local names

This is a new menu item of the species list shortcut menu.

![local names of species](https://user-images.githubusercontent.com/32430299/49680517-41ddda00-fad0-11e8-84c4-2f384c07016f.jpg)

When this item is selected, it will open a window that shows the local names of the selected species. The local names are arranged by language or dialect. 

![local names of species1](https://user-images.githubusercontent.com/32430299/49680499-eb709b80-facf-11e8-8ac5-be1867417421.jpg)

Most of the fish local names are from [FishBase](https://www.fishbase.de/Country/CountryComNamesSearchList.php?country=608&lang=greek). For invertebrates, local names came from [SeaLifeBase](https://www.sealifebase.ca/Country/CountryChecklist.php?showAll=yes&what=list&trpp=50&c_code=608&csub_code=&cpresence=present&sortby=alpha2&ext_CL=on&vhabitat=commercial)


