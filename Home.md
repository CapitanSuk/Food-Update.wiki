Welcome to the Food Update wiki!<br>
Here you will learn how to change the food balance and create your own addon for the datapack.

Information about new effects of food in Food Update is on [another page](https://github.com/CapitanSuk/Food-Update/wiki/List-of-FU_IDs).

# Basics. Presets
Presets are a key element of Food Update 2.0 They determine what effects player will gain or lose from eating food. Each preset is written in a function file (`.mcfunction`) and looks something like this:<br>
`data merge storage food_update:effects {\`<br>
`\`<br>
`Apple:[\`<br>
`{id:"regeneration",duration:8,amplifier:1}],\`<br>
`\`<br>
`Honey_Bottle:[\`<br>
`{id:"haste",duration:120},\`<br>
`{clear:"wither"}]\`<br>
`\`<br>
`}`<br>
> The `\` character is used to break lines without breaking commands. This will greatly improve a readability of the preset, since a preset is essentially one huge command.<br>
Be careful: spaces, missing commas, and extra brackets will cause errors when loading your preset

This example illustrates the format of presets

|Example|Syntax|Description|
|---|---|---|
|`data merge storage food_update:effects {`||A data merge command that you **should not change**. "{" opens data for merging|
|`Apple:[`|`<FU_ID>:[`|A "FU_ID" referenced by the datapack to determine what effects to apply after player consumes an item. "[" opens the list of effects.<br><br> In the default datapack, FU_ID corresponds to a Camel_Snake_Case item identifier entry. For example, minecraft:apple becomes Apple, and minecraft:cooked_beef (a steak) becomes Cooked_Beef. The only exception: Water_Bottle|
|`{id:"regeneration",duration:8,amplifier:1}],`|`{id:"<effect ID>",duration:<effect duration>,amplifier:<effect amplifier>}],`|An only effect for this FU_ID. All data you enter here is used for the "/effect give" command. "]" closes the list of effects. **Note that there is a comma at the end, as the FU_ID list continues**.<br><br> You can find the [effect IDs](https://minecraft.wiki/w/Effect#Descriptions) and learn about the [/effect command](https://minecraft.wiki/w/Commands/effect#Syntax) on the Minecraft Wiki. Please note that some effects use duration in ticks rather than seconds|
|`Honey_Bottle:[`|`<FU_ID>:[`|Next FU_ID|
|`{id:"haste",duration:120},`|`{id:"<effect ID>",duration:<effect duration>},`|A first effect for this FU_ID. In the absence of an amplifier, the gain is zero. **Note that the list of effects continues, so there is no square bracket at the end**|
|`{clear:"wither"}]`|`{clear:"<effect ID>"}]`|A second effect for this FU_ID. In this case, the "/effect clear" command is used, as reflected in the syntax. **Note that there is no comma at the end, as this is the last FU_ID in the list**|
|`}`||End of the data|

Knowing this structure, you can create your own presets or modify existing ones to suit your needs. Food Update supports up to 255 effects per FU_ID, but this doesn't mean you have to use the full limit :)

Since the datapack uses the `/effect` command to give and clear effects, it supports non-vanilla effects.

<a name="presets_loading"></a>
## Preset loading
Each time the datapack is loaded, it will load all available presets. A preset will not affect FU_IDs that are not specified in it, but will completely overwrite effects for FU_IDs that are included in it. This can cause preset conflicts. For a more controlled result, Food Update uses the following loading order:
* current default preset
* old default presets (if applied)
* `#food_update:preset` tag
* `#food_update:preset_forced` tag
* draft preset

### Default presets
By default, the datapack only loads a preset from the file `data/food_update/function/preset.mcfunction`. However, it can also load some presets located in the `.../function/preset` folder, namely `draft.mcfunction` and old default presets if they were moved from the `.../function/preset/old` folder.

The datapack loads the old presets in order from newest to oldest.

<a name="custom_presets"></a> 
### Custom presets
After loading the default presets (except for the draft), the datapack loads custom presets included in the `#food_update:preset` and `#food_update:preset_forced` tags. It's recommended to place custom presets in the `data/food_update/function/preset` folder. For convenience, you can use the `draft.mcfunction` file when creating a preset and rename it later. Please give presets unique names to avoid unnecessary conflicts.

