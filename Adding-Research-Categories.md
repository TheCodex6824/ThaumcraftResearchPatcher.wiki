Research categories are added in the single `categories.json` file in the `config/tcresearchpatcher` folder. When updating this file, the game must be restarted to see the new contents.
## Format ##
```
[
    {
        "key": "CATEGORY_KEY",
        "requirement": "FIRSTSTEPS",
        "aspects": {
            "aqua": 10,
            "ignis": 15
        },
        "icon": "minecraft:textures/items/apple.png",
        "background": "thaumcraft:textures/gui/gui_research_back_7.jpg",
        "backgroundOverlay": "thaumcraft:textures/gui/gui_research_back_over.png"
    }
]
```
`key`: The unique key for this research category. It does not have to be in all caps, that is just a convention.

`requirement`: The research key of the research that has to be completed before being able to enter this category. If you don't have any special requirements for when the category should appear, `FIRSTSTEPS` is not a bad pick.

`aspects`: An optional list of aspects that contribute towards observation points in this research category, and how much they contribute. The aspects of scanned objects are compared to the "formula" in this list to determine how much progress to give in each research category. If you do not plan on using your category for actual observation/theory requirements, this can be empty.

`icon`: The resource path to the icon of the research category. Take note of the file extension's presence, as Thaumcraft requires it to be there.

`background`: The resource path to the background image to use in the Thaumonomicon. Thaumcraft has some included images you can use as `thaumcraft:textures/gui/gui_research_back_[1-7].jpg`.

`backgroundOverlay`: The resource path to the background overlay image to use in the Thaumonomicon. Thaumcraft includes one image, `thaumcraft:textures/gui/gui_research_back_over.png`, that you can use.