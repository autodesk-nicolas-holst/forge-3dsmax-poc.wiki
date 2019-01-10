Filename: cloud_3dsmax.py

***

UI:  
![](https://github.com/autodesk-nicolas-holst/forge-3dsmax-poc/blob/master/screenshots/opensavefromthecloud.png)

Add a file to the Forge OSS:
* type in a description
* hit Upload
* the file is saved as ?
* user properties for the name (original_name) and uuid (with a new uuid) are added if not already present
* object name gets the uuid appended
* gets uploaded to OSS
* it now gets added to the list
* and the object name gets restored using the original_name user property

Delete a file from Forge OSS:
* select the item in the list
* hit Delete Selected
* the file gets removed from OSS
* the entry gets removed from the list

Open a file from Forge OSS in 3ds Max:
* select the item in the list
* hit Open Selected in 3ds Max
* that downloads the file to "d:/d/forge2018/temp.max and opens it
* object names are restored to the value of the original_name user property

Open a file from Forge OSS in a web browser
* select the item in the list
* hit Open Selected in Webbrowser
* if necessary the file gets converted for the forge viewer (tends to take at least 20 seconds, every five seconds a progress message is printed)
* a web page with the appropriate access token is created (d:/d/forge2018/forge_viewer.html)
* and opened in the default web browser