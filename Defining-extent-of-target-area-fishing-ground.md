The reason for defining the extent of the fishing ground of a target area is to let the database know the limits of the fishing ground so that areas outside of the defined area will not be included. The fishing ground extent is taken from [Grid25 maps](https://github.com/raffyMartinez/faddotnet/wiki/Grid25-fishing-ground-maps). To proceed, we must already have one or more Grid25 maps of our target area.

We do this by clicking on the + button which is the button encircled in red.

We then provide the details as shown in the next example. The details that we provide are taken from our example map. For description (1), we enter the name of our map which is Boracay. Then we enter the upper left grid of the map (2) and the lower right grid (3). We press the OK button to save the data.

**Remember:** The information that we provide in Upper left (2) and lower right (3) of extent is taken from the gridded map. 

![define extent](https://user-images.githubusercontent.com/32430299/49495423-e4fadd80-f89d-11e8-95b5-c055f84cb6bb.jpg)

After we press the OK button the details are validated, and if successful, the newly entered fishing ground extent will be shown.

![saved aoi](https://user-images.githubusercontent.com/32430299/49495481-11165e80-f89e-11e8-9715-ae7bb14854d4.jpg)

In the example target area shown above, we can see the following
1. The name of our target area which is Boracay
2. The code which is Bor
3. The zone which is 51N
4. The description and grid extent (upper left and lower right) of the target area. The extent was derived from the map we made for our target area. By knowing the extents, we avoid encoding grids that are not included the target area.