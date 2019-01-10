filename: edit_data_3dsmax.py

***
UI:  
![](https://github.com/autodesk-nicolas-holst/forge-3dsmax-poc/blob/master/screenshots/editdata.png)

To see data attached to an object:
* click on Select
* 3ds Max waits for you to pick an object in the scene
* it display the object name at the top
* data for the object is read in
* it populates the list with the data and set the status to "from file"

To add data to the object:
* enter the data in the field at the bottom
* click on Add
* this adds the data to the external data store
* adds an item in the list with the time stamp and the new data, the status is set to new

To delete data from the object:
* select the line you want to delete
* hit Delete Selected
* a line with deleted is added to the external data store (local file and web)

Background for the external data store (local file and web):
* every operation adds a line to the file 
* when the data is read back in only the latest line for the timestamp and data combination is used
* if the last line is flagged as deleted it is omitted