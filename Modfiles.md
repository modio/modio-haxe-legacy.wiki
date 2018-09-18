# addModfile

```haxe
addModfile(mod_id:Int, modfile_creator:ModfileCreator, callback:(response:Dynamic)):Int
```

Uploads a file to the corresponding mod. Use the [[ModfileCreator]] object to fill the fields.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id          | `Int` | Mod's unique identifier. |
| modfile_creator | `ModfileCreator` | [[ModfileCreator]] object. |
| callback    | `(response:Dynamic)` | Function called once the process finished. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response | `Dynamic` | [[Response object]] returned from the mod.io API. |