It is possible to encode fish landing data in separate computers. To join the data into one database, you must merge a source database into a destination database. This is now possible in FAD.

But before doing any merging, it is important that you already have a backup copy of the database that will contain the merged data. This database is the destination database because it will receive the data from the source database.

1. To merge database, first select a target area. This is the destination target area. 

![merge -select AOI](https://user-images.githubusercontent.com/32430299/89145158-772b1b80-d582-11ea-8cc5-37f699413a20.jpg)<br><br>

2. Then click on the Merge menu.

![merge -merge menu](https://user-images.githubusercontent.com/32430299/89145156-76928500-d582-11ea-848e-dcb221d3161e.jpg)<br><br>

3. Click on button to Select database to merge

![merge - merge form](https://user-images.githubusercontent.com/32430299/89145155-75615800-d582-11ea-9fc3-a0a75b305337.jpg)<br><br>

4. You will see a list of target areas that are saved in the selected database. You will see some statistics on the target areas.

![merge - source database](https://user-images.githubusercontent.com/32430299/89145153-74302b00-d582-11ea-97c3-c90986eecda0.jpg)<br><br>

5. Check one target area. Then click on the Merge to destination button.

6. You will see the statistics of the destination target area. Compare statistics of source and destination to verify.

![merge - merge source to destination form](https://user-images.githubusercontent.com/32430299/89145151-71353a80-d582-11ea-8d98-8d86a01032d7.jpg)<br><br>

7.If possible conflicts on reference numbers are detected, click on the View conflicts button to see a graph that shows what range of numbers are conflicting. If the source target area is a copy of the destination target area, then these are overlaps and are not conflicts. Overlaps are expected and is not a problem. However, if the source database is not a copy, then it is very possible that you will have different samplings with the same reference number. The solution is to make the source reference numbers bigger in order to prevent conflicts. 

![merge - conflcts](https://user-images.githubusercontent.com/32430299/89151083-aba6d380-d592-11ea-9ab2-af815e8f4f08.jpg)<br><br>

7. If you click on the View results button, you will see a graph that compares the number of records between source and destination target areas. Since we have not merged yet, the values for Destination after (orange bars) are all zeros - hence are not visible in the graph

![merge-results before](https://user-images.githubusercontent.com/32430299/89151086-aea1c400-d592-11ea-8949-de079de708d3.jpg)<br><br>

8. To start merging, check the Confirmation box then click the Merge button.

9. After a short while, you will see a message telling you that the merging was finished.

![merge - finished](https://user-images.githubusercontent.com/32430299/89151377-68009980-d593-11ea-90d9-5b59e64c90e1.jpg)<br><br>

10. If you click again on the View results button, you will see an updated graph of record counts. From this graph, the ideal result should show that counts for Destination after and Source should be the same.

![merge-results after](https://user-images.githubusercontent.com/32430299/89151462-9da58280-d593-11ea-8b74-6ea84f101a54.jpg)<br><br>

11. You can also view the numerical data that is used to make the graphs. When you click on the Export results button, you can save the results either as a csv or a txt file. You can open a csv file in excel.

![merge-export results](https://user-images.githubusercontent.com/32430299/89168697-ce93b080-d5af-11ea-9b51-85cb2f2e4bd6.jpg)