# getAllMods

```haxe
getAllMods(filter_type:Int, limit:Int, offset:Int, callback:(mods:Array<Dynamic>, response:Dynamic)):Int
```

Browse mods on mod.io.

**SDK documentation:** [modioGetAllMods](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modiogetallmods)

**API documentation:** [Get All Mods](https://docs.mod.io/#get-all-mods)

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

Adds a new Mod to mod.io. Use the [[ModCreator]] to set the mods fields before uploading.

**SDK documentation:** [modioAddMod](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioaddmod)

**API documentation:** [Add Mod](https://docs.mod.io/#add-mod)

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

Updates the details of a corresponding mod. Use the [[ModEditor]] to set the mods fields before editing.

**SDK documentation:** [modioEditMod](https://github.com/DBolical/modioSDK/wiki/Mods-%28C-compatible%29#modioeditmod)

**API documentation:** [Edit Mod](https://docs.mod.io/#edit-mod)

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModEditor` | [[ModEditor]] object. |
| callback   | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] |