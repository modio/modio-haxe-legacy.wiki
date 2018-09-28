# installMod

```haxe
installMod(mod_id:Int):Void
```

SDK documentation: [modioInstallMod](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioinstallmod)

API documentation: n/a

Adds the corresponding mod to download queue to be installed locally.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# uninstallMod

```haxe
uninstallMod(mod_id:Int):Void
```

SDK documentation: [modioUninstallMod](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiouninstallmod)

API documentation: n/a

Removes the corresponding mod from the local storage.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# pauseDownloads

```haxe
pauseDownloads():Void
```

SDK documentation: [modioPauseDownloads](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiopausedownloads)

API documentation: n/a

Pauses the current downloads. The state of the download queue is stored to it can be continued even after the mod.io SDK is shutdown.

# resumeDownloads

```haxe
resumeDownloads():Void
```

SDK documentation: [modioResumeDownloads](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioresumedownloads)

API documentation: n/a

Resumes the downloads after a pause.

# prioritizeDownload

```haxe
prioritizeDownload(mod_id:Int):Void
```

SDK documentation: [modioPrioritizeModDownload](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioprioritizemoddownload)

API documentation: n/a

Puts the corresponding mod download to the front of the download queue.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# setDownloadListener

```haxe
setDownloadListener(callback:(response_code:Int, mod_id:Int)):Void
```

SDK documentation: [modioSetDownloadListener](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiosetdownloadlistener)

API documentation: n/a

Registers a function to be called every time a mod is installed.

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback    | `(response_code:Int, mod_id:Int)` | Function called once the process finished. |

# getModDownloadQueue

```haxe
getModDownloadQueue():Array<Dynamic>
```

SDK documentation: [modioGetModDownloadQueueCount](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmoddownloadqueuecount) and [modioGetModDownloadQueue](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmoddownloadqueue)

API documentation: n/a

Returns an array of [[QueuedModDownload object]] which represents the mods that are currently queued to be installed.

# getInstalledMods

```haxe
getInstalledMods():Array<Dynamic>
```

SDK documentation: [modioGetAllInstalledModsCount](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetallinstalledmodscount) and [modioGetAllInstalledMods](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetallinstalledmods)

API documentation: n/a

Returns an array of [[InstalledMod object]] which represents the mods that are locally installed.

# getModState

```haxe
getModState(mod_id:Int):Int
```

SDK documentation: [modioGetModState](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmodstate)

API documentation: n/a

Returns the state of the corresponding mod, see [[Mod state]].