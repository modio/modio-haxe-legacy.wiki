# setUploadListener

```haxe
setUploadListener(callback:(response_code:Int, mod_id:Int)):Void
```

Registers a function to be called every time a modfile upload finishes.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `(response_code:Int, mod_id:Int)` | Function to be called every time a modfile upload finishes. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `Int` | Response code returned from the mod.io API. See [[Response Code]]. |
| mod_id        | `Int` | Id of the mod that was just uploaded. |

# getModfileUploadQueue

```haxe
getModfileUploadQueue():Array<Dynamic>
```

Returns an array of [[QueuedModfileUpload]] objects which represents the mods that are currently queued to be uploaded.
