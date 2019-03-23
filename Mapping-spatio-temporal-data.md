### Using spatio-temporal data
Open a map window by clicking on the map button in the toolbar.\
![mapping button](https://user-images.githubusercontent.com/32430299/52891422-ea41a600-31c5-11e9-8ea6-d539889f12c5.jpg)

Open the spatio-temporal mapping tool using the menu item shown.\
![st mapping menu](https://user-images.githubusercontent.com/32430299/53317678-8a56a800-3907-11e9-8169-3eb051defa4a.jpg)

The Spatio-Temporal Mapping form will open.\
![st mapping form tab1](https://user-images.githubusercontent.com/32430299/54402876-c744dc00-4708-11e9-8c20-431be50003cb.jpg)

The start tab contain the following parts

|Number|Part|Use|
|---|---|---|
|1|Open file button|Use to open the data file that contains spatio-temporal data for mapping|
|2|File name|Contains the file name of the spatio-temporal data file|
|3|Select column name for longitude values|Select from the list the column for longitude|
|4|Select column name for latitude values|Select from the list the column for latitude|
|5|Select column name for temporal values|Select from the list the column for temporal values|
|6|Select column name for value to be mapped|Select from the list the name of the data to be mapped|
|7|Read file button|Reads the data in the selected file|
|8|Start time period|Select time period to start|
|9|End time period|Select time period to end|

#### Loading the data
1. Select the data file by clicking on button 1.
2. In the longitude column dropdown list, select the name for longitude data.
3. Select latitude, temporal and values column using their respective dropdown lists.
4. Click on the Read file button.
5. When the file is successfully read, the status indicator will say "Finished reading data"
6. Provide start and end time periods for mapping.

By this time, the form should look like our next example\
![st mapping form tab1 filed](https://user-images.githubusercontent.com/32430299/54403667-d9744980-470b-11e9-838e-a2c637278dc2.jpg)

### Metadata
The metadata page contains extensive documentation and description about the dataset that you just opened\
![st mapping metadata page](https://user-images.githubusercontent.com/32430299/54403770-366fff80-470c-11e9-80ec-e7b2614363fb.jpg)

Metadata is only available on NCCSV file types. Other csv file types do not contain metadata.

### Dataset summary
The next page contains a summary of the dataset that we just read\
![st mapping data summary](https://user-images.githubusercontent.com/32430299/54404134-84393780-470d-11e9-8cda-f0044c7c8d51.jpg)

|Summary item|Description|
|---|---|
|Number of time periods|Number of time slices contained in the dataset|
|Number of point coordinates|Number of points that make up the gridded dataset|
|Inland points|Number of points that were detected inland|
|Number of values|Number of values in the dataset|
|Number of unique values|Number of unique values|
|Maximum|Maximum value found in the dataset|
|Minimum|Minimum value found in the dataset|

### Categories
Open the Categories tab. This tab has the following parts.\
![st mapping form tab2](https://user-images.githubusercontent.com/32430299/54406758-4ab8fa00-4716-11e9-8c8c-e055ba96e331.jpg)

|Number|Name|Use|
|---|---|---|
|1|Data points button|Click to show the data points or spatial component of the data|
|2|Grid button|Click to create a mesh or grid from the data points|
|3|Select color scheme|Select the scheme that will determine the colors of the categories|
|4|Classification scheme|Select scheme to classify the data for mapping|
|5|Number of categories|Provide number of categories. Default is 5|
|6|Categorize button|Categorize data using the selected scheme. Default is [Jenk's - Fisher algrorithm](https://en.wikipedia.org/wiki/Jenks_natural_breaks_optimization)|
|7|Categorization result|The categories, with assigned color, number of data points in the category will be listed here|
|8|Number of periods|Number of time periods selected in the dataset|
|9|Number of values|Number of values in the categorized dataset|
|10|Minimum|Data minima categorized|
|11|Maximum|Data maxima categorized|
12|Unique values|Number of unique values in the categorized dataset|

#### Classification options that you can use
##### Jenk's-Fisher's Algorithm
Jenk's - Fisher algorithm categorize the data into groups. The algorithm strives to make groups where for each group, the difference of values from each other is minimized. At the same time, the differences among groups is maximized. As mentioned in this [article about the algorithm](https://en.wikipedia.org/wiki/Jenks_natural_breaks_optimization), Jenks-Fisher "seeks to reduce the variance within classes and maximize the variance between classes".

##### Equal interval
Equal interval divides the  range of the dataset( maximum and minimum) into equally sized intervals or subranges. This classification method emphasizes the quantity of an attribute relative to another. If this option is selected, you will be asked to input some numbers required to do the classification.

![st mapping equal interval form](https://user-images.githubusercontent.com/32430299/54743782-1ce52100-4c00-11e9-9cc9-4bcc62e3a3d0.jpg)

|Part|Description/Function|
|---|---|
|1|Equal interval option is selected|
|2|Categorize button is clicked to open a form where you make the intervals|
|3|Range of the dataset showing minimum and maximum values|
|4|Enter starting value of the intervals|
|5|Enter size of the interval|
|6|Enter number of classes desired, or|
|7|Enter end value of the intervals|
|8|Press to create sub-intervals or classes|
|9|List of intervals created|


##### Unique values
This classification scheme puts each unique value in the dataset into its own category. This scheme only makes sense if the dataset contains categorical or nominal variables. The order or magnitude of the nominal values do not mean anything. One example of categorical data that we will soon be encountering is the Coral Reef Watch Bleaching Alert Area. 

|Category|Description|
|---|---|
|0|No Stress|
|1|Bleaching Watch|
|2|Bleaching Warning|
|3|Bleaching Alert Level 1|
|4|Bleaching Alert Level 2|

##### User defined interval
This option is still being developed
 
#### Steps to categorize data
Categorizing the data can only proceed after you have loaded a dataset file, read the data, and specified the starting and ending time period.\
![st mapping data time period](https://user-images.githubusercontent.com/32430299/53694631-7e2d8780-3dec-11e9-88a3-d0327c9e6d91.jpg)

1. The most common first steps we do in categorizing the data is illustrated in our example shown below.\
![st mapping categorize 1](https://user-images.githubusercontent.com/32430299/54746339-de069980-4c06-11e9-9ae9-325251a7a1a9.jpg)

We click on the Data points button (1) in order to create a mesh (2) that represents that data points of the dataset. 

2. Less commonly, we may get a dataset where the shape of the grid is not rectangular. In this case when we click on the Data points button, we will get a grid of points similar to out next example.\
![st mapping non-regular grid](https://user-images.githubusercontent.com/32430299/54747307-7aca3680-4c09-11e9-8cd2-6565cab5a459.jpg)

In this case, we have to select 4 adjacent points that define a grid cell. As our example below shows, we selected the four points in the map (encircled in red).\
![st mapping non-regular grid select points](https://user-images.githubusercontent.com/32430299/54747511-1c518800-4c0a-11e9-9fdb-bebbaebb12b1.jpg)

3. Click on the Grid button. A grid or mesh should show up in our map.\
![st mapping non-regular grid mesh](https://user-images.githubusercontent.com/32430299/54748855-d39bce00-4c0d-11e9-8a99-66efac8233e6.jpg)

In order to hide the grid points and show only the mesh, use the layers window to uncheck the visibility of the grid points layer.\
![st mapping non-regular grid uncheck points](https://user-images.githubusercontent.com/32430299/54748179-e1505400-4c0b-11e9-97d8-fef9883cbc0a.jpg)

4. Then we select what categorization option to use and then click on the Categorize button (3). The results of the categorization will appear in (4). Each category has a color assigned to it. The result also shows the range of values that belong to each category as well as the number of values included. Some summary numbers will be shown in (5).\
![st mapping categorize 2](https://user-images.githubusercontent.com/32430299/54746340-de9f3000-4c06-11e9-9e81-8f3122e0aab1.jpg)

After we have created our categories, the next step is to see how each time slice maps out.

### Mapping
The mapping tab has the following parts.

![st mapping mapping tab](https://user-images.githubusercontent.com/32430299/54749387-5709ef00-4c0f-11e9-92de-901bf0e21b06.jpg)

|Number|Name|Use|
|---|---|---|
|1|List of time periods|The list contain the time periods in our data that will be available for mapping\. Click on an item to see it on the map.|
|2|Map item up|Maps the next item up from the currently selected time period|
|3|Map item down|Maps the next item down from the currently selected time period|
|4|Legend and summary|Shows the categories on the map, count of points in a category and percent|
|5|Graph|Shows how the categories contribute to 100 percent.|
|6|Export time series to file|Categorizes all the items in the list (1) and exports the result as a text file|

### Exporting time series and viewing a time series graph
The Export to time series button exports the numbers of all time slices to a text file.\
![st mapping mapping time slice](https://user-images.githubusercontent.com/32430299/54864199-c2c69600-4d8e-11e9-86e2-41f67e2b3c64.jpg)

The text file is similar to this example.\
![st mapping time series text](https://user-images.githubusercontent.com/32430299/54864254-c4448e00-4d8f-11e9-9658-0fe8868a619d.jpg)

You can open the text file, copy the tabular data between the #BeginData# and #EndData# tags, and paste it into MS Excel. In Excel, you can do further analysis of the time series data.

In FAD, after exporting the data, you can view the time series as a graph.\
![st mapping time series graph](https://user-images.githubusercontent.com/32430299/54864309-7da36380-4d90-11e9-98f2-b7ae9ebe7235.jpg)