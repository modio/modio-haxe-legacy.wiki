# getAllMods

```haxe
getAllMods(filter_type:Int, limit:Int, offset:Int, callback:(mods:Array<Dynamic>, response_code:Int)):Int
```

Browse mods on mod.io.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| filter_type | `Int` | [[Filter type]] constant. |
| limit       | `Int` | Number of results limit. |
| offset      | `Int` | Number of results skipped. |
| callback    | `(mods:Array<Dynamic>, response_code:Int)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mods          | `Array<Dynamic>` | [[Mod]] array containing the returned mods. |
| response_code | `Int` | Response status http code. |

The following filters types are available so far:
* MODIO_SORT_BY_ID
* MODIO_SORT_BY_RATING
* MODIO_SORT_BY_DATE_LIVE
* MODIO_SORT_BY_DATE_UPDATED

# addMod

```haxe
addMod(mod_creator:ModCreator, callback:(response_code:Int)):Int
```

Adds a new Mod to mod.io. Use the [[ModCreator]] to set the mods fields before uploading.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_creator | `ModCreator` | [[ModCreator]] object. |
| callback    | `(response_code:Int)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `Int` | Response status http code. |

# editMod

```haxe
editMod(mod_id:Int, mod_editor:ModEditor, callback:(response_code:Int)):Int
```

Updates the details of a corresponding mod. Use the [[ModEditor]] to set the mods fields before editing.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_editor | `ModEditor` | [[ModEditor]] object. |
| callback   | `(response_code:Int)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `Int` | Response status http code. |