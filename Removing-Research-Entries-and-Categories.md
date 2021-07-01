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
To remove a category, add that category's key to the `config/tcresearchpatcher.cfg` file, under the `CategoriesToRemove` entry:
```
S:CategoriesToRemove <
    DELETE_CATEGORY
>
```