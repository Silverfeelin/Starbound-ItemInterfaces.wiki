This page will go over the steps necessary to set up an item interface in the form of a new mod.

* [Setting up the Interface](#interface)
* [Setting up the Item](#item)

## Interface

Interfaces utilizing this mod are set up the same way as any other interface. In this section we'll only copy an empty template interface. This guide will not help you set up the contents of your interface (eg. adding your own widgets).

* Copy one of the two sample interfaces found in `/interface/sampleItemInterfaces/`.
 * The files you have to copy are one configuration file (`.json`), and the matching script file (`.lua`).
 * The location of both files does not matter, though it is recommended to keep them together.
* In your new interface configuration, update the script path (near the bottom).
 * EG. If your new script file is located at `/mods/yourMod/interface/itemInterface.lua`, your script path should be "`/interface/itemInterface.lua`".
 * The script also works like with any other scripted interface; engine callbacks such as `init` and `update` work fine, but in the case of ScriptPanes, your own defined callbacks will also work.  
The only noteworthy difference is the source entity. On objects with interfaces, this refers to the object interacted with. Here, this refers to the player.
* Set up your interface like you would set up any other interface. I suggest looking at the assets or interface mods if you're not quite sure what to do.
 * Custom images are supported, since the interface is only loaded locally.

### Fetching Activated Item

In your interface script, you can read the item descriptor of the item used to open the interface. This works for both a `ScriptPane` and `ScriptConsole` interface. However, the methods differ, and these are described below.

#### ScriptPane

ScriptPanes have access to the `widget` table. The item descriptor is stored in the data of the invisible and unused widget `activatedItem`, meaning you can access the data using the below function call.

```lua
widget.getData("activatedItem")
```

#### ScriptConsole

ScriptConsoles do not have access to the `widget` table, but instead we can still read the full interface configuration with `config.getParameter`. The below function call will give you the item descriptor.

```lua
config.getParameter("gui.activatedItem.data")
```

## Item

With a valid interface, you'll still need an item to open the interface. For that, use the below format. You can also copy and edit one of the two `spawnitem` templates, found by opening the text files in `/interface/sampleItemInterfaces/`.

How you want to give users the item, is up to you. You can, for example, also set up a recipe.

```json
{
  "name": "fossilbrushbeginner",
  "count": 1,
  "parameters": {
    "shortdescription": "My Interface Item",
    "description": "Firing this will open my custom item interface.",
    "itemInterface": "/path/to/itemInterface.json",
    "itemInterfaceType": "ScriptPane"
  }
}
```

#### name
Must be `fossilbrushbeginner`. This item has a script attached that will allow you to open the interface by activating the item.

#### itemInterface
Asset path to the interface configuration, created earlier.

#### itemInterfaceType
`ScriptPane` or `ScriptConsole`.