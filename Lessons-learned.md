Qt table items don't like numbers, they want strings:
* populating the size in the table failed, even though I was getting the value from the bucket json it would always be blank
* converting the value to a string using str() resolved this

If you want to convert file using the data translation api you have to give it the right extension:
* as I was uploading the files to OSS I didn't use the filename of the scene files, but just build the object name on the fly from timestamp and comment
* that works fine to upload and download to and from OSS
* it however always failed to convert my .max scenes
* once I added ".max" to the object name all started to work as expected

There are two python API\s for 3ds Max: MaxPlus and pymxs:
* I couldn't find how to load and save .max file in MaxPlus so ended up using MaxPlus.Core.EvalMAXScript(), that works but is a bit ugly
* to find what i was looking for I used the following python code:  
`for element in dir(pymxs.runtime):`  
    `   print element`  
* thanks Denis!