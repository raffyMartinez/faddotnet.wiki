The fisher, fishing vessel and fishing gear inventory database is part of the Fisheries Assessment Database (FAD) an and is used to get a reliable estimate of the size of the harvesting/extracting potential of the fishing communities in the target area . To be able to encode our inventory data we must have the database with the following requirements.

**Please be reminded that barangay and sitio names in this manual are all fictional**

|Requirement|Reading material|
|---|---|
|1. A computer with the fisheries assessment database already installed|[Installing FAD](https://github.com/raffyMartinez/faddotnet/wiki/Installing-FAD)<br> [Installing mapping component (optional)](https://github.com/raffyMartinez/faddotnet/wiki/Installing-the-mapping-component)<br> [The installation folder](https://github.com/raffyMartinez/faddotnet/wiki/Opening-FAD-for-the-first-time)<br> [Opening FAD for the first time](https://github.com/raffyMartinez/faddotnet/wiki/Opening-FAD-for-the-first-time)|
|2. A target area already defined in the database|[Target areas](https://github.com/raffyMartinez/faddotnet/wiki/Target-areas)<br>[Grid25 fishing ground maps](https://github.com/raffyMartinez/faddotnet/wiki/Grid25-fishing-ground-maps)|
|3.A target area with at least one enumerator |[Enumerators](https://github.com/raffyMartinez/faddotnet/wiki/Enumerators)|

 If we already accomplished the three prerequisites, then we can proceed with using the fishers, vessels and fishing gear inventory database.

When we conduct a fisheries inventory for fishers, vessels, and gears, we are actually doing a project. It is a project because determining how many fishers, boats, and gears are found in a location is definitely time bound. This activity has a definite beginning and end. When we do another inventory in the future, that will be another project.

Another reason why this is considered a project is that fisheries inventory is an activity with a defined location. We do not do it just anywhere. We know where the boundaries are and all activities take place within the boundary.

So the first step is to define where the inventory is taking place. In our software, we create an inventory database inside a target area. Since a target area’s boundary is already defined, the inventory database will just assume the boundary of the target area where it is contained.  

## Creating an inventory database
To create an inventory database for a target area, we use the right click menu on any target area. In our example below, we right-clicked on Surigao del Norte target area. Then we selected from the menu, Inventory of fishers, gears, and vessels.

![access menu inventory](https://user-images.githubusercontent.com/32430299/49488179-870bcd00-f880-11e8-955f-3945f1a1c36b.jpg)

The window for encoding inventory data will show up.

![new inventory](https://user-images.githubusercontent.com/32430299/49488236-ba4e5c00-f880-11e8-9cd8-186942514065.jpg)

What does the form say? All it says is that for now, there are 0 inventories in our database.

## Creating an inventory project
Using the right click menu, we click on the Fishery inventory item (1) and from the menu, select Add fishery inventory project (2).

![new inventory project](https://user-images.githubusercontent.com/32430299/49488299-fa154380-f880-11e8-930a-ca69a3ae9824.jpg)

As mentioned earlier, a project has a well defined starting date. We provide it here.

![new inventory details](https://user-images.githubusercontent.com/32430299/49488337-3183f000-f881-11e8-8b9b-0e7e891d9eaf.jpg)

We give our inventory project a name (1) and starting date (2). We should give a concise but descriptive name for our project so that we can distinguish one project from another.

When that is saved, we get a feedback similar to our example below.

![new inventory details saved](https://user-images.githubusercontent.com/32430299/49488385-66904280-f881-11e8-9101-99568f8e697a.jpg)

We see our newly entered project (1) and the details of the current project (2) and a summary of the data (3). The summary shows all zeros because we haven’t encoded anything yet.

The next steps will now cover encoding inventory data. As designed, the government unit where we do the actual counting in our inventories is the _sitio_. If a _barangay_ is small and _sitios_ are not considered, then the unit is the _barangay_. A _sitio_ or _barangay_ will have fishers and vessels. It will also have many fishing gears. We encode fishers and vessels in one step and encode fishing gears in a separate step.

## Encoding fisher and vessel inventory data
Using the right-click menu on our inventory project (1), we select  Add fisher and boat inventory(2)

![menu encode fisher and boat data](https://user-images.githubusercontent.com/32430299/49488539-02ba4980-f882-11e8-81f2-639d88f5ab6c.jpg)

The form for encoding fisher and vessel data at the sitio or barangay appears. It will ask from you the following information.

![barangay fisher vessel inventory form](https://user-images.githubusercontent.com/32430299/49578441-b9065780-f984-11e8-892a-09add599ce6a.jpg)

1. Province - required
2. Municipality -required
3. Barangay -required
4. Sitio – optional and maybe left blank. Do not put “none” or “not applicable” otherwise you will be entering a sitio with a name of none.
5. Number of fishers – required
6. Number of commercial fishing vessels – required
7. Number of municipal motorized vessels – required
8. Number of municipal non-motorized vessels-required
9. Date of survey – required
10. Name of enumerator – required

If there are no values for a type of vessel, put in zero not a blank. But you cannot put zero for fishers.

### Adding a new enumerator’s name
When you type an enumerator’s name and it is not found in the dropdown list of enumerators, the database will inform you of that using this message

![new enumerator name not found](https://user-images.githubusercontent.com/32430299/49486898-2d54d400-f87b-11e8-9fc4-3df750f073a6.jpg)

Click on the Yes button if you want to add the new name to the database

You will then be asked to provide more details regarding the new enumerator

![enumerator detail 1](https://user-images.githubusercontent.com/32430299/49486913-465d8500-f87b-11e8-827f-0f06b1be0466.jpg)

After completing all the fields, press on the OK button to save the new enumerator.

### Names of respondents

The other tab on this form is where you enter the name of the respondents who provided the data used in the inventory.

![barangay fisher vessel inventory form respondents](https://user-images.githubusercontent.com/32430299/49578687-48136f80-f985-11e8-8896-89495e0cec66.jpg)

Add the names of the respondents, one line per name.

To save the data, click on the Ok button.

## Feedback after saving the new fisher and vessel inventory

When the data is saved, the database will give us a feedback similar to our next example. To the left, we see the hierarchy of the data starting from our inventory project (1) then to the province (2), LGU (3), barrio (4) and finally the sitio (5). 

At the right side, we see a summary of the data that we just encoded. In (6), we see the numbers for fishers and fishing vessels. In (7), we see the name of the enumerator and the date of inventory. In (8), we see a list of names of respondents who provided the data used in the inventory.

![fisher vessel feedback](https://user-images.githubusercontent.com/32430299/49579564-90339180-f987-11e8-85f6-fd476f5d86f2.jpg)

We actually have symbols for the hierarchy, as well as the things that we have inventoried.

![symbology inventory](https://user-images.githubusercontent.com/32430299/49488977-fcc56800-f883-11e8-9128-219b991e1a4f.jpg)

Do you still remember that the sitio is optional? When we leave out the sitio name, the database reminds us of that fact by putting in “Entire barangay” for the sitio as how our next example shows.

![barangay-sitio](https://user-images.githubusercontent.com/32430299/49489031-3bf3b900-f884-11e8-8cf9-a848f98d43f3.jpg)

In this example, we have Barangay Malago in Surigao City (green). It has two sitios, Sitio Sampaguita and Sitio Sombero.

In Barangay Tres Reyes (red) we did not put in a sitio name and the database will indicate that fact by putting a label of “Entire barangay” for the sitio.

## Encoding fishing gear inventory data
The next step is to encode inventory for fishing gears found in a sitio or barangay.

![menu encode fishing gear inventory](https://user-images.githubusercontent.com/32430299/49489077-6b0a2a80-f884-11e8-89ef-3799547962e0.jpg)

We start by right-clicking on a sitio and from the menu select Add fishing gear inventory. We can also click on this button in the toolbar.

![add gear inventory toolbar](https://user-images.githubusercontent.com/32430299/49489179-c805e080-f884-11e8-86d7-9ab1f9d7c0d8.jpg)

The database form for encoding gear inventory data will now appear.

![fishing gear inventory form 1](https://user-images.githubusercontent.com/32430299/49489209-e7047280-f884-11e8-8483-f832af91d1d6.jpg)

As seen in our example, the window has some tabbed pages.
* Local name of gear
* Usage count
* Seasonality
* CPUE
* Catch composition
* Accessories
* Expenses
* Notes

The tabs keep the data organized and easy to understand.

The kind of fishing gear that we encode are determined by two drop-down lists:
1. Gear class
2. Variation

Decide what gear to encode. First we select the gear class listed in (1). Then we select the specific variation in (2).

### Adding a new gear variation
What will we do if the variation is not listed in dropdown list (2)? For example, fish cage is not found in this list and yet it is relatively commonplace in the Philippines. We will not argue here if fish cage is a fishing gear or not. However we still need to record this type of fishing in our inventory. 

![gear variation not in list](https://user-images.githubusercontent.com/32430299/49489447-ee784b80-f885-11e8-9d97-e5763ae7cf25.jpg)

We just type the variation. Then the database will inform us that the variation we just entered is not in the list. We confirm by clicking on the Yes button.

![gear variation not in list 2](https://user-images.githubusercontent.com/32430299/49489455-0223b200-f886-11e8-84f9-d095f5226ab2.jpg)

### Local names of gear
The first tab in our inventory form is local names of fishing gear.

![fishing gear inventory form 1](https://user-images.githubusercontent.com/32430299/49489498-3dbe7c00-f886-11e8-9f0b-e8da0be36a35.jpg)

In this page, fill up the gear class (1) and gear variation (2). Select a local name in the drop-down list (3) and add it to the local names list (4) by clicking on the Add button (5). 

To remove a name in the list, click on the Remove button (6).

All fields are required.

#### Adding a new gear local name
When a local name is not listed in dropdown (3), we just type it and the database will ask us if we want to add a new local name.

![gear local name not found](https://user-images.githubusercontent.com/32430299/49489597-ca693a00-f886-11e8-9884-cf56310dad26.jpg)

When we select Yes, another confirmation step asks us for our response.

![gear local name not found 1](https://user-images.githubusercontent.com/32430299/49489638-000e2300-f887-11e8-91d5-08dee9518679.jpg)

After clicking on the OK button, the new local name is saved to the database and our feedback is the new name added to the list of local names for the gear.

![gear local name not found 2](https://user-images.githubusercontent.com/32430299/49489654-14eab680-f887-11e8-9559-30f29dd89a7d.jpg)

#### Gear local names signify innovation of fishing gear
The rapid innovation of municipal fishing gears is a response to the need to be more efficient in catching fish. For a gear variation such as the drift gill net, there exists multiple sub-variations. To the local fishers, these sub-variations are distinct gears, and they have their own local names in a manner similar to how a carpenter recognizes numerous kinds of saws and each type of saw has its own name.

FAD recognizes the specialization or innovation of gears. It allows the same gear variation to be encoded more than once into the database provided that the combination of gear variation and local names is different from what has been encoded previously. The software will not accept duplicate gear variation and gear local name combination. When such happens, you will get this message:

![duplicate variation and local name error](https://user-images.githubusercontent.com/32430299/50209463-c5d87180-03ae-11e9-9510-5bf883a6b63b.jpg)

### Usage count
![fishing gear inventory form 2](https://user-images.githubusercontent.com/32430299/49489705-48c5dc00-f887-11e8-9d8e-a6163d5c63e3.jpg)

Fill up the number of gears used in commercial vessels (7), in municipal motorized craft (8), non-motorized (9), and those gears that are not assigned to any vessel (10). 

Enter zero if no gears are assigned to any vessel instead of leaving the field blank

All fields must be answered.

### Season
![fishing gear inventory form 3](https://user-images.githubusercontent.com/32430299/49489790-8e82a480-f887-11e8-9ed0-bc6b529f497f.jpg)

Enter the months when the gear is operated (11). Enter peak-season months in the list at the right (12). If the gear is used all-year round, check (13) to select all months. Enter number of days the gear is used in a month in (14).

You cannot check on a peak season month unless it has been checked first in months operated.

All fields must be answered.

### CPUE
![cpue inventory](https://user-images.githubusercontent.com/32430299/50061092-3dec3f00-01d7-11e9-9406-98db292667ac.jpg)

Provide the unit used in CPUE (15). 

For units that is not kilo, you can add the equivalent value in kilos of the unit (16).

For CPUE range, enter the maximum at (19) and the minimum at (20). For CPUE modes, enter the upper mode at (a) and the lower mode at (b). 

If CPUE range is not available, leave the box (17) unchecked so that you will be able to enter average CPUE (g).

![avg cpue and mode](https://user-images.githubusercontent.com/32430299/50061189-501aad00-01d8-11e9-9e99-e062e2328d56.jpg)

Likewise, if upper and lower mode are not available, leave the box (18) unchecked so that you can enter mode at (h).

#### CPUE historical averages
There are two ways to record historical data for CPUE:
 - by decade
 - by specifying a year

**Note:** You cannot mix decadal historical CPUE and year-specific history. In other words, your CPUE history list must be all by decades, if not, it should be all by specific years.

#### Decadal CPUE history
Historical data can be entered for years as far back as the 1930s.

![historical decade](https://user-images.githubusercontent.com/32430299/50061430-4fcfe100-01db-11e9-9851-0a37ba86f7ed.jpg)

To enter historical CPUE, double click any item on the list of decades. You can also select a decade and press the Add button (encircled). The form for entering historical CPUE will appear with the selected decade. 

![historical cpue form](https://user-images.githubusercontent.com/32430299/49489851-df929880-f887-11e8-97f3-a19c448bcb1c.jpg)

Enter the historical CPUE at (21) and unit at (22). Save the historical data by pressing on the OK button (23).

The database gives feedback by adding the new CPUE historical data to the list.

![historical cpue form feedback save](https://user-images.githubusercontent.com/32430299/50061684-8575c980-01dd-11e9-8bc9-478c770ea08f.jpg)

#### Year-specific CPUE history
When you want to enter a specific year's CPUE, then uncheck By decade (encircled).

![cpue by year 1](https://user-images.githubusercontent.com/32430299/50061791-2c5a6580-01de-11e9-959a-b896e97992c3.jpg)

You will be presented initially with an empty list.

Double click on this list or click on the Add button to enter a new historical CPUE record.

![encode historical cpue by year](https://user-images.githubusercontent.com/32430299/50062044-b35c0d80-01df-11e9-8f80-436c5050044e.jpg)

Input the year at (i), the average CPUE for that year at (j), the unit at (k), and notes, if any, at (l). To save the data, click on the Ok button (m).

#### Switching from decadal to year-specific CPUE history

It was already mentioned earlier that it is not allowed to mix decadal and year-specific CPUE history in the list. In fact, if the history list is not empty, the software enforces this by disabling the By decade check (encircled) i.e. the checkbox cannot be unchecked.

![disabled bydecade check](https://user-images.githubusercontent.com/32430299/50068030-e4980600-01fe-11e9-96e6-418555b5d913.jpg)

So if you change your mind and want to enter year-specific CPUE history, remove all items in the list. Once the list is empty, the checkbox is enabled and you can now switch to year-specific CPUE history.

### Catch composition
![fishing gear inventory form 5](https://user-images.githubusercontent.com/32430299/49489921-3b5d2180-f888-11e8-9e02-8f0e6f603b37.jpg)

Select the name of catch in the drop-down at (24). If you want the selected local name to appear in the list of dominant catch, click on (25). Its color will turn light-blue. Press on the Add button to add the name to the list. 

Click on (26) if you want the local name to appear on non-dominant catch. 

Enter the percentage of dominance (i.e greater than 50%) at (27). 

Composition of dominant catch (25) is required. Percentage of dominance can be left blank. If answered, it will only accept whole numbers from one to 100.

### Accessories
![fishing gear inventory form 7](https://user-images.githubusercontent.com/32430299/49489952-647db200-f888-11e8-91b5-1d633d0ee00c.jpg)

Select an accessory in the dropdown list (28).

To add the selected accessory, click on the Add button (29).

Accessories data are optional.

If an accessory is not listed, just type it on the dropdown (28). The database will ask you to confirm if you want to add a new accessory.

![new accessory](https://user-images.githubusercontent.com/32430299/49489985-97c04100-f888-11e8-92f7-531cf0a4794f.jpg)

Select Yes to save the accessory to the database. Feedback is given by the software by adding it to the list of accessories
### Expenses
![fishing gear inventory form 8](https://user-images.githubusercontent.com/32430299/49490023-d35b0b00-f888-11e8-875e-fd1f5f0eda07.jpg)

Double click on the list (32) or click on the Add button (31) to add a new expense item.

The new expense item will appear.

![new expense form](https://user-images.githubusercontent.com/32430299/49490056-07363080-f889-11e8-9637-192bbb592f0d.jpg)

Provide the expense item (33), cost (34), source of funds(35), and notes (36). Press on the Ok button (37) when done

Expenses are optional.

### Notes
![fishing gear inventory form 9](https://user-images.githubusercontent.com/32430299/49490094-3ea4dd00-f889-11e8-94c3-49a05a4d9f67.jpg)

If you have notes for this gear inventory, enter them in 38. 

This is optional.

### Saving the gear inventory
To save the data we entered for gear inventory, click on the OK button (39). The database examines what we have entered in our form and if any required values are missing, it will inform us using this message.

![cannot save gear inventory](https://user-images.githubusercontent.com/32430299/49490132-6ac05e00-f889-11e8-95d1-7b4c86f12245.jpg)

Remember, almost all values in the database form are required. The only exceptions are CPUE historical data, accessories, expenses, and composition of non-dominant catch. In other words, all fields should be answered but only historical CPUE, accessories, expenses, and non-dominant catch are optional.

### Feedback after saving fishing gear inventory data
When the data is successfully saved, the database gives a feedback by listing the newly entered gear inventory data into the main inventory database window.

![detail of saved gear inventory](https://user-images.githubusercontent.com/32430299/49490169-980d0c00-f889-11e8-8700-59268c7b9d0c.jpg)

## Exporting our data
The database provides us an easy way to enter our inventory data while avoiding errors and simple mistakes like entering numerical data that is not really a number. For further analysis and distribution of results to stakeholders, we can export our data to Excel.

First, we have to open our data so that it is arranged in a tabular format similar to how it will appear in Excel. We do this by first, selecting our inventory project (1) and then clicking on icon (2) in the toolbar

![toolbar view data table](https://user-images.githubusercontent.com/32430299/49490360-97c14080-f88a-11e8-83d1-c1e88f79144d.jpg)

After that, the table view of inventory data form will appear.

![inventory table 1](https://user-images.githubusercontent.com/32430299/49490378-bc1d1d00-f88a-11e8-9dbf-a1ede1322461.jpg)

On the tree on the left is a list of topics similar to the tabbed pages of the form where we encoded our gear inventory data (shown below). On the right is shown a tabular view of the data per topic.

![tabbed pages gear inventory](https://user-images.githubusercontent.com/32430299/49490409-e242bd00-f88a-11e8-9e88-c1ba41f32eb2.jpg)

### Examples of tabular view.

Months of fishing.
![inventory table 2](https://user-images.githubusercontent.com/32430299/49490447-0dc5a780-f88b-11e8-805d-0b211e8d07ee.jpg)

CPUE historical trends
![inventory table 3](https://user-images.githubusercontent.com/32430299/49490454-1d44f080-f88b-11e8-868a-b968a8b69b11.jpg)

### Exporting to Excel
Exporting data from an inventory project to Excel is done by clicking on a button in the toolbar.

![Inventory table view toolbar](https://user-images.githubusercontent.com/32430299/49490548-8b89b300-f88b-11e8-9949-5013ad5497cc.jpg)

When the export button (1) is clicked the database asks you for the filename that will contain the exported data. For now, the only working option is to export the data as an Excel file (2).
 
Provide the filename in the field (3).

![Dialog box asking for filename](https://user-images.githubusercontent.com/32430299/49490608-ba078e00-f88b-11e8-847e-3f691397c37f.jpg)

The new excel file will now contain all the data topics, with each topic in a separate sheet. In other words, all the inventory data in one project is found in the excel file.

![Excel view of the data](https://user-images.githubusercontent.com/32430299/49490644-d7d4f300-f88b-11e8-83ea-9e69788ad651.jpg)

