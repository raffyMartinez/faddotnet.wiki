The fisher, fishing vessel and fishing gear inventory database is part of the Fisheries Assessment Database (FAD). To be able to encode our inventory data we must have the database with the following requirements.

|Requirement|Reading material|
|---|---|
|1. A computer with the fisheries assessment database already installed|[Installing FAD](https://github.com/raffyMartinez/faddotnet/wiki/Installing-FAD)<br> [Installing mapping component (optional)](https://github.com/raffyMartinez/faddotnet/wiki/Installing-the-mapping-component)<br> [The installation folder](https://github.com/raffyMartinez/faddotnet/wiki/Opening-FAD-for-the-first-time)<br> [Opening FAD for the first time](https://github.com/raffyMartinez/faddotnet/wiki/Opening-FAD-for-the-first-time)|
|2. A target area already defined in the database||
|3.A target area with at least one enumerator |[Enumerators](https://github.com/raffyMartinez/faddotnet/wiki/Enumerators)|

 If we already accomplished the three prerequisites, then we can proceed with using the fishers, vessels and fishing gear inventory database.  If you are interested, there is also a longer version of this document (fisheries inventory database.pdf)

When we conduct a fisheries inventory for fishers, vessels, and gears, we are actually doing a project. It is a project because determining how many fishers, boats, and gears are found in a location is definitely time bound. This activity has a definite beginning and end. When we do another inventory in the future, that will be another project.

Another reason why this is considered a project is that fisheries inventory is an activity with a defined location. We do not do it just anywhere. We know where the boundaries are and all activities take place within the boundary.

So the first step is to define where the inventory is taking place. In our software, we create an inventory database inside a target area. Since a target area’s boundary is already defined, the inventory database will just assume the boundary of the target area where it is contained.  
