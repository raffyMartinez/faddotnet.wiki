Understanding spatio-temporal dynamics of a fishing ground can help us better manage fishery resources. FAD3 has a tool that helps in visualization of how spatial data like chlorophyll and sea surface temperature behaves over time. 

### Getting the data
There are websites that allow anyone to download spatio-temporal data. However, a lot of these sites uses different approaches in how the data is accessed. Fortunately, NOAA, or the National Oceanic and Atmospheric Administration of the United States created the [ERDDAP website](https://coastwatch.pfeg.noaa.gov/erddap/index.html) which serves as a middleman between data servers and us, users. ERDDAP understands the different protocols these data servers use. In turn, ERDDAP gives us a simple to use interface to download the data.

More importantly, ERDDAP allows computer to computer communication. Webpages are used by humans to view content hosted by websites. A computer program such as FAD3 cannot directly use data inside webpages. However, another protocol called RESTful web service allows computer programs to talk directly to servers such as ERDDAP. Using the RESTful protocol, the computer can access the data on a webserver which could be hosted on another continent as if it is just a computer found in your local network.

### Getting the data manually
FAD3 will be using the RESTful protocol to directly download oceanographic data hosted on webservers. But it will be useful know how to download the data manually. In our sample exercise, we will download scientific quality chlorophyll a data using ERDDAP.

Before we can download data, we must supply 3 important pieces of information:
1. Location - we must supply the extent of the data. Usually we have to give the maximum and minimum latitude and longitudes that enclose the area we are interested in.
2. Time - we supply a time start and a time end for the data that we want to download. For example we may want to get data starting from January 1, 2018 and ending on the present date.
3. Data - we supply the data that we want to get. Examples of available data include chlorophyll a, sea surface temperature, and hotspots where coral bleaching may happen.

#### Downloading the data
1. Navigate to the [ERDDAP homepage](https://coastwatch.pfeg.noaa.gov/erddap/index.html). (Ctrl-click on the link to open it on a new tab)

2. Use the search tool (encircled) and input "chlorophyll science quality" to get a listing of possible downloads.\
![erddap home page](https://user-images.githubusercontent.com/32430299/53692594-ad80cc00-3dcd-11e9-8f30-324e4fce9cea.jpg)

3. Although the results are not all science quality, the listing at the top usually contain the most relevant result.\
![erddap search results](https://user-images.githubusercontent.com/32430299/53692518-7f4ebc80-3dcc-11e9-91c6-f205968f0d8f.jpg)

4. Looking at the first three rows of the results, we can see that we can download daily, weekly, and monthly composite chlorophyll data. 

5. We will download monthly composite data so we will click on the data link as shown in our next example.\
![erddap search results download link encirlced](https://user-images.githubusercontent.com/32430299/53692573-495e0800-3dcd-11e9-8c0d-c3a538ababb1.jpg)

6. In our download page we see the title and a table with 3 columns (1,2,3) and 4 rows (4,5,6,7). We also see some sliders (encircled in blue) for adjusting the values of the parameters in our 4 rows.\
![erddap download page](https://user-images.githubusercontent.com/32430299/53692847-af4c8e80-3dd1-11e9-8f94-a668c81aeb9e.jpg)

Let us now specify the time period of the data we want to download. As an example we want to download data for the entire year of 2018 up to the present time. Move the slider (blue) until the date in the textbox (red) is the one we want. You can also type the value directly in the text box.
![erddap input time slider](https://user-images.githubusercontent.com/32430299/53692931-20407600-3dd3-11e9-902f-410900d8b718.jpg)

Do the same for the latitude and longitude values.  Be aware where the maximum and minimum values are located\
![erddap lat lon max min](https://user-images.githubusercontent.com/32430299/53692978-efad0c00-3dd3-11e9-9355-9ce0eee0d8ad.jpg)

We already saw that our download interface has three columns - start, stride, and stop. Stride is a value that allows us to skip downloading some rows. If we have a stride value of 1 then we will be downloading all the values that fit within our start and stop values. If we enter 2 for our stride, then we will download one row and skip the next row.

Our next example will show the latitude and longitude values for Visayan Sea already inputted.\
![erddap visayan sea lon lat](https://user-images.githubusercontent.com/32430299/53693030-d6f12600-3dd4-11e9-9654-3ace59442727.jpg)

We have to specify the type of file to download by selecting one of the values in the dropdown\
![erddap types of download](https://user-images.githubusercontent.com/32430299/53693102-56cbc000-3dd6-11e9-8e5e-944a5bb1c812.jpg)

If you want to use the data you will download in FAD, then the best data type to use is nccsv. NCCSV file types include an extensive metadata that describes the data that you will download. You can also use csvp or cvs. Do not use csv0 because the data that you will download won't have column headers.\
![erddap specify file type](https://user-images.githubusercontent.com/32430299/53875240-102cce80-403f-11e9-965a-81175d18483b.jpg)

If we are satisfied with the values we have entered, then we can download the data by clicking on the Submit button (encircled in red). After a shortwhile, you will be asked what to do with the data you just finished downloading.\
![erddap downloaded data](https://user-images.githubusercontent.com/32430299/53693242-a0b5a580-3dd8-11e9-8f7b-1296827b3cb7.jpg) 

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

### Dataset summary
The next page contains a summary of the dataset that we just read\
![st mapping data summary](https://user-images.githubusercontent.com/32430299/54404134-84393780-470d-11e9-8cda-f0044c7c8d51.jpg)

!Summary item|Description|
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
![st mapping form tab2](https://user-images.githubusercontent.com/32430299/53694463-6c4ae500-3dea-11e9-821a-ce0b825c2ad9.jpg)

|Number|Name|Use|
|---|---|---|
|1|Select color scheme|Select the scheme that will determine the colors of the categories|
|2|Classification scheme|Select scheme to classify the data for mapping|
|3|Number of categories|Provide number of categories. Default is 5|
|4|Categorize button|Categorize data using the selected scheme. Default is [Jenk's - Fisher algrorithm](https://en.wikipedia.org/wiki/Jenks_natural_breaks_optimization)|
|5|Categorization result|The categories, with assigned color, number of data points in the category will be listed here|
|6|Number of values|Number of values categorized|
|7|Minimum|Data minima categorized|
|8|Maximum|Data maxima categorized|
|9|Data points button|Click to show the data points or spatial component of the data|
|10|Grid button|Click to create a mesh or grid from the data points|

#### Categorizing the data
When the data is categorized, FAD3 examines the data that belongs to the starting and ending time period which in our example is January 2018 to December 2018.\
![st mapping data time period](https://user-images.githubusercontent.com/32430299/53694631-7e2d8780-3dec-11e9-88a3-d0327c9e6d91.jpg)

##### Jenk's-Fisher's Algorithm
Jenk's - Fisher algorithm categorize the data into groups. The algorithm strives to make groups where for each group, the difference of values from each other is minimized. At the same time, the differences among groups is maximized. As mentioned in this [article about the algorithm](https://en.wikipedia.org/wiki/Jenks_natural_breaks_optimization), Jenks-Fisher "seeks to reduce the variance within classes and maximize the variance between classes".

##### Equal interval

##### User defined interval

#### Unique values
Unique values places each unique value in the dataset into its own category. This classification scheme only makes sense if the dataset contains categorical or nominal variables. The order or magnitude of the nominal values do not mean anything. One example of categorical data that we will soon be encountering is the Coral Reef Watch Bleaching Alert Area. 

|Category|Description|
|0|No Stress|
|1|Bleaching Watch|
|2|Bleaching Warning|
|3|Bleaching Alert Level 1|
|4|Bleaching Alert Level 2|
 
#### Steps to categorize data
1. Select the color scheme (1) to tell apart one category from another. The encircled scheme is recommended\
![st mapping select color scheme](https://user-images.githubusercontent.com/32430299/53320072-7020c800-390f-11e9-8ef4-85e591759dd5.jpg)

2. Enter the number of categories in 2. The default of 5 is acceptable.

3. Click on the Categorize button (3).

4. A successful categorization of the data will have a result similar to our next example.\
![st mapping categorization result](https://user-images.githubusercontent.com/32430299/53320231-0359fd80-3910-11e9-9eea-1929df388720.jpg)

Each category has a color assigned to it. The result also shows the range of values that belong to each category as well as the number of values included.

5. Show the data points on the map by clicking on the data points button (8). Our map window should now look like our next example.\
![st mapping data points](https://user-images.githubusercontent.com/32430299/53694729-f21c5f80-3ded-11e9-8121-9f0bb2a537df.jpg)

6. Our next step is to select 4 points in the map which will determine the shape of a single grid. Click on the select tool in the mapping toolbar.\
![selection tool map](https://user-images.githubusercontent.com/32430299/53694742-2263fe00-3dee-11e9-8cca-a1e9c2dd27a4.jpg)

Next, select 4 closest points that define a grid polygon. As our example below shows, we selected the four points in the map (encircled in blue).\
![st mapping select 4 points](https://user-images.githubusercontent.com/32430299/53694765-65be6c80-3dee-11e9-8f92-0f4425960f49.jpg)

7. Finally for this step, click on the Grid button (9). A grid or mesh should show up in our map.\
![st mapping mesh with points](https://user-images.githubusercontent.com/32430299/53694840-25132300-3def-11e9-98c7-de881870979f.jpg)

Using the layers window, turn off the display of the grid points layer by not checking on its box.\
![st mapping hide data points layer](https://user-images.githubusercontent.com/32430299/53875951-b1685480-4040-11e9-860e-92d94e516b2c.jpg)

Our map, without the data points, should now look like this\
![st mapping mesh](https://user-images.githubusercontent.com/32430299/53694804-b1711600-3dee-11e9-95a2-db72a2b79bd3.jpg)

### Mapping
The mapping tab has the following parts.

![st mapping mapping tab](https://user-images.githubusercontent.com/32430299/53322883-acf0bd00-3917-11e9-8395-1ccae3d7471f.jpg)

|Number|Name|Use|
|---|---|---|
|1|List of time periods|The list contain the time periods in our data that will be available for mapping\. Click on an item to see it on the map.|
|2|Map item up|Maps the next item up from the currently selected time period|
|3|Map item down|Maps the next item down from the currently selected time period|
|4|Legend and summary|Shows the categories on the map, count of points in a category and percent|
|5|Graph|Shows how the categories contribute to 100 percent.|
|6|Export time series to file|Categorizes all the items in the list (1) and exports the result as a text file|

