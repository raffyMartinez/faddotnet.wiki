Fishing ground maps are gridded to make it easy to locate where a fisher gets his catch. Grids are 2 kilometers x 2 kilometers in size. They are addressed using numbers for rows and letters for columns. 

We call it a Grid25 map because there are 25 rows and 25 columns in the grid. This system exists for the whole Philippines, meaning that one can easily create a gridded map for any fishing ground within the Philippines.

A 25x25 grid is contained in a major grid, and are referred by their numerical labels.In our example, 588 and 589 are the major grid labels. 

A grid is named based on three parts:
1. Major grid label, followed by a dash
2. Column name of the grid (Letters A to Y)
3. Row name of the grid (Numbers 1 to 25)

The grid map below is the one used for our Boracay example. So to write the grid cell near the southernmost tip of Boracay, we write:

**588-R15**

Our example map has a title (1), column names (2), row names (3), upper left grid (4), lower right grid (5), major grid number (6), and UTM zone (7). It is also composed of one or more major grids (blue square) and many minor grids (red square)

The upper left grid is 588-A1, and the lower right grid is 589-G25.

![boracay grid](https://user-images.githubusercontent.com/32430299/49495612-8eda6a00-f89e-11e8-8b43-c3ae8169cd20.jpg)

Our grid maps will obviously have many minor grids. Some of them will be in water, some wholly inland, and some will be in the shoreline. FAD will know if any grid inputted is inland. When this happens, FAD will ask you to confirm if this is really what you wanted to do.

The upper left grid, ULG (4), and the lower right grid, LRG (5), define a rectangular area which has a special meaning. It defines the extent of our fishing ground. Knowing the extent allows the software to know whether any inputted grid location is inside or outside this special rectangular area. Thus, when a user, for example, enters a valid grid name such as 589-J15, FAD will know right away that this location is outside the extent

![extent](https://user-images.githubusercontent.com/32430299/49495889-73bc2a00-f89f-11e8-8f7d-1731c0be8ff9.jpg)

For emphasis, the ULG for our example map is 588-A1 and LRG is 589-G25.

When you create a new target area, you will be asked to enter the ULG and LRG of your fishing ground.