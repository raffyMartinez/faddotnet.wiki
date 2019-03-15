Understanding spatio-temporal dynamics of a fishing ground can help us better manage fishery resources. FAD3 has a tool that helps in visualization of how spatial data like chlorophyll and sea surface temperature behaves over time. 

### Getting the data
There are websites that allow anyone to download spatio-temporal data. However, a lot of these sites uses different approaches in how the data is accessed. Fortunately, NOAA, or the National Oceanic and Atmospheric Administration of the United States created the [ERDDAP website](https://coastwatch.pfeg.noaa.gov/erddap/index.html) which serves as a middleman between data servers and us, users. ERDDAP understands the different protocols these data servers use. In turn, ERDDAP gives us a simple to use interface to download the data.

More importantly, ERDDAP allows computer to computer communication. Webpages are used by humans to view content hosted by websites. A computer program such as FAD3 cannot directly use data inside webpages. However, another protocol called RESTful web service allows computer programs to talk directly to servers such as ERDDAP. Using the RESTful protocol, the computer can access the data on a webserver which could be hosted on another continent as if it is just a computer found in your local network.

FAD3 has the capabitlity to download spatio-temporal oceanographic data and is discussed [here](https://github.com/raffyMartinez/faddotnet/wiki/Using-FAD3-to-download-gridded-oceanographic-data-using-ERDDAP)

### Getting the data manually
FAD3 is able to [directly download oceanographic data hosted on webservers](https://github.com/raffyMartinez/faddotnet/wiki/Using-FAD3-to-download-gridded-oceanographic-data-using-ERDDAP) by using RESTful protocol. But it will be useful know how to download the data manually. In our sample exercise, we will download scientific quality chlorophyll a data using ERDDAP.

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

### Mapping spatio-temporal data
The next section discusses how to [use FAD3 to map spatio-temporal datasets](https://github.com/raffyMartinez/faddotnet/wiki/Mapping-spatio-temporal-data)
