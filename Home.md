![Drying rack in action](https://cdn.modrinth.com/data/cached_images/faaeabbe9a31b663637a5777b5186588eaf70c9a.gif)
# Welcome to the Rack It Up Wiki!
The mod is fairly straightforward yet flexible as certain behaviours can be configured, but first, the basic premise:
## 1. What does this mod do? 
This mod adds a couple of new food items as well as a single block - the drying rack - which allows players to hang up items; if the item has an associated drying recipe, it will turn into the specified result item after the amount of time specified in the recipe - if not, the item will just keep hanging there.

![Food](https://cdn.modrinth.com/data/m4kq8qPA/images/21ea035e6c3e4595386b261e18234421fb886966.png)

### Crafting
The drying rack can be crafted with 3 slabs (of any kind) arranged horizontally:

![Crafting](https://cdn.modrinth.com/data/m4kq8qPA/images/cf1235aef85412434df8ae908a39a93735c2430d.gif)

### Use
To begin the drying process, right-click the drying rack while holding the ingredient item in your hand.

![Drying in JEI](https://cdn.modrinth.com/data/m4kq8qPA/images/f19db8b1cf4389cf4e99ca4bfcc44ef18cf1d490.png)

By default, placing a lit campfire underneath the drying rack will make the item dry twice as fast.

You can turn on weather interactions in the config to make it so that rainfall will slowly undo progress for each tick the drying rack is exposed to rain
## 2. Adding recipes
You can add your own drying recipes via datapacks, just add your recipe.json to your_pack/data/rackitup/recipes/

**Example JSON:**
```json
{
  "type": "rackitup:drying",
  "ingredient": {
    "item": "minecraft:rotten_flesh"
  },
  "result": {
    "item": "rackitup:monster_jerky",
    "count": 1
  },
  "time": 12000
}
```
