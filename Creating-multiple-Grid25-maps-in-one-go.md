We already discussed how to [make a Grid25 fishing ground map](https://github.com/raffyMartinez/faddotnet/wiki/Creating-a-Grid25-map). It can be pretty involved especially if multiple maps are required.

But there is an easy way of making multiple grid maps in a single operation. The idea is to use a grid template where each grid cell serves as the boundary of a Grid25 map. Each grid cell has a title field which will become the title of the grid map within the grid's boundary.

The numbered buttons in our example serves as the interface for the operation.\
![updated grid25 form](https://user-images.githubusercontent.com/32430299/55396511-9cff7500-5576-11e9-9d48-c43872059df7.jpg)

The function of the buttons are:
1. Define a new layout template - Pressing this button will open a form that will guide you in creating a grid layout template.
2. Retrieve existing layout template file - Pressing this button allows you to open an existing layout file.

#### Defining a new grid layout template and creating multiple grid maps
1. Open the Grid25 map window using this menu item.

![grid25 map menu](https://user-images.githubusercontent.com/32430299/52847179-757b5700-3146-11e9-9e33-0eee64117abf.jpg)

As already mentioned, if you want to make grid maps for Western Philippines (i.e. Palawan), use the zone 50 option. Otherwise select zone 51 for the rest of the Philippines.

2. Select the major grids where the grid25 map will be located.

![selecting major grid](https://user-images.githubusercontent.com/32430299/52695398-601bf680-2fa7-11e9-8fa7-8991ccd7324d.jpg)

3. Press button 1 to open the layout grids form.

4. Format your layout using the form.\
![layout helper form 1](https://user-images.githubusercontent.com/32430299/55393203-65d99580-556f-11e9-9a09-b73beae7adb6.jpg)

This form contains four tabs:
* Layout
* Fishing ground
* Results 
* Save

![layout helper tabs](https://user-images.githubusercontent.com/32430299/55393319-9faa9c00-556f-11e9-9e53-de21b638172b.jpg)

The first tab contains the following fields which will affect the layout as discussed below\
Page width - not implemented\
Page height - not implemented\
Rows - sets how many grid rows the layout template will have\
Columns - sets how many grid columns the template will have\
Overlap - sets amount of overlap between adjacent grids

There are two buttons inside.\
![layout tab buttons](https://user-images.githubusercontent.com/32430299/55393527-00d26f80-5570-11e9-8837-72f5fcf3975e.jpg)

|Button|Name|Function|
|---|---|---|
|1|Panel titles|Click on this button to provide titles to each panel in the layout grid|
|2|Edit layout|Click on this button to edit the layout of the panel, in other words, to change the number of rows and columns of the layout, and the amount of overlap|
<br>

5. Create a selection (yellow) making sure that it includes part or all of the selected major grids (pink).

![defining layout template](https://user-images.githubusercontent.com/32430299/52695397-601bf680-2fa7-11e9-95a9-78c9b9548f26.jpg)

6. The layout template grid (in blue) will be created. As seen in our example, the layout template contains two rows and two columns as specified.

![layout template created](https://user-images.githubusercontent.com/32430299/52695726-38795e00-2fa8-11e9-9cf7-2e78ee223a40.jpg)

7. Provide panel titles by opening the attribute form. To open the attribute form, click on button 1 located inside the first tab.

![layout tab buttons](https://user-images.githubusercontent.com/32430299/55393527-00d26f80-5570-11e9-8837-72f5fcf3975e.jpg)

The attribute table will show up. Earlier, we specified that our template will contain two rows and two columns. Therefore, the attribute table will have four rows. Input titles as shown in the next example. Make sure to fill up all title fields.

![Provide panel titles](https://user-images.githubusercontent.com/32430299/52697000-67450380-2fab-11e9-9853-a48b9ccbd97f.jpg)

8. Open the second tab of the layout grid form.\
Type in the name of the fishing ground.\
What will happen next is that FAD3 will make four Grid25 maps. Each map's title will be taken from panel titles that you just entered using the attribute table.

![input fishing ground](https://user-images.githubusercontent.com/32430299/55395441-26617800-5574-11e9-908c-85d0edb90ffe.jpg)

9. Open the third tab of the layout grid form to see the results of what we just did.

We will see a list of gridded maps. One of the maps will be checked.
![results list layout](https://user-images.githubusercontent.com/32430299/55396216-f2875200-5575-11e9-8ff5-8fb336888ad8.jpg)

The item on that is checked is shown on the map window.
![last panel created](https://user-images.githubusercontent.com/32430299/52698684-fb649a00-2fae-11e9-9258-cc51ac9a60c3.jpg)

If you want to add or remove subgrid lines to the map, click on the encircled button to [open a form to add or remove subgrid lines](https://github.com/raffyMartinez/faddotnet/wiki/Adding-subgrid-lines-to-the-map).

Just click on the checkbox to view the other maps that we made. We can only view one map at a time. At the bottom of the form is a checkbox for automatically expanding the map make it fill up the map form. 

10. The last tab allows us to save the gridded maps and the layout template.

![save grid layout tab](https://user-images.githubusercontent.com/32430299/55451735-d1227680-5606-11e9-9f94-f7d76ad6f65a.jpg)

This panel has 2 panels (1 & 2). Panel 1 is used for saving the gridded maps while panel 2 is used for saving the layout template. 

To save gridded maps, specify the folder where the gridded map files will be saved. Click on button 5. After selecting the folder, click on button 4 to save the grids.

To save the layout template, click on button 7 to specify the file name.

#### Opening an existing layout template and saved grid maps
This option applies if you have both the layout template files and Grid25 maps saved in your computer. What will happen here is that FAD3 will load the template file and all the Grid25 maps that correspond to the template.

1. Click on encircled button of the form. Locate the template file that you want to use. 

![template layout file open dialog](https://user-images.githubusercontent.com/32430299/52831048-0da91a00-310e-11e9-8994-98242d451e28.jpg)

2. The selected layout file will be displayed on the map window.

![template open in window](https://user-images.githubusercontent.com/32430299/52831162-958f2400-310e-11e9-8b23-e96ef04c6477.jpg)

Click on the encircled button to open the layout grid form.

3. The individual Grid25 maps saved in your computer's hard drive will be opened. Select the Results tab of the form to see a list of Grid25 maps that is loaded. Click on any checkbox to make a map visible.

![results list layout](https://user-images.githubusercontent.com/32430299/52831613-34685000-3110-11e9-8bef-756a742f11d4.jpg)

#### Creating new grid maps based on an existing template
This option is used when you have a copy of the template file but you have no Grid25 maps. Use this option when you want to create Grid25 maps based on the template that you have.

Using this option, you can easily make grid maps using a shorter process compared to the steps outlined in [Defining a new grid layout template and creating multiple grid maps](https://github.com/raffyMartinez/faddotnet/wiki/Creating-multiple-Grid25-maps-in-one-go#defining-a-new-grid-layout-template-and-creating-multiple-grid-maps).

1. Follow steps 1 and 2 as outlined [here](https://github.com/raffyMartinez/faddotnet/wiki/Creating-multiple-Grid25-maps-in-one-go#opening-an-existing-layout-template-and-saved-grid-maps). When you click on the Results tab, you will see that it is empty.

For example, someone gave you the template for Visayan Sea. When the layout template is displayed on the map it will look like this.
![template open in window](https://user-images.githubusercontent.com/32430299/52831162-958f2400-310e-11e9-8b23-e96ef04c6477.jpg)

As mentioned earlier, the results tab will be empty. To construct all four grid maps, right click on the list and select on Rebuild all Grid25 map on the shortcut menu.

![rebuild all grid maps](https://user-images.githubusercontent.com/32430299/52834120-223fdf00-311b-11e9-9728-479772b3be1e.jpg).

The software will build all the maps and the results is now filled up.

![grid25 map after rebuild](https://user-images.githubusercontent.com/32430299/52834195-84004900-311b-11e9-92d4-1586d882334c.jpg)



