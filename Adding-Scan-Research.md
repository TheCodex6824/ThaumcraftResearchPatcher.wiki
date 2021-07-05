As with normal entries, scan entries are defined in JSON. However, they are loaded from a different location, `config/tcresearchpatcher/scans`, and have a custom format. Currently, the game must be restarted to apply changes made to these files.
## Format ##
All scan types share some common data, with each type then having its own set of properties that can be applied:
```
[
    {
        "key": "!ResearchKey",
        "type": "thaumcraft:block",
        "object": {...}
    }
]
```
`key`: The research key this object will grant after being scanned.

`type`: The type of object to be scanned. Built-in types appear below.

`object`: Type-specific properties that define the object to be scanned.

## Scan Types ##
### Block ###
Type: `thaumcraft:block`

Object Properties:
* `name`: The identifier of the block. Required.
* `state`: The blockstate that will be required to scan. Optional. Can be defined as a Minecraft blockstate string or a JSON object.

Examples:
```
[
    {
	"key": "!Grass",
	"type": "thaumcraft:block",
	"object": "minecraft:grass"
    },
    {
	"key": "!GrownBeetroot",
	"type": "thaumcraft:block",
	"object": {
	    "name": "minecraft:beetroots",
	    "state": "[age=3]"
	}
    },
    {
	"key": "!GrownPotatoes",
	"type": "thaumcraft:block",
	"object": {
	    "name": "minecraft:potatoes",
	    "state": {
	        "age": 7	
	    }
	}
    }
]
```

Notice that a string can be provided as the `object` if a blockstate is not needed. The `name` can be used in this way for all built-in scan types.

### Item ###
Type: `thaumcraft:item`

Object Properties:
* `name`: The identifier of the item. Required.
* `meta`: The metadata (or damage value) of the item. Optional. Defaults to allowing any metadata value.

Examples:
```
[
    {
	"key": "!Coal",
	"type": "thaumcraft:item",
	"object": "minecraft:coal"
    },
    {
	"key": "!DamagedIronHoe",
	"type": "thaumcraft:item",
	"object": {
	    "name": "minecraft:iron_hoe",
	    "meta": 1
	}
    }
]
```
### Item (Extended) ###
Type: `tcresearchpatcher:item_extended`

This is a variant of the `Item` type that supports comparing item NBT and capabilities. All of the object properties of the `Item` type are supported, in addition to:
* `nbt`: The item NBT values that will be matched on the item. Optional. Can be specified as a Minecraft NBT string or a JSON object. Defaults to ignoring NBT.
* `caps`: The capability NBT that will be compared to the stack. All capabilities present in this list must match in the stack. Note that this is only able to compare persistent capabilities that are saved to NBT. Optional, defaults to ignoring capabilities.

Examples (the second scan entry requires Thaumic Augmentation):
```
[
    {
	"key": "!NamedDiamond",
	"type": "tcresearchpatcher:item_extended",
	"object": {
	    "name": "minecraft:diamond",
	    "nbt": "{display:{Name:\"Cool Diamond\"}}"
	}
    },
    {
	"key": "!FullConductor",
	"type": "tcresearchpatcher:item_extended",
	"object": {
	    "name": "thaumicaugmentation:augment_caster_rift_energy_storage",
	    "caps": "{Parent:{energy:{energy:300L}}}"
	}
    }
]
```
### Entity ###
Type: `thaumcraft:entity`

Object Properties:
* `name`: The identifier of the entity. Required.
* `inherit`: Specifies whether subclasses of the entity specified will be allowed. This can be useful if mods add variants of mobs that should not count for research. Optional, defaults to allowing subclasses.
* `nbt`: The NBT values that will be matched on the entity. Optional. Can be specified as a Minecraft NBT string or a JSON object. Defaults to ignoring NBT.

Examples:
```
[
    {
	"key": "!Creeper",
	"type": "thaumcraft:entity",
	"object": "minecraft:creeper"
    },
    {
	"key": "!Skele",
	"type": "thaumcraft:entity",
	"object": {
	    "name": "minecraft:skeleton",
	    "inherit": false
	}
    },
    {
	"key": "!ShearedSnowman",
	"type": "thaumcraft:entity",
	"object": {
   	    "name": "minecraft:snowman",
	    "nbt": "{Pumpkin:0b}"
	}
    }
]
```
## Full Example ##
This example adds a scan key, `!FullVisBattery`, that is given when scanning a fully charged Vis Battery block in the world. It also adds a research entry to the `BASICS` tab with two stages. The first stage requires `!FullVisBattery` to complete, and the second just displays text.
### config/tcresearchpatcher/scans/example_scan.json ###
```
[
    {
	"key": "!FullVisBattery",
	"type": "thaumcraft:block",
	"object": {
	    "name": "thaumcraft:vis_battery",
	    "state": "[charge=10]"
	}
    }
]
```
### config/tcresearchpatcher/entries/example_scan_entry.json ###
```
[
    {
	"key": "SCAN_EXAMPLE_ENTRY",
	"name": "Scan Example Entry",
	"icons": [
	    "thaumcraft:vis_battery"
	],
	"category": "BASICS",
	"location": [
	    5,
	    5
	],
	"stages": [
	    {
		"text": "Scan a fully charged Vis Battery to complete this research",
		"required_research": [
		    "!FullVisBattery"
		]
	    },
	    {
		"text": "You did it"
	    }
	]	
    }	
]
```