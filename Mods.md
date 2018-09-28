# getAllMods

```haxe
getAllMods(filter_type:Int, limit:Int, offset:Int, callback:(mods:Array<Dynamic>, response:Dynamic)):Int
```

SDK documentation: [modioGetAllMods](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modiogetallmods)

API documentation: [Get All Mods](https://docs.mod.io/#get-all-mods)

Browse mods on mod.io.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter_type | `Int` | [[Filter type]] constant. |
| limit       | `Int` | Number of results limit. |
| offset      | `Int` | Number of results skipped. |
| callback    | `(mods:Array<Dynamic>, response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mods          | `Array<Dynamic>` | [[Mod object]] array containing the returned mods. |
| response | `Dynamic` | [[Response object]] |

# addMod

```haxe
addMod(mod_creator:ModCreator, callback:(response:Dynamic)):Int
```

SDK documentation: [modioAddMod](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioaddmod)

API documentation: [Add Mod](https://docs.mod.io/#add-mod)

Adds a new Mod to mod.io. Use the [[ModCreator]] to set the mods fields before uploading.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModCreator` | [[ModCreator]] object. |
| callback    | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Int` | [[Response object]] |

# editMod

```haxe
editMod(mod_id:Int, mod_editor:ModEditor, callback:(response:Dynamic)):Int
```

SDK documentation: [modioEditMod](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioeditmod)

API documentation: [Edit Mod](https://docs.mod.io/#edit-mod)

Updates the details of a corresponding mod. Use the [[ModEditor]] to set the mods fields before editing.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModEditor` | [[ModEditor]] object. |
| callback   | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] |