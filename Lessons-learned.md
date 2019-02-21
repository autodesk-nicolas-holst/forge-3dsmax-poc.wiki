Qt table items don't like numbers, they want strings:
* populating the size in the table failed, even though I was getting the value from the bucket json it would always be blank
* converting the value to a string using str() resolved this

If you want to convert file using the data translation api you have to give it the right extension:
* as I was uploading the files to OSS I didn't use the filename of the scene files, but just build the object name on the fly from timestamp and comment
* that works fine to upload and download to and from OSS
* it however always failed to convert my .max scenes
* once I added ".max" to the object name all started to work as expected

There are two python API's for 3ds Max: MaxPlus and pymxs:
* I couldn't find how to load and save .max file in MaxPlus so ended up using MaxPlus.Core.EvalMAXScript(), that works but is a bit ugly
* to find what i was looking for I used the following python code:  
`for element in dir(pymxs.runtime): print element`  
* thanks Denis!

When creating a viewer token you shouldn't include the "Bearer: " part
* When you want to use the Forge viewer you're supposed to create a new token, that didn't seem to work as I used a bit of code that automatically prefixed it with "Bearer: "
* it took a while to figure that one out...

If a model has already been converted you don't get a 200 as a result, instead you get a 201:
* initially I was failing that as I only checked for 200 a success (up to now that worked as expected)
* it also took a while to hit the issue as I'd upload a new file and then try to view it, once I was done I deleted the file before the next round of testing...
* took a while to spot this in the documentation

Making changes to the Forge extension:
When reloading the page in the web browser use Shift-F5 if you also want it to reload the extension js files

Totally random crashes on lines where you print stuff:
Don't print stuff... seems that if this happens from the wrong thread it makes 3ds Max rather unhappy.