To add your preset to the load queue, open the `data/food_update/tags/function/preset.json` file and write the preset name to the comma-separated list, so it looks like `{"values": [...,"food_update:preset/<your preset name without .mcfunction>"]}`.
> Note that to add a preset to versions before 1.21, all the above steps must be performed in `functions` folders, not `function` ones. For compatibility with all versions, the files must be duplicated in both folder types

If you have multiple presets that partially conflict with each other, you can add a preferred one to the `#food_update:preset_forced` tag. In other cases, using this tag is not recommended.

## Debugging
While working on a preset, you may need to make edits on the fly using the `/data` command. To disable automatic preset loading, enable debug mode with the command `/function food_update:debug/on`. Also, when debug mode is enabled, a message is sent to the chat each time an effect is applied to a player, helping you spot issues. To turn off debug mode, use the command `/function food_update:debug/off`.

# Creating an addon
Once you've created a preset, you might want to share it, quickly add it to new worlds, and easily disable it when needed. To do this, you'll need to move the preset to a separate datapack.

If you've ever created datapacks, you'll find creating an addon for Food Update fairly straightforward. But even if this is your first time, everything should go smoothly if you follow the instructions below:
1. Create a new folder in any convenient location (for example, on your desktop) and give it a name — this will be the name of your addon.
2. Create a `pack.mcmeta` file inside the folder or copy this file from the Food Update datapack. In the first case, you'll have to fill out the file yourself, which [this Minecraft Wiki page](https://minecraft.wiki/w/Pack.mcmeta) can help with. In the second case, you'll only need to change the description.
3. Inside your datapack folder, create folders so that they form the path `data/food_update/function/preset`.
4. Move your preset to the `preset` folder or create a new file `<preset name>.mcfunction` and write the new preset in it. If you used a draft preset to create your own, make sure to rename your preset and delete the draft from the main datapack.
5. Create a `tags` folder inside the `data/food_update` folder, and inside the `tags` folder, create a `function` folder.
6. Copy `preset.json` and `preset_forced.json` files to the `data/food_update/tags/function` folder from the same folder in the Food Update datapack. If you haven't already, add your preset to the `preset.json` file as described [above](#custom_presets). Check that the tag files in the main datapack don't contain presets that you've moved to a separate datapack. Also check that the tag files in your datapack don't contain presets that you haven't added to it. Having "non-existent" functions in tags can cause errors.

If you downloaded Food Update from official sources, it will already include a template for creating an addon, including the `pack.mcmeta` file, all the necessary folders, and tag files.

> Obviously, if you're making an addon for versions below 1.21, `functions` folders are created instead of `function` ones. If you want compatibility with all versions, after the steps above, copy the contents of the `function` folders to the `functions` folders

Done! Test your datapack by adding it to any world with Food Update enabled and entering the world (or using the `/reload` command). If the instructions were clear and you followed everything correctly, your preset should overwrite the default one.

You can disable and enable addons using the `/datapack disable` and `/datapack enable` commands. In a world without commands, you can remove an addon by deleting it from a `datapacks` folder, but you will have to re-enter the world to apply the changes.

# Advanced datapacking. Creating new FU_IDs
If you want to:
* add extra effects from drinking potions, ominous bottles, or add unique effects from each type of suspicious stew
* add unique effects to food with `custom_model_data`
* change the balance of food from mods (idk why you would want to do this via datapack instead of code, but you can)

then you will have to create new FU_IDs and possibly change the existing ones.

When creating a preset file, you can use any words as FU_IDs, and they will be written to the storage. However, for the datapack to reference them, you need to create an advancement and a function for each new FU_ID.
> It is recommended to name advancements and functions the same as FU_IDs associated with them. As example, for the `Sesame_Bun` FU_ID, use the `sesame_bun.json` and `sesame_bun.mcfunction` files. Keep in mind that advancement and function names should not contain capital letters. In general, you should avoid capital letters, spaces, and special characters in any file and folder names

## Creating an advancement
The adavancement is required for the game to react to a player's food consumption and trigger a chain of functions. First, navigate to your addon's `data/food_update` folder and create an `advancement` folder (or `advancements` for versions below 1.21). If you want, you can create another folder inside the `advancement` folder to conveniently group your advancements, and name it whatever you like. I apologize if I am explaining things that are too obvious.

