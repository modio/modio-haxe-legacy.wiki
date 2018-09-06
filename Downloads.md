# installMod

```haxe
installMod(mod_id:Int):Void
```

Adds the corresponding mod to download queue to be installed locally.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# uninstallMod

```haxe
uninstallMod(mod_id:Int):Void
```

Removes the corresponding mod from the local storage.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# pauseDownloads

```haxe
pauseDownloads():Void
```

Pauses the current downloads. The state of the download queue is stored to it can be continued even after the mod.io SDK is shutdown.

# resumeDownloads

```haxe
resumeDownloads():Void
```

Resumes the downloads after a pause.

# prioritizeDownload

```haxe
prioritizeDownload(mod_id:Int):Void
```

Puts the corresponding mod download to the front of the download queue.

## Function parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| mod_id | `Int` | Mod's unique identifier. |

# setDownloadListener

```haxe
setDownloadListener(callback:(response_code:Int, mod_id:Int)):Void
```

Registers a function to be called every time a mod is installed.

| Name | Type | Description |
| ---- | ---- | ----------- |
| callback    | `(response_code:Int, mod_id:Int)` | Function called once the process finished. |

# getModDownloadQueue

```haxe
getModDownloadQueue():Array<Dynamic>
```

Returns an array of [[QueuedModDownload]] objects which represents the mods that are currently queued to be installed.

# getInstalledMods

```haxe
getInstalledMods():Array<Dynamic>
```

Returns an array of [[InstalledMod]] objects which represents the mods that are locally installed.

# getModState

```haxe
getModState(mod_id:Int):Int
```

Returns the state of the corresponding mod, see [[Mod states]].