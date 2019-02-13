In order to show the data in the Forge viewer you need an extension.
It shows the selected object name and the matching data from the external source

First we need to get the selection:
```
var t = this.viewer.getSelection();
```

Then we loop through the model tree, starting with the root. For all children we get their children and if the current child is the one we just selected in the UI we store the parent. There must be a better way...
```
var instanceTree = this.viewer.model.getData().instanceTree;
var rootId = instanceTree.getRootId();
var theOneWeWant=-1;
instanceTree.enumNodeChildren(rootId, function(childId) 
	{
	instanceTree.enumNodeChildren(childId, function(childId2)
	{
		if (childId2==t[0])
		{
			theOneWeWant=childId;
		}
	})
});
this.viewer.getProperties(theOneWeWant,nhdatasuccess,nhdatafailed);
```

This is the success callback for getProperties(), it strips off the UUID from the name and shows that in the extension's MySelectionValue element, using the UUID it requests the info from the external data source and also shows that.
```
nhdatasuccess = function(data)
{
	 var domElem = document.getElementById('MySelectionValue');
	 var v2=data.name.slice(0,-36)+" [uuid="+data.name.slice(-32)+"]";
	 domElem.innerText = v2;

 	 var req=new XMLHttpRequest();
	 req.addEventListener("load",nhrequest);
	 req.open("GET","http://localhost:81/get_data.php?uuid="+uuid);
	 req.send();
}
```

And the failed callback, which just tells the user that there isn't anything selected.
```
nhdatafailed = function(data)`
{`
	var domElem = document.getElementById('MySelectionValue');
	domElem.innerText = "empty selection";
}
```

The request listener appends whatever it receives to the inner html of the element used to display the info.
```
function nhrequest()
{
	 var domElem = document.getElementById('MySelectionValue');
	 
	 domElem.innerText += this.responseText;
}
```