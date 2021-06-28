_It is recommended to read [Patching Existing Research Entries](https://github.com/TheCodex6824/ThaumcraftResearchPatcher/wiki/Patching-Existing-Research-Entries) before continuing._

## Removing Research Entries ##
To delete an individual research entry, add a `remove` patch that deletes the research key:
```
[
    {
        "key": "DELETE_ME",
	"ops": [
            {
	        "op": "remove",
		"path": "key"
	    }
	]
    }
]
```
## Removing Research Categories ##
To remove a category, simply either move or delete all research in that category. Thaumcraft Research Patcher will automatically remove empty categories after everything is loaded.