In order to show the data in the Forge viewer you need an extension.
It shows the selected object name and the matching data from the external source

First we need to get the selection:
`var t = this.viewer.getSelection();`

`var instanceTree = this.viewer.model.getData().instanceTree;`
`var rootId = instanceTree.getRootId();`
`var theOneWeWant=-1;`
`instanceTree.enumNodeChildren(rootId, function(childId) `
`	{`
`	instanceTree.enumNodeChildren(childId, function(childId2)`
`	{`
`		if (childId2==t[0])`
`		{`
`			theOneWeWant=childId;`
`		}`
`	})`
`});`
	

`this.viewer.getProperties(theOneWeWant,nhdatasuccess,nhdatafailed);`

`nhdatasuccess = function(data)`

`{`

`	 var domElem2 = document.getElementById('nhdata');`

`	 domElem2.innerText = "success";`

`	 var domElem = document.getElementById('MySelectionValue');`

`	 var v2=data.name.slice(0,-36)+" [uuid="+data.name.slice(-32)+"]";`

`	 domElem.innerText = v2;		 `

`}`


`nhdatafailed = function(data)`

`{`

`	var domElem = document.getElementById('MySelectionValue');`

`	domElem.innerText = "empty selection";	`

`}`