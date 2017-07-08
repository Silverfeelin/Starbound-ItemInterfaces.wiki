## Redistributing Releases

You're free to include the `ItemInterfaces.pak` files from the [Release page](https://github.com/Silverfeelin/Starbound-ItemInterfaces/releases) in your own releases, as this packed file contains the [`LICENSE`](https://github.com/Silverfeelin/Starbound-ItemInterfaces/blob/master/LICENSE) file also found in the repository.

A 'proper' release would be a zip with both your own mod (folder or pak based), and the `ItemInterfaces.pak` file, or just your own mod and a link to the ItemInterfaces release in this repository.

* `yourMod.zip`
  * `yourMod.pak`
  * `ItemInterfaces.pak`

## Redistributing Sources

> **Please remember that Item Interfaces is a library that multiple mods can make use of. If you're using an outdated version, other mods using newer features can suffer as a direct result.**

You can also include the sources in your own mod, which means users don't have to install Item Interfaces on top of your own mod.

The below files should be added to your mod. You may rename the license file to a name such as `ItemInterfaces-LICENSE`.

* `/items/active/fossil/activeItemInterface.lua`
* `/items/active/fossil/fossilbrush.lua`
* `/LICENSE`.