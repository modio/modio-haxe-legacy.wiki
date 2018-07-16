Welcome to the modioHaxe wiki!

These are the functions and classes wrapped so far:

# init

```
init(environment:Int, game_id:Int, api_key:String):Void
```

[see SDK documentation](https://github.com/DBolical/modioSDK/wiki/Initialization,-Process-and-Shutdown-(C-compatible)#modioinit)


# process

```
process():Void
```

[see SDK documentation](https://github.com/DBolical/modioSDK/wiki/Initialization,-Process-and-Shutdown-(C-compatible)#modioprocess)

# emailRequest

```
emailRequest(String, (Int, Void)):Void
```

# emailExchange

```
emailExchange(String, (Int, Void)):Void
```

# isLoggedIn

```
isLoggedIn():Bool
```

[See SDK documentation]()

# logout

```
logout():Bool
```

[See SDK documentation]()

# getMods

```
getMods(Int, Int, Int, (Array<Dynamic>, Int, Void)):Int
```

[See SDK documentation]()

# subscribeToMod

```
subscribeToMod(Int, (Int, Void)):Void
```

[See SDK documentation]()

# unsubscribeFromMod

```
unsubscribeFromMod(Int, (Int, Void)):Void
```

[See SDK documentation]()

# installMod

```
installMod(Int):Void
```

[See SDK documentation]()

# uninstallMod

```
uninstallMod(Int):Void
```

[See SDK documentation]()

# pauseDownloads

```
pauseDownloads():Void
```

[See SDK documentation]()

# resumeDownloads

```
resumeDownloads(Void):Void
```

[See SDK documentation]()

# prioritizeDownload

```
prioritizeDownload(Int):Void
```

[See SDK documentation]()

# setDownloadListener

```
setDownloadListener((Int, Int, Void)):Void
```

[See SDK documentation]()

# getModDownloadQueue

```
getModDownloadQueue():Array<Dynamic>
```

[See SDK documentation]()

# setUploadListener

```
setUploadListener((Int, Int, Void)):Void
```

[See SDK documentation]()

# getModfileUploadQueue

```
getModfileUploadQueue():Array<Dynamic>
```

[See SDK documentation]()

# getInstalledMods

```
getInstalledMods():Array<Dynamic>
```

[See SDK documentation]()

# getModState

```
getModState(Int):Int
```

[See SDK documentation]()

# addMod

```
addMod(ModCreator, (Int, Void)):Int
```

[See SDK documentation]()

# editMod

```
editMod(Int, ModEditor, (Int, Void)):Int
```

[See SDK documentation]()

# addModfile

```
addModfile(Int, ModfileCreator, (Int, Void)):Int
```

[See SDK documentation]()

# getAuthenticatedUser

```
getAuthenticatedUser(Int, Dynamic, Void):Int
```

[See SDK documentation]()