Next, you need to create an advancement file. Since this is a complex topic, if you don't know how to create advancements, check out [this Minecraft Wiki page](https://minecraft.wiki/w/Advancement_definition#File_format) and use [the _misode's_ advancement generator](https://misode.github.io/advancement/) — that's my personal recommendation. Only general points will be described here:
* do not add `display` to the advancement
* in `parent` set `food_update:root`. That way, if something goes wrong, Food Update will automatically revoke your advancement when a player eat something else
* in `criteria`, create a criterion with the `minecraft:cosume_item` trigger and specify item that should give effects when consumed. You can specify additional criteria if necessary
* you don't have to add `requirements` if all criteria must be met at once
* in `rewards` set the function `food_update:advancement/<your FU_ID function name without .mcfunction>`

Even though the advancement is ready, it's best to test it on a fully assembled addon. If this is your first datapack, it may take some time to get to grips with the advancement. However, creating an advancement is the most important step when creating an addon with a new FU_ID.

### Overlays
The item format has changed in version 1.20.5. If you use data more complex than item IDs, advancements from 1.20.2-1.20.4 will likely be incompatible with 1.20.5-1.20.6. To resolve this, you will need to create an overlay for the datapack format `41`, as is done in the main Food Update datapack, and place advancements in the 1.21+ format there. Depending on your criteria, you may need to create additional overlays.

### Alternative methods
Before version 1.20.5, player cake consumption couldn't be tracked through advancements, so scoreboards were used instead. However, scoreboards require regular value checks via function. For this purpose, Food Update includes a 3-tick timer that can be connected to any function by adding this function to the `#food_update:timer` tag. In versions 1.20.5 and higher the timer is cut for optimization.

## Creating a FU_ID function
Navigate to your addon's `data/food_update/function` folder and create an `advancement` folder. Inside this new folder, create an `.mcfunction` file. The advancement created earlier must reference to it. Add just one of the lines to the file, depending on your goals:<br>
|Function|Application|
|---|---|
|`function food_update:main/ate_food {FU_ID:"<FU_ID>"}`|Giving effects for consuming items specified in the advancement. Primarily for items with `custom_model_data` or `custom_data`, but if you only specified the item ID, effects will be given for any item with the same ID|
|`function food_update:main/custom_data_filter {FU_ID:"<FU_ID>"}`|Giving effects for consuming items without `custom_model_data` and `custom_data` (consuming default items)|
> Please note that the name of _this_ `advancement` folder remains the same regardless of the game version

When the advancement is awarded, it will run this FU_ID function, which in turn will start the mechanisms built into Food Update. All you need to make sure is that you have specified the FU_ID correctly in this function and in your preset.

# Troubleshooting
Your preset/addon isn't works and you don't know why? You can take a few steps to fix the problem. While in a world with Food Update and your addon:
1. Use the `/datapack list` command to make sure that the datapacks enabled.
2. Use the `/function food_update:preset/draft` command to check that you don't have the draft preset. Otherwise, make sure it doesn't overlap your preset.
3. Use the `/function food_update:debug/off` command, then use the `/reload` command and check your preset/addon again.
4. Use the `/function food_update:preset/<your preset name>` command to check that preset isn't broken. If the preset doesn't appear for auto-completion, open the function file and check for extra/missing characters, including `\`.
5. Use the `/function #food_update:preset` command to check that the tag works fine. If the tag doesn't appear for auto-completion or you don't see your preset in the list of completed functions, check your tag file.
6. **If the addon uses custom FU_IDs**, use the `/function food_update:advancement/<FU_ID function name>` command to check that these functions work. If the function doesn't appear for auto-completion, you most likely accidentally deleted a character in it. If the function appear and you do not get expected effects after using the command, check that the FU_ID is specified correctly in the file, and the effects for this FU_ID are specified correctly in the preset.
7. Use the `/advancement revoke @s from food_update:root` command to make sure you didn't get all the advancements due to a bug. If the command has revoked 40+ default advancements from you, please report the issue on GitHub.
    1. **If the addon uses custom FU_IDs** and the command only revoked a few advancements, check each item you're seeing issues with. To do this, consume the item and then use the `/advancement revoke @s only food_update:<FU_ID advancement name>` command. If the advancement doesn't appear for auto-completion, open the advancement file and check for extra/missing characters or other critical errors. If the advancement appeared and was revoked after using the command, check `reward` in the advancement file.
> 7. i. If the advancement is located in a subfolder of the `advancement`/`advancements` folder, you must specify all subfolders in the path to the file so it looks like `/advancement revoke @s only food_update:<subfolder>/<subsubfoled>/.../<FU_ID advancement name>`

If you still can't fix the issue, I'll try to help you on the [Discord server](https://discord.gg/YVnyZegeZD).