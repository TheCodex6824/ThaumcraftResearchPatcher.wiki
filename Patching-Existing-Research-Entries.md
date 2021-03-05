Research patches are also defined in JSON, and placed in the `config/tcresearchpatcher/patches` folder. They work by specifying changes to make to the original research JSON before loading by Thaumcraft. When executing `/tc reload`, these patches will be updated and applied as normal.

## Format ##
Research patches use the [JSON Patch](http://jsonpatch.com/) format for describing changes to research:
```
[
    {
        "key": "FIRSTSTEPS",
        "ops": [
            {
                "op": "<your op here>",
                "path": "path/to/val",
                ...
            }
        ]
    }
]
```

`key`: The research key of the research to modify.

`ops`: A list of JSON Patch operations to apply to the research JSON. They are evaluated in the order they are placed in the array.

### JSON Pointers ###
All operations have a `path` operand (and possibly another operand) that are string values called JSON Pointers. These specify a unique position in the JSON tree. Object and array boundaries are separated by `/`, with `-` being a special value that signifies the end of an array. In the event a literal `~` or `/` needs to be entered, you can use ~0 and ~1, respectively.

### Patch Operations ###
`add`: Adds a value to a JSON object or array. The object or array to be added to must already exist.
```
{
    "op": "add",
    "path": "stages/2/recipes/-",
    "value": "minecraft:chest"
}
```

`copy`: Copies a value from `from` to `path`.
```
{
    "op": "copy",
    "from": "stages/2/recipes/3",
    "path": "stages/2/recipes/-"
}
```

`remove`: Removes a value from a JSON object or array.
```
{
    "op": "remove",
    "path": "stages/2/recipes/3"
}
```

`replace`: Replaces an existing value.
```
{
    "op": "replace",
    "path": "stages/2/text",
    "value": "This is some different text to show that the replace op is working"
}
```

`move`: Moves a value from `from` to `path`.
```
{
    "op": "move",
    "from": "stages/2/recipes/0",
    "path": "stages/2/recipes/-"
}
```

`test`: Determines if the existing value at `path` is equal to `value`. If they are not, the **entire patch (everything else in the same `ops` object, even if they occurred before the test operation)** is discarded.
```
{
    "op": "test",
    "path": "stages/2/text",
    "value": "research.FIRSTSTEPS.stage.3"
}
```