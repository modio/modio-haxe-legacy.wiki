# installMod

```haxe
installMod(mod_id:Int):Void
```

Adds the corresponding mod to download queue to be installed locally.

**SDK documentation:** [modioInstallMod](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioinstallmod)

**API documentation:** n/a

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# uninstallMod

```haxe
uninstallMod(mod_id:Int):Void
```

Removes the corresponding mod from the local storage.

**SDK documentation:** [modioUninstallMod](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiouninstallmod)

**API documentation:** n/a

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# pauseDownloads

```haxe
pauseDownloads():Void
```

Pauses the current downloads. The state of the download queue is stored to it can be continued even after the mod.io SDK is shutdown.

**SDK documentation:** [modioPauseDownloads](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiopausedownloads)

**API documentation:** n/a

# resumeDownloads

```haxe
resumeDownloads():Void
```

Resumes the downloads after a pause.

**SDK documentation:** [modioResumeDownloads](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioresumedownloads)

**API documentation:** n/a

# prioritizeDownload

```haxe
prioritizeDownload(mod_id:Int):Void
```

Puts the corresponding mod download to the front of the download queue.

**SDK documentation:** [modioPrioritizeModDownload](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modioprioritizemoddownload)

**API documentation:** n/a

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# setDownloadListener

```haxe
setDownloadListener(callback:(response_code:Int, mod_id:Int)):Void
```

Registers a function to be called every time a mod is installed.

**SDK documentation:** [modioSetDownloadListener](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiosetdownloadlistener)

**API documentation:** n/a

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback    | `(response_code:Int, mod_id:Int)` | Function called once the process finished. |

# getModDownloadQueue

```haxe
getModDownloadQueue():Array<Dynamic>
```

Returns an array of [[QueuedModDownload object]] which represents the mods that are currently queued to be installed.

**SDK documentation:** [modioGetModDownloadQueueCount](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmoddownloadqueuecount) and [modioGetModDownloadQueue](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmoddownloadqueue)

**API documentation:** n/a

# getInstalledMods

```haxe
getInstalledMods():Array<Dynamic>
```

Returns an array of [[InstalledMod object]] which represents the mods that are locally installed.

**SDK documentation:** [modioGetAllInstalledModsCount](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetallinstalledmodscount) and [modioGetAllInstalledMods](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetallinstalledmods)

**API documentation:** n/a

# getModState

```haxe
getModState(mod_id:Int):Int
```

Returns the state of the corresponding mod, see [[Mod state]].

**SDK documentation:** [modioGetModState](https://github.com/DBolical/modioSDK/wiki/Downloads-%28C-compatible%29#modiogetmodstate)

**API documentation:** n/a