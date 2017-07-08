This page will go over the steps necessary to set up an item interface in the form of a new mod.

* [Setting up the Interface](#interface)
* [Setting up the Item](#item)

## Interface

Interfaces utilizing this mod are set up the same way as any other interface. In this section we'll only copy an empty template interface. This guide will not help you set up the contents of your interface (I.e. adding your own widgets).

* Copy one of the two sample interfaces found in `/interface/sampleItemInterfaces/`.
  * The files you have to copy are one configuration file (`.json`), and the matching script file (`.lua`).
  * The location of both files does not matter, though it is recommended to keep them together.
* In your new interface configuration, update the script path (near the bottom).
  * If your new script file is located at `/mods/yourMod/interface/itemInterface.lua`, your script path should be "`/interface/itemInterface.lua`".
* Set up your interface like you would set up any other interface. I suggest looking at the assets or interface mods if you're not quite sure what to do.
  * Custom images are supported and will even work on servers without causing issues, since the interface is only loaded locally.

### Fetching Activated Item

In your interface script, you can read the item descriptor of the item used to open the interface. The way to read this data in a `ScriptPane` interface is described below.

ScriptPanes have access to the `widget` table. The item descriptor is stored in the data of the invisible and unused widget `activatedItem`, meaning you can access the data using the below function call.

```lua
widget.getData("activatedItem")
```

If you don't have access to the widget functions for some reason, you can also obtain the data by using the `config.getParameter` function. The below function call will give you the item descriptor.

```lua
config.getParameter("gui.activatedItem.data")
```

## Item

With a valid interface, you'll still need an item to open the interface. For that, use the below format. You can also copy and edit the template, found by opening `/interface/sampleItemInterfaces/`.

How you want to give users your item is up to you. You can make the item available through a recipe, monster drop, shop or a simple `/spawnitem` command.

```json
{
  "name": "fossilbrushbeginner",
  "count": 1,
  "parameters": {
    "shortdescription": "My Interface Item",
    "description": "Firing this will open my custom item interface.",
    "itemInterface": {
      "path": "/path/to/itemInterface.json",
      "type": "ScriptPane",
      "holding": false,
      "shift": false,
      "primary": true,
      "alt": false
    }
  }
}
```

As you can see, the parameters are contained in the `itemInterface` table. The below table describes the supported parameters for this table.

> Note for versions older than 1.3.1: The old parameters will still work, but please consider updating to this format.

| Parameter | Description |
| --- | --- |
| `path` | Asset path to the interface configuration file. |
| `type` | Usually `ScriptPane`. You might be able to use this library for other interface types as well, such as `OpenTeleportDialog`. |
| `holding` | *Optional. Defaults to `true`.*<br>Determines whether the item will show up as being held. |
| `shift` | *Optional.*<br>Determines whether the `shift` (walking) key should be held down to open the interface. If omitted, this value is not checked when opening the interface. |
| `primary` | *Optional*<br>Determines whether primary fire can open the interface.<br>The next table describes how the `primary` and `alt` values interact with each other.
| `alt` | Determines whether alt fire can open the interface.<br>The next table describes how the `primary` and `alt` values interact with each other.

The values of `primary` and `alt` parameters can both be set or omitted. The below table describes how the two values interact with each other. The value `nil` means the parameter is omitted (or set to `null` in JSON).

| Primary | Alt | Result |
| --- | --- | --- | 
| `true` | `true` | Both work. |
| `nil` | `nil` | Both work. |
| `true` | `false` | Only primary fire. |
| `true` | `nil` | Only primary fire. |
| `false` | `nil` | Only alt fire. |
| `false` | `false` | Error. |