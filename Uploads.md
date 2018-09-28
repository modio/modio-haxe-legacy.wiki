# setUploadListener

```haxe
setUploadListener(callback:(response_code:Int, mod_id:Int)):Void
```

Registers a function to be called every time a modfile upload finishes.

**SDK documentation:** [modioSetUploadListener](https://github.com/DBolical/modioSDK/wiki/Uploads-%28C-compatible%29#modiosetuploadlistener)

**API documentation:** n/a

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback | `(response_code:Int, mod_id:Int)` | Function to be called every time a modfile upload finishes. |

## Callback parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| response_code | `Int` | [[Response Code]] returned from the mod.io API. |
| mod_id        | `Int` | Id of the mod that was just uploaded. |

# getModfileUploadQueue

```haxe
getModfileUploadQueue():Array<Dynamic>
```

Returns an array of [[QueuedModfileUpload object]] which represents the mods that are currently queued to be uploaded.

**SDK documentation:** [modioGetModUploadQueueCount](https://github.com/DBolical/modioSDK/wiki/Uploads-%28C-compatible%29#modiogetmoduploadqueuecount) and [modioGetModfileUploadQueue](https://github.com/DBolical/modioSDK/wiki/Uploads-%28C-compatible%29#modiogetmodfileuploadqueue)

**API documentation:** n/a