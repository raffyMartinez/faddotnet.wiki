The fisher, fishing vessel and fishing gear inventory database is part of the Fisheries Assessment Database (FAD). To be able to encode our inventory data we must have the database with the following requirements.

|Requirement|Reading material|
|---|---|
|1. A computer with the fisheries assessment database already installed|[Installing FAD](https://github.com/raffyMartinez/faddotnet/wiki/Installing-FAD)<br> [Installing mapping component (optional)](https://github.com/raffyMartinez/faddotnet/wiki/Installing-the-mapping-component)<br> [The installation folder](https://github.com/raffyMartinez/faddotnet/wiki/Opening-FAD-for-the-first-time)<br> [Opening FAD for the first time](https://github.com/raffyMartinez/faddotnet/wiki/Opening-FAD-for-the-first-time)|
|2. A target area already defined in the database||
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

|Form|Field|
|---|---|
|![form encode fisher and boat](https://user-images.githubusercontent.com/32430299/49488546-09e15780-f882-11e8-8584-c2c1c4b0fde7.jpg)|

1. Province - required<br>
2. Municipality -required<br>
3. Barangay -required<br>
4. Sitio – optional and maybe left blank. Do not put “none” or “not applicable” otherwise you will be entering a sitio with a name of none.<br>
5. Number of fishers – required<br>
6. Number of commercial fishing vessels – required<br>
7. Number of municipal motorized vessels – required<br>
8. Number of municipal non-motorized vessels-required<br>
9. Date of survey – required<br>
10. Name of enumerator – required<br>|



