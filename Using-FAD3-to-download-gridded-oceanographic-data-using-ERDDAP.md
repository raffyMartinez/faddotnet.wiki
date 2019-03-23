FAD3 is able to download gridded, oceanographic data using ERDDAP. To know what datasets are available for download, we can refer to this list shown on [ERDDAP>griddap](https://coastwatch.pfeg.noaa.gov/erddap/griddap/index.html?page=1&itemsPerPage=1000). FAD3 will not use the list shown on this page. Instead, you have to download the metadata of the dataset you want to use and save it to your computer. The metadata saved on your computer will be used by FAD in downloading gridded data.

In our example below, we wanted to download the ISO 9115 metadata for AVHRR Pathfinder Version 5.3 L3-Collated (L3C) SST, Global, 0.0417°, 1981-present, Daytime (1 Day Composite). We clicked on encircled link (red), then we saved the metadata file to the computer.\
![st download iso metadata](https://user-images.githubusercontent.com/32430299/53997743-533e8d00-4178-11e9-9471-ecade35dd116.jpg)

To proceed with downloading of gridded data using ERDDAP, first, we must have an open map window. Click on the button to open the map.\
![open map window button](https://user-images.githubusercontent.com/32430299/52891422-ea41a600-31c5-11e9-8ea6-d539889f12c5.jpg)

Then we use this menu item to open the download form.\
![st download grid menu](https://user-images.githubusercontent.com/32430299/54005875-11bcda80-4196-11e9-9dce-7ac55cf2bcd5.jpg)

The download data form will show up in your screen. The form has the following parts\
![st download gridded data form](https://user-images.githubusercontent.com/32430299/54006049-c22ade80-4196-11e9-9154-a644a7a88071.jpg)

|Number|Part name|Function|
|---|---|---|
|1|Create download extent|Download extent defines the area that encloses the data you are interested in.To create an extent, we can: 1.) drag a selection box in the map across the the area we are interested in, 2.) Use the extent of an existing layer, or 3.) manually input the coordinates of an extent|
|2|Extent coordinates|Coordinates of the extents are shown here|
|3|Folder path|This shows the path to the folder where the metadata files are saved|
|4|Locate folder button|Click on this button to locate the folder where the metadata xml files are saved|
|5|Dataset list|This is the list of dataset that you want to download. Each item in the list is taken from a metadafile that you downloaded|
|6|Download selected dataset|Click on this button to open a form to further specify the details of the dataset that you will download|
|7|Close button|Closes this form|

### Create an extent by selecting an area in the map
Make sure that the Use a selection box option is selected\
![st download selection box option](https://user-images.githubusercontent.com/32430299/54009319-50a65c80-41a5-11e9-8774-bf6dee1aaa9b.jpg)

If not yet selected, click on the selection tool button in the mapping toolbar
![selection tool button](https://user-images.githubusercontent.com/32430299/53694742-2263fe00-3dee-11e9-8cca-a1e9c2dd27a4.jpg)

Next, select the area in the map that you want to map out.\
![st download define selection in map](https://user-images.githubusercontent.com/32430299/54009548-2f923b80-41a6-11e9-90be-37195910446c.jpg)

A new layer is created. The extent of this new layer will be used to download the data using ERDDAP.\
![st download extent created](https://user-images.githubusercontent.com/32430299/54009549-2f923b80-41a6-11e9-96a7-1ec2dd7c00c9.jpg)

The coordinates of the extent that you created will be listed as shown.\
![st download extent coordinates](https://user-images.githubusercontent.com/32430299/54009670-adeedd80-41a6-11e9-9ea3-986dc65fb9d2.jpg)

### Create a list of dataset for possible download
As mentioned earlier, FAD3 uses the metadata xml files that you downloaded from ERDDAP as the basis for downloading data using ERDDAP. In other words, FAD3 can only download a dataset such as sea surface temperature (SST) if a copy of the corresponding SST metadata xml file is saved in your computer. Of course, you can download the data manually as described in [this page](https://github.com/raffyMartinez/faddotnet/wiki/Spatio-temporal-oceanographic-datasets#getting-the-data-manually).

So we must provide the folder where the metadafiles are saved. We do this by clicking on the Open Metada folder button.\
![st download open metadata folder button](https://user-images.githubusercontent.com/32430299/54010054-2efaa480-41a8-11e9-93bd-925b3126d158.jpg)

Locate the folder where the files are saved.\
![st download locate metadata folder](https://user-images.githubusercontent.com/32430299/54010130-87ca3d00-41a8-11e9-8922-7ed70dd44501.jpg)

If the folder contains xml metadata files, it will be listed as shown.\
![st download metadata listed](https://user-images.githubusercontent.com/32430299/54010732-f6a89580-41aa-11e9-9d2e-331c71314a77.jpg)

The data that you will be able to downloaded from ERDDAP using FAD3 is only limited by the metadafiles that are shown on the list. Each file has important details that describes the dataset as how our next example will show\
![st download list details](https://user-images.githubusercontent.com/32430299/54010876-81899000-41ab-11e9-835f-0914834dd836.jpg)

Aside from the title of the dataset, each metadata file is used by FAD3 to know the start and ending dates of the data, frequency of the data, and cell size of the grid. But that is not all what FAD3 knows about the dataset.

To actually download a dataset, open the ERDDAP>griddap data access form by clicking on the encircled button. This example below shows that we have selected Global Chloropyll data by NOAA VIIRs.\
![st download erddap griddap access](https://user-images.githubusercontent.com/32430299/54011908-2ce81400-41af-11e9-92dd-4cfe9aba1cf9.jpg)

This is the griddap data access form for downloading monthly composite, chlorophyll data.\
![st download ERDDAP griddap form](https://user-images.githubusercontent.com/32430299/54423645-1829f400-474c-11e9-8783-1fc191f9c079.jpg)

What this form will do is:
* Set up the grid dimensions consisting of
   * Geographical extent (start and end longitude and latitude) of the dataset
   * Start and end time period of the data
   * Vertical extent, if applicable 
* Get the grid variables 
* Set the type of file to download. The file types that FAD3 can work with include:
   * nccsv file type - contains metadata of the dataset (recommended)
   * csv file type - does not contain metadata
   * csv0 file type - does not contain metadata
   * other types - ERDDAP recognizes more data types. If you want to uses these other types, then you will have to download the file manually on the [ERDDAP>griddap website](https://coastwatch.pfeg.noaa.gov/erddap/griddap/index.html?page=1&itemsPerPage=1000)
* Set up the download URL
* Refresh the metadata
* Download the dataset
* Close and cancel the download

When the form has all the requirements, it will construct a URL that will be sent to the ERDDAP server. You can see the URL by clicking on the Download URL link. You can copy the download URL and paste it on any web browser's address bar if you want.

To refresh the metadata, and thereby refreshing the end time period of the dataset, click on the Refresh button.

To download the dataset using FAD3, click on the download button.

You will see a download progress window like the example shown below.\
![st mapping download form](https://user-images.githubusercontent.com/32430299/54425367-1c581080-4750-11e9-9228-ba72094f1c55.jpg)

### When downloading does not seem to work
As you may have already guessed, the files that you will be downloading can easily get big, especially if the geographical extent exceeds a degree of latitude and longitude. If your temporal dimension spans several years worth of data, it will be very easy to create a download that could be more than 100 megabytes in size. So when the download progress seems to be standing still after 5 minutes, the most likely reason is that the webserver has timed out. To verify this, copy the URL created by the Donwload URL link and paste it to any browser'w address bar. You will see the timeout error, but who knows,  your download might proceed successfully.