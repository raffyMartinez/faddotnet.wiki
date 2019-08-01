The catch and effort database is responsible for storing fisheries assessment data. It consists of catch, which is concerned with the kinds and quantity of fish that was caught/harvested.
- What kind of fish were caught
- What is the total weight of each kind of fish
- How many of each kind of fish were caught
- How big were the fishes that were caught

The other part of the database is effort, or the activity of catching fish. Effort is concerned with the following:
- Where did fishing happen
- When did fishing happen
- What kind of fishing vessel was used
- How big was the fishing vessel used
- What kind of fishing gear was used
- What were the specifications of the gear
- How long did it take to catch the fish
- How many fishers were catching fish
- Where was the catch landed
- When was the catch landed

 The extent of the fishing activity that we are interested in is defined by the target area. Target areas contain one or more landing sites. All catch and effort data are collected in landing sites and is categorized by the kind of fishing gear used in getting the fish. It is in landing sites where enumerators interview fishers and sample the landed catch.

The relationship of target areas, landing sites and gears are visualized using the navigation tree.

![navigation tree sampling](https://user-images.githubusercontent.com/32430299/49923915-db9df080-feef-11e8-8450-102c954f92ea.jpg)

### Sampling the landed catch
Catch and effort data is collected per fisher coming back to land his catch. Armed with the following tools, the enumerator visits each boat laden (hopefully) with catch and talks to the operator/fisher regarding his catch.

|Measuring board|Weighing scale|Forms|Map|
|---|---|---|---|
|![measuring board](https://www.njfishandwildlife.com/images/marine/arthourly_apaisscup.jpg)|![weighing scale](https://user-images.githubusercontent.com/32430299/49926222-173bb900-fef6-11e8-95a8-8c1d5678d0b7.jpg)||![placermasbate](https://user-images.githubusercontent.com/32430299/49498237-58ecb400-f8a5-11e8-8030-2f3a8635a015.jpg)|
|Used for finding out size of fish caught|Used to measure weight of catch|Used for recording data|Used for determining  where fish was caught|

### Adding a new sampling
The data written in the forms are encoded to the database. New fish landing samplings are added by right-clicking any landing site and selecting the New sampling menu as shown below.

![new sampling](https://user-images.githubusercontent.com/32430299/49927638-57e90180-fef9-11e8-939d-0c665f564e5b.jpg)

The window for encoding sampling data will open.

![sampling form](https://user-images.githubusercontent.com/32430299/62331717-5bb0af00-b4ef-11e9-8564-4167c8679bc1.jpg)

This form has the following parts.

|Part|Function|Required|
|---|---|---|
|1|Select target area dropdown|Yes|
|2|Select landing site|Yes|
|3|Sampling date (month-day-year)|Yes|
|4|sampling time (24 Hour format)|Yes|
|5|Enumerator who did the sampling|Yes|
|6|Opens a window that will show enumerator's detail as well as other landings sampled by enumerator|
|7|Select gear class used for catching fish|Yes|
|8|Opens a window for specifying gears used in target area|
|9|Select gear variation used in the fishing operation|Yes|
|10|Displays gear specifications|
|11|Opens a window for inputting gear specifications|
|12|Displays sampling reference number|Yes|
|13|Opens a window for generating a reference number|
|14|Weight of fish catch|Yes|
|15|Weight of the sample|No|
|16|Check if live food fish is part of the landing|No|
|17|Fishing ground derived from grid map|No|
|18|Opens a window for inputting fishing ground|
|19|Additional fishing ground (if fishing ground covers more than one grid)|No|
|20|Date gear was set|No|
|21|Time gear was set|No|
|22|Date gear was hauled|No|
|23|Time gear was hauled|No|
|24|Number of times gear was hauled|No|
|25|Number of fishers|No|
|26|Vessel identifier|No|
|27|Select type of vessel used|Yes|
|28|Engine used|No|
|29|Engine horsepower|No|
|30|Dimension of fishing vessel|No|
|31|Opens a window for inputting vessel dimension|No|
|32|Displays operating expenses for this fishing operation|No|
|33|Notes|No|
|33|Cancel and closes the window|
|34|Saves the sampling data|

### Encoding data for the first time
There are some things to know the first few times fish landing data is encoded into the database. One is that FAD does not know what fishing gears are operated in the target area. Another thing is that FAD does not know the specs/characteristics of the fishing gears that are used. These information will be supplied by you.

#### Specifying gears used in target area
Since FAD does not know what gears are used in a target area, the gear variation dropdown will show an empty list when encoding fish landing the first few times.

![empty gear variation dropdown](https://user-images.githubusercontent.com/32430299/49983505-1d857000-ff9e-11e8-9801-631eb1b391e0.jpg)

To tell FAD what gears are operated in the target area, we click on the gear usage button (8). This will open the fishing gears database. From there we select a gear variation and specify the target area where the gear is used.

#### Inputting gear specifications
Again, FAD does not know the characteristics or specifications of fishing gears. The first time the specifications of a gear variation is inputted into the database, FAD will display this message. 

We have to tell FAD what gear characteristics/specifications need to be inputted to the database. We do this by clicking on the Ok button. We then input the spec, the datatype of the spec, and notes/description of the spec. The window allows us to input more than one specification per gear type.

Click on the link on how [gear specifications](https://github.com/raffyMartinez/faddotnet/wiki/Gear-specs) are encoded.

### Not all data are required
Surprisingly, important data such as fishing ground and duration of fishing (date and time set, date and time hauled) are not required. The reason is that not all fishing trips are successful. Some will be cancelled for various reasons like weather, mechanical breakdown, etc. Since cancelled trips are also recorded in FAD, then in this kind of situation, it will be impossible to know the fishing ground and other data. In other words, you can save the data for unsuccessful fishing trips provided that all required data are inputted.

### Incomplete data cannot be saved
Data from a successful fishing trip must be completely inputted. This simply means that aside from inputting all required data, fishing ground and soak time, i.e. dates and times of setting and hauling the gear, must be provided. The data will not save if fishing ground and soak time are not complete.

### The subsample
As mentioned earlier, catch and effort may require knowing how large individual fish are. More advanced monitoring may call for finding out how large and how much each individual fish weigh. What does this really mean in terms of doability? If it is required to measure and weigh individual fishes from the landed catch, then what do we do if there thousands of fish in the catch? Just grin and bear it?

![many fish](https://user-images.githubusercontent.com/32430299/50271560-0cda6b80-0470-11e9-9d21-81a6007f7141.jpg)

Subsampling is the only way of managing our time and effort when dealing with numerous fish in the landed catch. 

To subsample means getting random pieces of the catch with the aim of getting a pile of fish that you can work on.

### Catch composition
Catch composition involves the identification of the various fish comprising the catch, the combined weight of each species, and how many individuals there are in each species. FAD allows identification using scientific names and common/local names.